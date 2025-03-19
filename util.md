# Guide for Implementing Email Handling in Backend Applications

## 1. Install Required Package
Ensure `nodemailer` is installed in your project:

```sh
npm install nodemailer
```

## 2. Load Environment Variables
Store email credentials in the `.env` file:

```ini
EMAIL_HOST=smtp.your-email-provider.com
EMAIL_PORT=587
EMAIL_USERNAME=your-email@example.com
EMAIL_PASSWORD=your-secure-password
```

## 3. Create the Email Sending Function (`emailHandler.js`)
This function handles sending emails using `nodemailer`.

### Steps to Implement:

### Import nodemailer

```js
const nodemailer = require('nodemailer');
```

### Set Up Email Transporter
Configure the email transporter using environment variables.

```js
const transporter = nodemailer.createTransport({
  host: process.env.EMAIL_HOST,
  port: process.env.EMAIL_PORT,
  auth: {
    user: process.env.EMAIL_USERNAME,
    pass: process.env.EMAIL_PASSWORD,
  },
});
```

### Define Email Sending Function
Accepts an options object containing email, subject, and message.

```js
const sendEmail = async (options) => {
  const mailOptions = {
    from: 'Your Name <your-email@example.com>',
    to: options.email,
    subject: options.subject,
    text: options.message,
  };

  await transporter.sendMail(mailOptions);
};
```

### Export the Function

```js
module.exports = sendEmail;
```

## 4. Using the Email Handler in Your Project
Import and use it in any controller or service where email functionality is needed.

```js
const sendEmail = require('./utils/emailHandler');

const sendWelcomeEmail = async (user) => {
  await sendEmail({
    email: user.email,
    subject: 'Welcome to Our Platform!',
    message: `Hi ${user.name}, welcome to our app!`,
  });
};
```

## 5. Enhancements (Optional)
- **HTML Email Support:** Add an `html` property to `mailOptions` for styled emails.
- **Attachments:** Add `attachments` in `mailOptions` for file sending.
- **Template-Based Emails:** Use email templating libraries like `handlebars` or `mjml`. 
