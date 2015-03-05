### Get

###### cy.get( *selector* )
##### Description
Matches one or more DOM elements based on the CSS-based selector.  Uses the same selector engine as jQuery.  This will **always** query from the root element, and ignore previous commands.

###### cy.get( *alias* )
##### Description
Alternatively, pass in a '@' character to return an aliased element.

Internally Cypress keeps a cache of all aliased elements.  If the element currently exists in the DOM, it is immediately returned.  If the element no longer exists, Cypress will re-query the element based on the previous selector path to find it again.

<br>
##### Selector Usage

Find the element with an id of `main`

```js
cy.get("#main")
```

Find the first `li` descendent within `ul`

```js
cy.get("ul li:first")
```

```js
cy
  .get(".dropdown-menu").click()
  .get("#search").type("mogwai") //the previous command chain is ignored and we query for "#search" from the root document
```

##### Alias Usage

```js
cy.get("#container > ul").as("unorderedList")

cy.get("@unorderedList") //returns the cached element: #container > ul
```

##### Aliasing Explanation
For a detailed explanation of aliasing, [read more about aliasing here](aliasing).

##### Errors
