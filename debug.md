
`cy.debug` enables you to step through Cypress code and examine its state to help track down bugs.

### [cy.debug()](#regular-usage)

```js
cy.debug().get("button[type='submit']")
```
***

### Regular Usage

```js
cy.get("a").debug().should("have.attr", "href").and("match", /dashboard/)
```
