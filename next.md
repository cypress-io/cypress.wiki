#### [cy.next()](#non-selector-usage)

Get the immediately following sibling of each element in the set of matched elements. If a selector is provided, it retrieves the next sibling only if it matches that selector.

#### [cy.next( *selector* )](#selector-usage)

Get the immediately following sibling of each element in the set of matched elements. If a selector is provided, it retrieves the next sibling only if it matches that selector.

### Non Selector Usage

> Find the element next to `.second`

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


### Selector Usage

> Find the very next sibling of each li. Keep only the ones with a class `selected`.

```html

    <ul>
      <li>apples</li>
      <li>oranges</li>
      <li>bananas</li>
      <li class="selected">pineapples</li>
    </ul>

```

```js
//returns <li>pineapples</li>
cy.get("li").next(".selected")
```
