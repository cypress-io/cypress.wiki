### [cy.not( *selector* )](#selector-usage)

Remove elements from the set of matched elements. Opposite of [`.filter()`](https://github.com/cypress-io/cypress/wiki#filter)

***

### Selector Usage

> Filter the current subject to the elements that do not have class `active`.

```js
cy.get(".left-nav>.nav").find(">li").not(".active")
```

***

### Related
1. [filter](filter)