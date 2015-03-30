#### [cy.next( *selector* )](#selector-usage)

Get the immediately following sibling of each element in the set of matched elements. If a selector is provided, it retrieves the next sibling only if it matches that selector.

### Selector Usage

> Find the deepest element containing the text `apples`

```html

    <ul>
      <li>apples</li>
      <li class="second">oranges</li>
      <li>bananas</li>
    </ul>

```

```js
//returns <li>bananas</li>
cy.get(".second").next()
```
