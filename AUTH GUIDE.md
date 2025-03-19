# Guide for Setting Up Authentication (User Model & Auth Controller)

## 1. Define the User Model
- Use Mongoose to define the User schema.
- Include key fields:
  - `name`, `email`, `role`, `password`, `passwordConfirm`, `active`, `passwordChangedAt`, `passwordResetToken`, `passwordResetExpires`.
- Apply validation for:
  - `email`: must be unique and a valid email.
  - `password`: minimum length of 8 and required confirmation.
  - `role`: enum values (`user`, `admin`, `superAdmin`).

## 2. Hash Passwords Before Saving
- Use a Mongoose `pre('save')` hook to:
  - Hash the password with bcrypt before saving.
  - Remove `passwordConfirm` from the database.
  - If the password was changed, set `passwordChangedAt`.

## 3. Prevent Deactivated Users from Being Queried
- Use a `pre(/^find/)` hook to exclude users with `active: false` from queries.

## 4. Implement User Authentication Methods
- **Compare Passwords**: `correctPassword(candidatePassword, userPassword)` to validate login credentials.
- **Check Password Change**: `isPasswordChangedAfter(JWTtime)` to determine if the password was changed after issuing a token.
- **Generate Password Reset Token**: `createPasswordResetToken()` creates a secure reset token and sets its expiration.

## 5. Generate JWT Tokens
- Create `signToken(id)` to generate a JWT using the user’s `id` with a secret and expiration from `.env`.

## 6. Sign Up Users (`signUp`)
- Create a new user using the provided details.
- Send a welcome email.
- Generate a JWT token and return it along with user details.

## 7. Log In Users (`login`)
- Verify the user exists.
- Compare the input password with the hashed password in the database.
- If authentication is successful, send back a JWT token.

## 8. Protect Routes (`protect`)
- Extract and verify the JWT token from headers.
- Ensure the user still exists.
- Confirm that the user has not changed their password after the token was issued.
- Attach the authenticated user to `req.user` for further use.

## 9. Restrict Access Based on Roles (`restrictTo`)
- Check if the authenticated user’s role matches allowed roles.
- If unauthorized, return a `403 Forbidden` error.

## 10. Implement Password Reset Flow
### **Forgot Password (`forgotPassword`)**
- Find the user by email.
- Generate a password reset token.
- Send the token to the user’s email.

### **Reset Password (`resetPassword`)**
- Verify the reset token and its expiration.
- Allow the user to set a new password.
- Save the new password and invalidate the reset token.
- Log the user in by sending a new JWT.

## 11. Allow Users to Update Password (`updateMyPassword`)
- Verify the current password before allowing a change.
- Update the password and hash it.
- Send a new JWT token to log the user in with the new credentials.
