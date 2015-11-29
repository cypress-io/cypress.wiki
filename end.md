### [cy.end()](#usage)

Ends the Cypress command chain and returns `null`. This is equivalent to the jQuery `end()` method.

***

## Usage

#### End command chain

```js
cy
  .contains("User: Jennifer").click().end() // ends the current chain and returns null

  // queries the entire document again
  .contains("User: Brian").click()
```

***

### Related
1. [root](root)