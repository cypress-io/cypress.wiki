### find

#### [cy.find( *selector* )](#find-selector-usage)

Gets the descendants of the each element in the current set of matched elements within the parent selector.

##### find Selector Usage

> Get first li within parent

```html
<ul id="parent">
  <li class="first"></li>
  <li class="second"></li>
</ul>
```

```js
// returns [<li class="first"></li>, <li class="second"></li>]
cy.get("#parent").find("li")
```
