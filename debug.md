
`cy.debug` enables you to step through Cypress code and examine its state to help track down bugs.

### [cy.debug()](#usage)

```js
cy.debug().get("button[type='submit']")
```
***

### Usage

```js
cy.get("a").debug().should("have.attr", "href").and("match", /dashboard/)
```

***

### Related
1. [pause](pause)