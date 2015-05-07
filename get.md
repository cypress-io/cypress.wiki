### [cy.get( *selector* )](#selector-usage)
Matches one or more DOM elements based on the CSS-based selector.  The selector can be any valid jQuery selector.

`cy.get(...)` will **always** query from the current scope (default: document), and ignore previous commands.

If Cypress does not find any matching element(s), it will continue to retry until the [`commandTimeout`](options) has been reached.

***

### [cy.get( *selector*, *options*)](#selector-options-usage)
Pass in an options object to specify the conditions of the element.
- `visible`  **Default:** null
- `exist`    **Default:** true
- `length`   **Default:** null

***

### [cy.get( *alias* )](#alias-usage)
Alternatively, pass in an '@' character to find an [aliased](aliasing) element.

Internally Cypress keeps a cache of all aliased elements.  If the element currently exists in the DOM, it is immediately returned.  If the element no longer exists, Cypress will re-query the element based on the previous selector path to find it again.

***

### Selector Usage

> Find the element with an id of `main`

```js
cy.get("#main")
```

***

> Find the first `li` descendent within `ul`

```js
cy.get("ul li:first")
```

***

> Find the element with class `dropdown menu`, and click it. <br>
> Break out of previous command chain and query for `#search` from the root document.

```js
cy
  .get(".dropdown-menu").click()
  .get("#search").type("mogwai")
```

***

> Find the element `form`. <br>
> Scope all new queries to within `form`. <br>
> Find the element `input` within `form`. <br>
> Type `brian` into the `input`. <br>
> Find the element `textarea` within `form`. <br>
> Type `is so cool` into the `textarea`.

```js
cy.get("form").within(function(){
  cy
    .get("input").type("brian")
    .get("textarea").type("is so cool")
})
```

***

### Selector Options Usage
All DOM based commands support the same options. These options control the existence, visibility, and length of elements which is an extremely powerful way to control the state of your application.

For more advanced examples and suggested use-case, [you can read more about command options here](commands#options).

> Specify that an element should be visible

```js
// here we are specifying to only resolve the 'get'
// when the matched element becomes visible
cy.get("#search input", {visible: true}).type("brian")
```

***

> Specify that an element should not be visible

```js
cy.get("button", {visible: false})
```

***

> Specify that an element should not exist

```js
cy.get("#footer", {exist: false})
```

> Specific that a collection of elements should have length of 5

```js
cy.get("ul>li", {length: 5})
```

***

### Alias Usage

> Retrieve existing `todos` elements

```js
cy.get("ul#todos li").as("todos")

//...hack hack hack...

//later retreive the todos
cy.get("@todos")
```

***

> Alias the `submitBtn` in a `beforeEach`

```js
beforeEach(function(){
  cy.get("button[type=submit]").as("submitBtn")
})

it("disables on click", function(){
  cy.get("@submitBtn").click().should("be.disabled")
})
```

***

### More about Aliasing
For a detailed explanation of aliasing, [read more about aliasing here](aliasing).

### Related
1. [contains](contains)
2. [within](within)
3. [root](root)
