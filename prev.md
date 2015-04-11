### prev

#### [cy.prev()](#prev-usage)

Get the immediately preceding sibling of each element in the set of matched elements.

#### [cy.prev( *selector* )](#prev-selector-usage)

Get the immediately preceding sibling of each element in the set of matched elements filtered by selector.

##### prev Usage
```html
<ul>
  <li>list item 1</li>
  <li>list item 2</li>
  <li class="third-item">list item 3</li>
  <li>list item 4</li>
  <li>list item 5</li>
</ul>
```

```js
// returns <li>list item 2</li>
cy.get(".third-item").prev()
```