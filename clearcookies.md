### [cy.clearCookies()](#usage)

Clears all of the cookies.

Cypress automatically invokes this command **between** each test.

This command is only useful if you want to clear cookies within a single test.

***

### Usage

> Clear cookies after logging in

```javascript
cy
  .login("bob@example.com", "p@ssw0rd") // example of custom command
  .clearCookies()
  .visit("/dashboard") // should be redirected to login
  .url().should("eq", "login")
```

