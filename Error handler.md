# Guide for Implementing Error Handling in Express.js

## 1. Create a Custom Error Class

Define a reusable error class (`AppError`) to handle application-specific errors.

### Features:

- Extends the built-in `Error` class.
- Accepts `message` and `statusCode` as parameters.
- Sets an `isOperational` flag for controlled errors.

### Implementation (`utils/appError.js`):

```javascript
class AppError extends Error {
  constructor(message, statusCode) {
    super(message);
    this.statusCode = statusCode;
    this.status = `${statusCode}`.startsWith("4") ? "fail" : "error";
    this.isOperational = true;
    Error.captureStackTrace(this, this.constructor);
  }
}

module.exports = AppError;
```

## 2. Implement an Async Error Wrapper

Express does not catch errors in `async/await` functions by default.
Create a function (`catchAsync`) to wrap async route handlers and pass errors to the next middleware.

### Implementation (`utils/catchAsync.js`):

```javascript
module.exports = (fn) => {
  return (req, res, next) => {
    fn(req, res, next).catch(next);
  };
};
```

## 3. Create an Error Handling Middleware

Define a global error handler (`errorController.js`) to manage all application errors.

### Features:

- Differentiates between development and production modes.
- Handles common database errors:
  - `CastError` (invalid MongoDB ObjectId)
  - Duplicate key errors (MongoDB unique constraint violations)
  - Validation errors

### Implementation (`middleware/errorController.js`):

```javascript
const AppError = require("../utils/appError");

// Handle Mongoose CastError (invalid ObjectId)
const handleCastError = (err) => {
  const message = `Invalid ${err.path}: ${err.value}`;
  return new AppError(message, 400);
};

// Handle Duplicate Field Errors (MongoDB unique constraint)
const handleDuplicateField = (err) => {
  const message = `Duplicate field value: ${Object.values(err.keyValue).join(
    ", "
  )}. Please use another value!`;
  return new AppError(message, 400);
};

// Handle Validation Errors
const handleValidationError = (err) => {
  const errors = Object.values(err.errors).map((el) => el.message);
  const message = `Invalid input data: ${errors.join(". ")}`;
  return new AppError(message, 400);
};

// Send detailed errors in development mode
const sendErrorDev = (err, res) => {
  res.status(err.statusCode).json({
    status: err.status,
    message: err.message,
    stack: err.stack,
    error: err,
  });
};

// Send generic errors in production mode
const sendErrorProd = (err, res) => {
  if (err.isOperational) {
    res.status(err.statusCode).json({
      status: err.status,
      message: err.message,
    });
  } else {
    console.error("ERROR 💥", err);
    res.status(500).json({
      status: "error",
      message: "Something went wrong!",
    });
  }
};

// Main error handling middleware
module.exports = (err, req, res, next) => {
  err.statusCode = err.statusCode || 500;
  err.status = err.status || "error";

  if (process.env.NODE_ENV === "development") {
    sendErrorDev(err, res);
  } else if (process.env.NODE_ENV === "production") {
    let error = Object.assign({}, err);
    if (error.name === "CastError") error = handleCastError(error);
    if (error.code === 11000) error = handleDuplicateField(error);
    if (error.name === "ValidationError") error = handleValidationError(error);
    sendErrorProd(error, res);
  }
};
```

## 4. Implement Error Handling in Routes

Use the `catchAsync` function to handle async errors and `AppError` to throw errors in controllers.

### Example (`controllers/userController.js`):

```javascript
const catchAsync = require("../utils/catchAsync");
const AppError = require("../utils/appError");
const User = require("../models/userModel");

exports.getUser = catchAsync(async (req, res, next) => {
  const user = await User.findById(req.params.id);
  if (!user) {
    return next(new AppError("User not found!", 404));
  }
  res.status(200).json({
    status: "success",
    data: { user },
  });
});
```

## 5. Apply Global Error Handler in `app.js`

Import `errorController` and use it as the last middleware in the application.

### Implementation (`app.js`):

```javascript
const express = require("express");
const AppError = require("./utils/appError");
const globalErrorHandler = require("./middleware/errorController");

const app = express();
app.use(express.json());

// Sample route with an error
app.get("/error-test", (req, res, next) => {
  throw new AppError("This is a test error!", 400);
});

// Handle undefined routes
app.all("*", (req, res, next) => {
  next(new AppError(`Can't find ${req.originalUrl} on this server!`, 404));
});

// Global error handling middleware
app.use(globalErrorHandler);

module.exports = app;
```

## 6. Testing Error Handling

### 1. Invalid Route (`/wrong-url`)

#### Request:

```http
GET /wrong-url
```

#### Response:

```json
{
  "status": "fail",
  "message": "Can't find /wrong-url on this server!"
}
```

### 2. Invalid User ID (`/users/invalid`)

#### Request:

```http
GET /users/invalid
```

#### Response:

```json
{
  "status": "fail",
  "message": "Invalid ID: invalid"
}
```

### 3. Duplicate Field Error

#### Response:

```json
{
  "status": "fail",
  "message": "Duplicate field value: test@example.com. Please use another value!"
}
```

### 4. Validation Error

#### Response:

```json
{
  "status": "fail",
  "message": "Invalid input data: Email is required. Password must be at least 6 characters."
}
```

## 7. Switching Between Development and Production

Run the server in:

- **Development Mode:**
  ```bash
  NODE_ENV=development node server.js
  ```
- **Production Mode:**
  ```bash
  NODE_ENV=production node server.js
  ```

## 8. Summary

| Component                       | Description                                   |
| ------------------------------- | --------------------------------------------- |
| `utils/appError.js`             | Custom error class for operational errors.    |
| `utils/catchAsync.js`           | Async wrapper function to catch errors.       |
| `middleware/errorController.js` | Global error handler.                         |
| `controllers/userController.js` | Example usage of `catchAsync` and `AppError`. |
| `app.js`                        | Registers error handling middleware.          |

By following this guide, you can implement error handling consistently in future projects. 🚀
