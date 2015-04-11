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

### alert

### and

> **note:** *`cy.and(...)` is an alias of [`cy.then(...)`](then).  They're 100% identical.*

#### [cy.and( *function* )](#and-usage)

`cy.and(...)` exists for vocal fluency and personal preference.  Cypress encourages english based sentences that most clearly convey your tests' intent.

### And Usage

> The subject `li's` is yielded identically to `cy.then(...)`

```js
cy.get("#todos li").and(function($lis){
  expect($lis).to.have.length(3)
  expect($lis.eq(0)).to.contain("walk the dog")
  expect($lis.eq(1)).to.contain("feed the cat")
  expect($lis.eq(2)).to.contain("write javascript")
})
```
Normally you'd use implicit subject assertions via [should](should) or [to](to), but it's sometimes convenient to write explicit assertions about a given subject.

***

> Sometimes `cy.and(...)` connects better verbally

```js
cy.get("button").as("primaryBtn").and(function($button){
  $button.toggle()
})
```

***

### Errors

***

### Related
1. [then](then)
2. [wait](wait)

### as

### assign

### blur

### check

### children

### clear

#### [cy.clear()]

Clears an input field of it's text. It's implementation actually does `{select all}{backspace}` in [jQuery Simulate Ext](https://github.com/j-ulrich/jquery-simulate-ext)

### Usage

```html
<input type="text" name="firstName" />
```

```js
cy.get("input[name=firstName]").type('Joseph').clear()
```

### clearCookies

**NOT IMPLEMENTED**

### clearLocalStorage

#### [cy.clearLocalStorage()](#usage)

Clears all data in local storage for the focused window.

### Usage

> Clear Local Storage

```js
// returns local storage object
cy.clearLocalStorage()
```

### click

#### [cy.click( *selector* )](#selector-usage)

Clicks the matching elements.

### Selector Usage

> Click the button

```html
<button type="submit">Click</button>
```

```js
// returns <button type="submit">Click</button>
cy.click("button")
```

### closest

### confirm

### contains

#### [cy.contains( *text* )](#text-usage)

Returns the first (deepest) element containing the text.  Elements can naturally contain more than just the text and still match.

Cypress automatically searches the value of `input[type='submit']` since those elements act as `buttons` as per the HTML form spec.

Additionally, Cypress will prefer these elements `input[type='submit']`, `button`, `a`, `label`.

If Cypress does not find a matching element, it will continue to retry until the [`commandTimeout`](options) has been reached.

***

#### [cy.contains( *text*, *options* )](#text-options)

Pass in an options object to specify the conditions of the element.

***

#### [cy.contains( *selector*, *text* )](#selector-and-text-usage)

Specify a selector to filter elements containing the text.  Cypress will **ignores** it's default preference for `input[type='submit']`, `button`, `a`, `label`.

Using a selector allows you to return *higher* up elements in the tree which contain the specific text.

***

### Text Usage

> Find the deepest element containing the text `apples`

```html
<html>
  <body>
    <ul>
      <li>apples</li>
      <li>oranges</li>
      <li>bananas</li>
    </ul>
  </body>
</html>
```

```js
//returns <li>apples</li>
cy.contains("apples")
```

***

> Find the input[type='submit'] by value <br>

```html
<html>
  <body>
    <div id="main">
      <form>
        <div>
          <label>name</label>
          <input name="name" />
        </div>
        <div>
          <label>age</label>
          <input name="age" />
        </div>
        <input type="submit" value="submit the form!" />
      </form>
    </div>
  </body>
</html>
```

```js
//get the form element
//search inside its descendents for the content 'submit the form!'
//find the input[type='submit'] element
//click it
cy.get("form").contains("submit the form!").click()
```

***

> Cypress will favor `button` of any type

```html
<html>
  <body>
    <form>
      <input name="search" />
      <button>
        <i class="fa fa-search"></i>
        <span>Search</span>
      </button>
    </form>
  </body>
</html>
```

```js
//let's make sure the <i> has the class: "fa-search"

//even though the <span> is the deepest element which contains: "Search"
//Cypress will automatically favor button elements higher in the chain

//in this case the <button> is returned which is why we can now drill
//into its children
cy.contains("Search").children("i").should("have.class", "fa-search")
```

***

> Cypress will favor `a`

```html
<html>
  <body>
    <nav>
      <a href="/dashboard">
        <i class="fa fa-dashboard"></i>
        <span>Dashboard</span>
      </a>
      <a href="/users">
        <i class="fa fa-users"></i>
        <span>Users</span>
      </a>
      <a href="/signout">
        <i class="fa fa-sign-out"></i>
        <span>Sign Out</span>
      </a>
    </nav>
  </body>
</html>
```

```js
//even though the <span> is the deepest element which contains: "Sign Out"
//Cypress will automatically favor anchor elements higher in the chain

//in this case we can assert something about the anchors properties
cy.get("nav").contains("Sign Out").should("have.attr", "href", "/signout")
```

***

> Cypress will favor `label`

```html
<html>
  <body>
    <form>
      <label>
        <span>Name:</span>
        <span>
          <input name="name" />
        </span>
      </label>
      <label>
        <span>Age:</span>
        <span>
          <input name="age" />
        </span>
      </label>
      <button type="submit">Submit</button>
    </form>
  </body>
</html>
```

```js
//even though the <span> is the deepest element which contains: "Age"
//Cypress will automatically favor label elements higher in the chain

//additionally we can omit the colon as long as the element contains
//at least the text

//in this case we can easily target the input
//because the label is returned
cy.contains("Age").find("input").type("29")
```

***

> Only the first matched element will be returned

```html
<html>
  <body>
    <ul id="header">
      <li>Welcome, John Doe</li>
    </ul>
    <div id="main">
      <span>These users have 10 connections with John Doe</span>
      <ul>
        <li>User 1</li>
        <li>User 2</li>
        <li>User 3</li>
      </ul>
    </div>
  </body>
</html>
```

```js
//this will return the <li> in the #header since that is the first
//element which contains the text "John Doe"
cy.contains("John Doe")

//if you want to select the <span> inside of #main instead you
//need to scope the contains first

//now the <span> is returned
cy.get("#main").contains("John Doe")
```

***

### Text Options

***

### Selector and Text Usage

> Specify a selector to return a specific element

```html
<html>
  <body>
    <ul>
      <li>apples</li>
      <li>oranges</li>
      <li>bananas</li>
    </ul>
  </body>
</html>
```

```js
//technically the <html>, <body>, <ul>, and first <li> all contain "apples"

//normally Cypress would return the first <li> since that is the deepest first
//element which contains: "apples"

//to override this behavior, by passing a 'ul' selector we return the ul
//element since it also contains the text

//returns <ul>...</ul>
cy.contains("ul", "apples")
```

***

### Notes

`cy.contains` is a dual command.  This means it can act as both a `parent` and a `child`.  Read more about [`commands`](commands) if this is unfamiliar.

Because it is a dual command it can either **begin** a chain of commands or work off of an **existing** chain.

Read more about [`chaining`](chaining) here.

***

> Start a chain of commands

```js
//search from the root scope (default: document)
cy.contains("some content")
```

***

> Find content within an existing scope

```js
//search within an existing subject for the content
//contains is now scoped to the <aside> element and will
//only search its DOM descendents for the content
cy.get("#main").find("aside").contains("Add a user")
```

***

> Be wary of chaining multiple contains <br>

```js
//let's imagine a scenario where you click a User's Delete button
//and a dialog appears asking you to confirm this deletion.

//the following will not work:
cy
  .contains("Delete User").click()

  //because this is chained off of the existing subject
  //Cypress will look inside of the existing subject
  //for the new content

  //in other words Cypress will look inside of the element
  //containing "Delete User" for the content: "Yes I'm sure!"
  .contains("Yes, I'm sure!").click()

```

***

> End previous chains to get back to the root scope <br>

```js
cy
  //explicitly .end() the previous chain
  .contains("Delete User").click().end()

  //Cypress will now search the root scope
  //for this content (default: document)
  .contains("Yes, I'm sure!").click()
```

```js
//alternatively just call cy again which
//automatically creates a new chain from the root scope
cy.contains("Delete User").click()
cy.contains("Yes I'm sure!").click()
```

```js
//you can also do this
cy
  .contains("Delete User").click()

  //by using the parent command .get() we automatically
  //abort previous chains and change the scope to #dialog
  //which contains the content we're looking for
  .get("#dialog").contains("Yes I'm sure!").click()
```

***

### Errors

***

### Related
1. [get](get)
2. [within](within)
3. [root](root)

### dblclick

### document

### drag

### each

### end

### eq

### eval

### fill

### filter

### find

### first

### focus

### focused

### get

### hash

### hover

### invoke

### its

### last

### location

### map

### mock

### navigate

### next

### ng (binding)

### ng (model)

### ng (repeater)

### not

### options

### parent

### parents

### prev

### root

### route

### server

### should

### siblings

### spy

### stub

### submit

### then

### title

### to

### type

### uncheck

### until

### url

### visit

### wait

### window

### within