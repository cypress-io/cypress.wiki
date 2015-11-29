### [cy.end()](#usage)

Ends the Cypress command chain and returns `null`. This is equivalent to the jQuery `end()` method.

***

## Usage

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
    .find("form")    // finds off of current scope #wrapper
```

***

### Related
1. [root](root)