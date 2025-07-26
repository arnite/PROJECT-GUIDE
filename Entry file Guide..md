# Guide for Creating app.js (Entry Point for Backend App)

## 1. Load Environment Variables

- Use `dotenv` to load environment variables from `.env` file.

## 2. Initialize the App

- Import `express` and create an `app` instance.

## 3. Set Up Security Middleware

- Use `helmet` to configure security headers.
- Enable `cors` for cross-origin requests.

## 4. Implement Rate Limiting

- Define rate limiting settings (e.g., 100 requests per hour per IP).
- Apply it to API routes (`/api`).

## 5. Configure Middleware for Request Handling

- Use `express.json({ limit: '10kb' })` to parse request bodies and limit payload size.
- Sanitize data against NoSQL injection (`express-mongo-sanitize`).
- Sanitize data against XSS .
- Prevent HTTP parameter pollution.
- Enable response compression.

## 6. Configure Logging (Development Mode Only)

- Use `morgan('dev')` if `NODE_ENV` is set to `development`.

## 7. Define Routes

## 8. Handle Undefined Routes

- Implement a catch-all route (`app.all('*')`) to handle non-existent endpoints.
- Return a standardized error message using a custom error class.

## 9. Implement Global Error Handling

- Use a centralized error handling middleware to handle application-wide errors.

## 10. Start the Server
