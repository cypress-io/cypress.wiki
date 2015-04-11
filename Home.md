# Cypress.io
Cypress is a test engine that runs unit and integration tests in your browser.

## [Changelog](Changelog)

## Core Concepts
* [overview]
* [commands]
  - async everything
  - subjects
  - framework
  - event simulation
  - customizing / extending
* [assertions]
  - explicit
  - implicit
  - customizing
* [aliasing]
  - hooks
  - macros
* [tools]
  - mocha
  - chai
  - jquery-chai
  - sinon
  - sinon-chai
* [debugging]
* [analytics]

## Getting Started
* [installation]
* [configuration]
* [writing specs]
  - browserify
  - require.js
  - snockets
* [running tests]
* [continuous integration]

## Examples
* [TodoMVC]
* [angular phonecat]
* [rails tutorial]
* [ember demo]
* [require.js]
* [browserify]
* [async (simple)]
* [async (complex)]

## Commands API
### Querying

#### Get

#### [cy.get( *selector* )](#selector-usage)

Matches one or more DOM elements based on the CSS-based selector.  The selector can be any valid jQuery selector.  `cy.get(...)` will **always** query from the current scope (default: document), and ignore previous commands.

If Cypress does not find any matching element(s), it will continue to retry until the [`commandTimeout`](options) has been reached.

***

#### [cy.get( *selector*, *options*)](#selector-options)

Pass in an options object to specify the conditions of the element.

***

#### [cy.get( *alias* )](#alias-usage)

Alternatively, pass in a '@' character to find an aliased element.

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

### Selector Options

***

### Alias Usage

> Retreive existing `todos` elements

```js
cy.get("ul#todos li").as("todos")

//...hack hack hack...

//later retrive the todos
cy.get("@todos")
```

***

> Alias the `submitBtn` in a `beforeEach`

```js
beforeEach(function(){
  cy.get("button[type=submit]").as("submitBtn").click()
})

it("disables on click", function(){
  cy.get("@submitBtn").should("be.disabled")
})
```

***

### More about Aliasing
For a detailed explanation of aliasing, [read more about aliasing here](aliasing).

***

### Errors

***

### Related
1. [contains](contains)
2. [within](within)
3. [root](root)

* [contains](contains)
* [within](within)
* [root](root)

##### Connectors
* [then](then)
* [and](and)
* [its](its)
* [invoke](invoke)

##### Assertions
* [should](should)
* [eventually](eventually)

#### Navigation
* [visit](visit)
* [navigate](navigate)

##### AJAX / XHR
* [server](server)
* [route](route)

##### Spies / Stubs / Mocks
* [spy](spy)
* [stub](stub)
* [mock](mock)

##### Alerts / Confirms
* [alert](alert)
* [confirm](confirm)

##### Location (URL)
* [location](location)
* [url](url)
* [hash](hash)

##### Window
* [window](window)
* [title](title)
* [document](document)

##### Actions
* [type](type)
* [click](click)
* [dblclick](dblclick)
* [submit](submit)
* [hover](hover)
* [drag](drag)
* [check](check)
* [uncheck](uncheck)
* [fill](fill)
* [clear](clear)
* [focus](focus)
* [blur](blur)

##### Aliasing
* [as](as)
* [assign](assign)

##### Waiting
* [wait](wait)
* [until](until)

##### Angular
* [ng (model)](ng_model)
* [ng (repeater)](ng_repeater)
* [ng (binding)](ng_binding)

##### DOM Traversal
* [find](find)
* [each](each)
* [map](map)
* [filter](filter)
* [children](children)
* [eq](eq)
* [closest](closest)
* [first](first)
* [last](last)
* [next](next)
* [parent](parent)
* [parents](parents)
* [prev](prev)
* [siblings](siblings)

##### Local Storage
* [clearLocalStorage](clearLocalStorage)

##### Cookies
* [clearCookies](clearCookies)

##### Debugging
* [debug](debug)
* [inspect](inspect)

##### Misc
* [focused](focused)
* [end](end)
* [wrap](wrap)
* [eval](eval)
* [options](options)