Cypress automatically proxies `Underscore` and exposes it as `cy._`

### [cy._.method()](#usage)

Call any valid Underscore method with `cy._`

***

### Usage

> Use _.each

```js
// set local reference to underscore
var _ = cy._

cy.get("li").then(function($li){
  // use the _.each function
  _.each($li.get(), function(el, i){

    // use cy.$(...) to wrap the DOM element
    // into a jQuery object
    expect(cy.$(el).parent()).to.match("ul")
  })
})
```