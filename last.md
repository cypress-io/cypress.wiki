### [cy.last()](#usage)

Reduce the set of matched elements to the final one in the set. This command does not accept any arguments.

### Usage
```html
<ul>
  <li class="one">list item 1</li>
  <li class="two">list item 2</li>
  <li class="three">list item 3</li>
  <li class="four">list item 4</li>
</ul>
```

```js
// returns <li class="four"></li>
cy.get("ul").last()
```
