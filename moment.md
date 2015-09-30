Cypress automatically proxies [`moment.js`](http://momentjs.com/) and exposes it as `cy.moment`.

Use `cy.moment` to help format or parse dates.

```js
var todaysDate = cy.moment().format("MMM DD, YYYY")

// maybe test that the span contains formatted text for today
cy.get("span").should("contain", "Place your order for: " + todaysDate)
```