# Project Configuration

## Prettier Configuration (`.prettierrc`)
```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "es5",
  "endOfLine": "auto"
}
```

## ESLint Configuration (`eslint.config.js`)
```javascript
// eslint.config.js
const eslintPluginPrettier = require('eslint-plugin-prettier');

module.exports = [
  {
    plugins: {
      prettier: eslintPluginPrettier,
    },
    rules: {
      'prettier/prettier': [
        'error',
        { trailingComma: 'es5', endOfLine: 'auto' },
      ],
      'comma-dangle': ['off'],
      'no-unused-vars': ['warn', { argsIgnorePattern: '^next$' }],
      'linebreak-style': 'off',
    },
    languageOptions: {
      parserOptions: {
        ecmaVersion: 2020, // or a version you prefer
      },
    },
  },
];
```

## Common Packages
### Install Dependencies
```sh
npm i bcryptjs compression cors dotenv express express-mongo-sanitize express-rate-limit helmet hpp jsonwebtoken mongoose morgan mysql2 nodemailer nodemon stripe validator xss-clean
```

### Install Development Dependencies
```sh
npm i --save-dev eslint prettier eslint-plugin-prettier eslint-config-prettier
