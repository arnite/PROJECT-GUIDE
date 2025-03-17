# Guide for Creating app.js (Entry Point for Backend App)

## 1. Load Environment Variables
- Use `dotenv` to load environment variables from `.env` file.

## 2. Initialize the App
- Import `express` and create an `app` instance.

## 3. Load Required Dependencies
- Import required security, performance, and utility middleware:
  - `helmet` (security headers)
  - `cors` (Cross-Origin Resource Sharing)
  - `express-rate-limit` (rate limiting)
  - `express-mongo-sanitize` (NoSQL injection prevention)
  - `xss-clean` (XSS protection)
  - `hpp` (prevent HTTP parameter pollution)
  - `compression` (response compression)
  - `morgan` (logging for development)

## 4. Integrate Database Connection
- Import and call the function to connect to the database.

## 5. Create Default Admin (if applicable)
- If your app requires a default admin user, trigger its creation.

## 6. Set Up Security Middleware
- Use `helmet` to configure security headers.
- Enable `cors` for cross-origin requests.

## 7. Implement Rate Limiting
- Define rate limiting settings (e.g., 100 requests per hour per IP).
- Apply it to API routes (`/api`).

## 8. Configure Middleware for Request Handling
- Use `express.json({ limit: '10kb' })` to parse request bodies and limit payload size.
- Sanitize data against NoSQL injection (`express-mongo-sanitize`).
- Sanitize data against XSS (`xss-clean`).
- Prevent HTTP parameter pollution (`hpp`).
- Enable response compression (`compression`).

## 9. Configure Logging (Development Mode Only)
- Use `morgan('dev')` if `NODE_ENV` is set to `development`.

## 10. Serve Static Files
- Use `express.static()` to serve files from the `public` directory.

## 11. Attach Request Timestamp (Optional)
- Create middleware to add `req.requestTime`.

## 12. Define Test Routes
- Create a base route (`/`) that returns a success message.
- Implement redirection to API documentation (optional).

## 13. Implement Payment Routes (if applicable)
- Define `/success` and `/cancel` routes for handling payment responses.

## 14. Define Main API Routes
- Define main API endpoints for different resources (e.g., `user`, `goal`, `progress`).

## 15. Handle AI-Generated Text (if applicable)
- Implement an endpoint (`/chat`) that processes user input with AI and returns a response.

## 16. Handle Undefined Routes
- Implement a catch-all route (`app.all('*')`) to handle non-existent endpoints.
- Return a standardized error message using a custom error class.

## 17. Implement Global Error Handling
- Use a centralized error handling middleware to handle application-wide errors.

## 18. Start the Server
- Retrieve the port from environment variables.
- Start the server using `app.listen(port)`.
- Log a message confirming that the app is running.
