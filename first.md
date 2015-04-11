### first

#### [cy.first()](#first-usage)

Reduce the set of matched elements to the first in the set. This method does not accept any arguments.

##### first Usage
```html
<ul>
  <li class="one">list item 1</li>
  <li class="two">list item 2</li>
  <li class="three">list item 3</li>
  <li class="four">list item 4</li>
</ul>
```

```js
// returns <li class="one"></li>
cy.get("ul").first()
```