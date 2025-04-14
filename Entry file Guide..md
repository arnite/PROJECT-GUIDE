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
- Sanitize data against XSS (`xss-clean`).
- Prevent HTTP parameter pollution (`hpp`).
- Enable response compression (`compression`).

## 6. Configure Logging (Development Mode Only)

- Use `morgan('dev')` if `NODE_ENV` is set to `development`.

## 7. Attach Request Timestamp (Optional)

- Create middleware to add `req.requestTime`.

## 8. Define Test Routes

- Create a base route (`/`) that returns a success message.
- Implement redirection to API documentation (optional).

## 9. Implement Payment Routes (if applicable)

- Define `/success` and `/cancel` routes for handling payment responses.

## 10. Define Main API Routes

- Define main API endpoints for different resources (e.g., `user`, `goal`, `progress`).

## 11. Handle Undefined Routes

- Implement a catch-all route (`app.all('*')`) to handle non-existent endpoints.
- Return a standardized error message using a custom error class.

## 12. Implement Global Error Handling

- Use a centralized error handling middleware to handle application-wide errors.

## 13. Start the Server

- Retrieve the port from environment variables.
- Start the server using `app.listen(port)`.
- Log a message confirming that the app is running.
