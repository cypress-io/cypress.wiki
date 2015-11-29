### [cy.end()](#usage)

Ends the Cypress command chain and returns `null`. This is equivalent to the jQuery `end()` method.

***

### [cy.within(function() {cy.end()})](#within-usage)

Ends the Cypress command chain of the current within context

***

### Usage

#### End command chain

```html
<div id="wrapper">
  <ul class="list">
    <li class="item"></li>
    <li></li>
    <li></li>
  </ul>
</div>
```

```js
// returns null
cy
  .get("#wrapper")   // sets current scope to #wrapper
    .find(".list")   // sets current scope to .list within #wrapper
      .find(".item") // sets current scope to .item within .list within #wrapper
        .end()       // resets scope to the topmost root scope
```

***

### Within Usage

#### Ends command chain up to the within the form

```javascript
cy.get("form").within(function() {
  cy
    .get("input").first().should("be.enabled")
    .get("input").last().should("be.enabled")
    .end()
})

```

### Related
1. [within](within)
2. [root](root)