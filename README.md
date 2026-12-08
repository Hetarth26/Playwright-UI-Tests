# Playwright UI Tests

UI tests for a public demo shop ([Sauce Demo](https://www.saucedemo.com/)), written with Playwright in JavaScript and run across Chromium, Firefox and WebKit.

## What's covered
- Valid login lands on the products page
- Wrong password shows an error
- Locked-out user is blocked
- Empty username shows a validation message

## Run it
```bash
npm install
npx playwright install
npx playwright test
npx playwright show-report
```

## Structure
- `tests/login.spec.js`: login test suite
- `playwright.config.js`: browser and reporter config
