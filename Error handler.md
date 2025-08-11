# Backend Abstract Implementation Guide

## Error Handling

### Purpose

Ensure that errors occurring anywhere in the backend are consistently caught, classified, and sent to the client with the right level of detail depending on the environment (development vs production).

---

### 1. Create a Generic Error Wrapper for Async Functions

**Goal:** Avoid repetitive `try/catch` in every async route or controller.

**Implementation Steps:**

1. Define a wrapper function that accepts another function (`fn`) as a parameter.
2. Return a new function that calls the original function and ensures any rejected promise or thrown error is passed to the global error handler.
3. Use this wrapper around all async route handlers.

---

### 2. Define a Custom Error Class

**Goal:** Differentiate between **operational errors** (expected, safe to show to clients) and **programming errors** (unexpected, should be hidden).

**Implementation Steps:**

1. Extend the base error type of the chosen language.
2. Accept:
   - **Message** — description of the error.
   - **Status code** — numerical HTTP status.
3. Automatically determine a `status` string based on status code (e.g., `"fail"` for client errors, `"error"` for server errors).
4. Include a flag `isOperational` to mark errors that are safe to send to the client.
5. Ensure stack traces are captured for debugging.

---

### 3. Create Environment-Specific Error Responses

- **Development Mode:**
  - Include full error object, message, and stack trace for debugging.
- **Production Mode:**
  - For operational errors: return only the status and safe message.
  - For unexpected errors: return a generic message like “Something went wrong” without exposing internal details.

---

### 4. Implement the Global Error Handler

**Goal:** Centralize error response logic.

**Implementation Steps:**

1. Set default `statusCode` (500) and `status` (“error”) if not provided.
2. Check current environment mode (`development` or `production`).
3. Call the appropriate response function (development or production).
4. Always send a valid HTTP response to the client.

---

### 5. Usage Guidelines

- Wrap all async controllers/routes with the async error wrapper.
- Throw the custom error type for known/expected errors.
- Never send stack traces or sensitive error details in production.
- Log all errors internally for monitoring.
