### [cy.clearCookies()](#usage)

Clears all of the browser cookies.

Cypress automatically invokes this command **between** each test to prevent state from building up.

Therefore you won't need to invoke this command normally unless you're using it to clear cookies within a single test.

***

### Usage

> Clear cookies after logging in

```javascript
cy
  .login("bob@example.com", "p@ssw0rd") // example of custom command
  .clearCookies()
  .visit("/dashboard") // we should be redirected back to login
  .url().should("eq", "login")
```

As you can see in the example above, when we first login we are probably given a `session cookie`. After invoking `cy.clearCookies` this would have cleared all the cookies, and upon navigating to a authorized page, our server should have redirected us back to login.
