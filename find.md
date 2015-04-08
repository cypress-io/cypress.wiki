#### [*parent*.find( *selector* )](#selector-usage)

Gets the first element within the parent selector that matches the given selector.

### Selector Usage

> End command chain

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
// returns ???
cy
  .get("#wrapper")   // sets current scope to #wrapper
    .find(".list")   // sets current scope to .list within #wrapper
      .find(".item") // sets current scope to .item within .list within #wrapper
        .end()       // resets scope to html
```
