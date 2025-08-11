# Authentication & Authorization Guide (Abstract)

This guide outlines the logical flow for implementing user authentication and authorization in a backend application.  
It is **not tied to any specific programming language, framework, or database**.

---

## 1. Token Generation

- Define a method to create an authentication token (e.g., JWT or similar).
- Token should include a unique user identifier in its payload.
- Token should have an expiration time for security.

---

## 2. Sending Tokens with Responses

- After successful login or signup, create a token for the user.
- Remove sensitive fields (e.g., password) from the output.
- Send both the token and user data in the response.

---

## 3. User Signup

- Accept required fields (e.g., name, email, password, password confirmation) from the request.
- Create a new user record in the database.
- Optionally send a welcome email after signup.
- Return a token along with sanitized user data.

---

## 4. User Login

- Extract email and password from the request.
- If either is missing, return an error.
- Check if a user with the provided email exists.
- Verify the provided password against the stored one.
- If verification fails, return an error.
- If successful, return a token and user data.

---

## 5. Route Protection (Authentication Middleware)

- Check if the request contains a valid token (e.g., in the `Authorization` header).
- If missing or invalid, return an error.
- Decode and verify the token.
- Confirm that the user still exists in the database.
- Ensure the user has not changed their password after the token was issued.
- Attach the user object to the request for downstream access.

---

## 6. Role-Based Authorization

- Accept an array of allowed roles for a given route.
- Check if the authenticated user’s role is in the allowed list.
- If not, return an authorization error.

---

## 7. Forgot Password

- Accept an email address from the request.
- Check if a user with that email exists.
- Generate a one-time password reset token.
- Save the token and its expiration time in the database.
- Send the reset token to the user via email with a link to reset their password.

---

## 8. Reset Password

- Accept a reset token and new password details from the request.
- Hash the provided token and check it against the stored one.
- Ensure the token has not expired.
- If valid, update the user’s password and remove the reset token fields.
- Log the user in by generating and sending a new token.

---

## 9. Update Password (Authenticated Users)

- Require the current password and the new password.
- Verify that the provided current password matches the stored one.
- If correct, update the password.
- Return a new authentication token after successful update.

---

## 10. Security Considerations

- Always hash passwords before storing them.
- Use HTTPS in production.
- Set token expiration times and refresh strategies.
- Invalidate tokens when passwords are changed.
- Store secret keys securely.

---
