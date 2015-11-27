### [cy.prev()](#usage)

Get the immediately preceding sibling of each element in the set of matched elements.

### [cy.prev( *selector* )](#selector-usage)

Get the immediately preceding sibling of each element in the set of matched elements filtered by selector.

### Usage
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

### Selector Usage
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
// returns <li>list item 3</li>
cy.get("li").prev(".third-item")
```