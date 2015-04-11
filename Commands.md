## Commands

The Commands API is chainable and is used to execute commands. In order to use the Commands API, you need to begin with a parent command. Once you have created a parent command you can then start chaining methods and they will execute in order one after another.

Because these operations are asynchronous, you need to use a [.then()](https://github.com/cypress-io/cypress/wiki#then) command in order to retrieve the value from the last command.

### alert

#### [cy.alert()](#alert-usage)

<br>
===
<br>

### and

> **note:** *`cy.and()` is an alias of [`cy.then()`](https://github.com/cypress-io/cypress/wiki#then).  They're 100% identical.*

#### [cy.and( *function* )](#and-usage)

`cy.and()` exists for vocal fluency and personal preference.  Cypress encourages english based sentences that most clearly convey your tests' intent.

##### and Usage

> The subject `li's` is yielded identically to `cy.then()`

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

> Sometimes `cy.and()` connects better verbally

```js
cy.get("button").as("primaryBtn").and(function($button){
  $button.toggle()
})
```

##### Related
1. [then](https://github.com/cypress-io/cypress/wiki#then)
2. [wait](https://github.com/cypress-io/cypress/wiki#wait)

<br>
===
<br>

### as

#### [cy.as( *text* )](#as-usage)

<br>
===
<br>

### assign

#### [cy.assign( *text* )](#assign-usage)

<br>
===
<br>

### blur

#### [cy.blur()](#blur-usage)

<br>
===
<br>

### check

#### [cy.check()](#check-usage)

<br>
===
<br>

### children

#### [cy.children()](#children-usage)

Get the children of each element in the set of matched elements, optionally filtered by a selector.

#### [cy.children( *selector* )](#children-selector-usage)

The `.children()` method optionally accepts a selector expression. If the selector is supplied, the elements will be filtered by testing whether they match it.

##### children Usage

```html
<ul class="level-1">
  <li class="item-i">I</li>
  <li class="item-ii">II
    <ul class="level-2">
      <li class="item-a">A</li>
      <li class="item-b">B
        <ul class="level-3">
          <li class="item-1">1</li>
          <li class="item-2">2</li>
          <li class="item-3">3</li>
        </ul>
      </li>
      <li class="item-c">C</li>
    </ul>
  </li>
  <li class="item-iii">III</li>
</ul>
```

```js
// returns [<li class="item-a"></li>, <li class="item-b"></li>, <li class="item-c"></li>]
cy.get("ul.level-2").children()
```

##### children Selector Usage

```html
<div>
  <span>Hello</span>
  <p class="selected">Hello Again</p>
  <div class="selected">And Again</div>
  <p>And One Last Time</p>
</div>
```

```js
// returns [<p class="selected">Hello Again</p>, <div class="selected">And Again</div>]
cy.get("div").children(".selected")
```

<br>
===
<br>

### clear

#### [cy.clear()](#clear-usage)

Clears an input field of it's text. It's implementation actually does `{select all}{backspace}` in [jQuery Simulate Ext](https://github.com/j-ulrich/jquery-simulate-ext)

##### clear Usage

```html
<input type="text" name="firstName" />
```

```js
cy.get("input[name=firstName]").type('Joseph').clear()
```

<br>
===
<br>

### clearCookies

**NOT IMPLEMENTED**

<br>
===
<br>

### clearLocalStorage

#### [cy.clearLocalStorage()](#clearlocalstorage-usage)

Clears all data in local storage for the focused window.

##### clearLocalStorage Usage

> Clear Local Storage

```js
// returns local storage object
cy.clearLocalStorage()
```

<br>
===
<br>

### click

#### [cy.click( *selector* )](#click-selector-usage)

Clicks the matching elements.

##### click Selector Usage

> Click the button

```html
<button type="submit">Click</button>
```

```js
// returns <button type="submit">Click</button>
cy.click("button")
```

<br>
===
<br>

### closest

#### [cy.closest( *selector* )](#closest-usage)

For each element in the set, get the first element that matches the selector by testing the element itself and traversing up through its ancestors in the DOM tree.

##### closest Usage

<br>
===
<br>

### confirm

#### [cy.confirm()](#confirm-usage)

<br>
===
<br>

### contains

#### [cy.contains( *text* )](#contains-text-usage)

Returns the first (deepest) element containing the text.  Elements can naturally contain more than just the text and still match.

Cypress automatically searches the value of `input[type='submit']` since those elements act as `buttons` as per the HTML form spec.

Additionally, Cypress will prefer these elements `input[type='submit']`, `button`, `a`, `label`.

If Cypress does not find a matching element, it will continue to retry until the [`commandTimeout`](options) has been reached.

***

#### [cy.contains( *text*, *options* )](#contains-text-options)

Pass in an options object to specify the conditions of the element.

***

#### [cy.contains( *selector*, *text* )](#contains-selector-and-text-usage)

Specify a selector to filter elements containing the text.  Cypress will **ignores** it's default preference for `input[type='submit']`, `button`, `a`, `label`.

Using a selector allows you to return *higher* up elements in the tree which contain the specific text.

***

##### contains Text Usage

> Find the deepest element containing the text `apples`

```html
<ul>
  <li>apples</li>
  <li>oranges</li>
  <li>bananas</li>
</ul>
```

```js
//returns <li>apples</li>
cy.contains("apples")
```

***

> Find the input[type='submit'] by value <br>

```html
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
<form>
  <input name="search" />
  <button>
    <i class="fa fa-search"></i>
    <span>Search</span>
  </button>
</form>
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

##### contains Text Options

***

##### contains Selector and Text Usage

> Specify a selector to return a specific element

```html
<ul>
  <li>apples</li>
  <li>oranges</li>
  <li>bananas</li>
</ul>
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

##### Notes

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

##### contains Errors

***

##### Related
1. [get](https://github.com/cypress-io/cypress/wiki#get)
2. [within](https://github.com/cypress-io/cypress/wiki#within)
3. [root](https://github.com/cypress-io/cypress/wiki#root)

<br>
===
<br>

### dblclick

#### [cy.dblclick()](#dblclick-usage)

Double-clicks the matching elements.

### dblclick Usage

> Double click anchor link

```html
<a href='#nav1'>Menu</a>
```

```js
// returns <a href='#nav1'>Menu</a>
cy.get("#nav1").dblclick()
```

<br>
===
<br>

### document

#### [cy.document()](#document-usage)

<br>
===
<br>

### drag

**NOT IMPLEMENTED**

<br>
===
<br>

### each

#### [cy.each()](#each-usage)

<br>
===
<br>

### end

#### [cy.end()](#end-usage)

Ends the Cypress command chain and returns `null`. This is equivalent to the jQuery `end()` method.

##### end Usage

> End command chain

```html
<div id="wrapper">
  <ul class="list">
    <li class="item"></li>
    <li></li>
    <li></li>
  </ul>
</div>
```

```js
// returns null
cy
  .get("#wrapper")   // sets current scope to #wrapper
    .find(".list")   // sets current scope to .list within #wrapper
      .find(".item") // sets current scope to .item within .list within #wrapper
        .end()       // resets scope to the topmost root scope
```

##### ends Within Usage

> Ends command chain up to the within scope

<br>
===
<br>

### eq

#### [cy.eq()](#eq-usage)

<br>
===
<br>

### eval

#### [cy.eval()](#eval-usage)

<br>
===
<br>

### fill

#### [cy.fill()](#fill-usage)

<br>
===
<br>

### filter

#### [cy.filter( *selector* )](#filter-usage)

Reduce the set of matched elements to those that match the selector.

<br>
===
<br>

### find

#### [cy.find( *selector* )](#find-selector-usage)

Gets the descendants of the each element in the current set of matched elements within the parent selector.

##### find Selector Usage

> Get first li within parent

```html
<ul id="parent">
  <li class="first"></li>
  <li class="second"></li>
</ul>
```

```js
// returns [<li class="first"></li>, <li class="second"></li>]
cy.get("#parent").find("li")
```

<br>
===
<br>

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

<br>
===
<br>

### focus

#### [cy.focus()](#focus-usage)

<br>
===
<br>

### focused

#### [cy.focused()](#focused-usage)

<br>
===
<br>

### get

#### [cy.get( *selector* )](#get---selector-usage)

Matches one or more DOM elements based on the CSS-based selector.  The selector can be any valid jQuery selector.

`cy.get(...)` will **always** query from the current scope (default: document), and ignore previous commands.

If Cypress does not find any matching element(s), it will continue to retry until the [`commandTimeout`](options) has been reached.

***

#### [cy.get( *selector*, *options*)](#get---selector-options-usage)

Pass in an options object to specify the conditions of the element.

***

#### [cy.get( *alias* )](#get---alias-usage)

Alternatively, pass in a '@' character to find an aliased element.

Internally Cypress keeps a cache of all aliased elements.  If the element currently exists in the DOM, it is immediately returned.  If the element no longer exists, Cypress will re-query the element based on the previous selector path to find it again.

***

##### `get` - Selector Usage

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

##### `get` - Selector Options Usage

***

##### `get` - Alias Usage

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

##### More about Aliasing
For a detailed explanation of aliasing, [read more about aliasing here](https://github.com/cypress-io/cypress/wiki#alias).

##### Related
1. [contains](https://github.com/cypress-io/cypress/wiki#contains)
2. [within](https://github.com/cypress-io/cypress/wiki#within)
3. [root](https://github.com/cypress-io/cypress/wiki#root)

<br>
===
<br>

### hash

#### [cy.hash()](#hash-usage)

<br>
===
<br>

### hover

#### [cy.hover()](#hover-usage)

**NOT IMPLEMENTED

<br>
===
<br>

### invoke

> **note:** *`cy.invoke()` is an alias of [`cy.its()`](https://github.com/cypress-io/cypress/wiki#its).  They're 100% identical.  `cy.invoke()` verbally flows better when calling methods which don't linguistically match up.*

<br>
===
<br>

### its

> **note:** *`cy.its()` is an alias of [`cy.invoke()`](https://github.com/cypress-io/cypress/wiki#invoke).  They're 100% identical.  `cy.its()` verbally flows better into an implicit assertion.*

#### [cy.its( *propertyName* )](#its-property-name-usage)

`cy.its("length")` is a convenience method for returning a property's value from the current subject.  The return value will then become the next subject.

***

#### [cy.its( *functionName* )](#its-function-usage)

`cy.its("val")` can also be used to invoke functions on the subject.  The return value from this function will then become the next subject.

***

#### [cy.its( *functionName*, \**arguments* )](#its-function-with-arguments-usage)

`cy.its("attr", "class")` will forward any additional arguments to the function call.  There are no limits to the number of arguments.

***

##### its Property Name Usage

> The current subject's `length` property becomes the new subject

```js
cy.get("ul li").its("length").then(function(length){
  // the Number length is the current subject now
})
```

***

> Easy implicit subject assertions

```js
cy.get("ul li").its("length").should("eq", 3)
```

***

##### its Function Usage

> Functions are automatically invoked

```js
cy
  .get("input")
    .type("cypress")
    .type(" is")
    .type(" great")
  .its("val").should("eq", "cypress is great")
```

***

> Useful for 3rd party plugins

```js
// as a slightly verbose approach
cy.get("input").its("getKendoDropDownList").and(function(dropDownList){
  // the return of $input.getKendoDropDownList() has now become the new subject

  // whatever the select method returns becomes the next subject after this
  return dropDownList.select("apples")
})
```

`cy.its()` compliments `cy.invoke()` and should be used interchangably.  We can rewrite the previous example in a more terse way and add an assertion.

```js
cy
  .get("input")
    .invoke("getKendoDropDownList")
    .invoke("select", "apples")
  .its("val").should("eq", "apples")
```

***

##### its Function with Arguments Usage

> Arguments are automatically forwarded to the function

```js
cy.get("button").click().its("attr", "class").should("not.eq", "enabled")
```

This is the same as the following explicit assertion:

```js
cy.get("button").click().then(function($button){
  expect($button.attr("class")).not.to.eq("enabled")
})
```

Additionally the same as jquery-chai assertions:

```js
cy.get("button").click().then(function($button){
  expect($button).not.to.have.class("enabled")
})
```

***

> Don't use `cy.its()` unless necessary <br>
> This is the most terse way of writing the previous examples

```js
cy.get("button").click().should("not.have.class", "enabled")
```

***

##### its Errors
* can not start a sequence of commands
* may only be called on existing subject
* undefined properties or functions will throw

***

##### Related
1. [invoke](https://github.com/cypress-io/cypress/wiki#invoke)

<br>
===
<br>

### last

#### [cy.last()](#last-usage)

Reduce the set of matched elements to the final one in the set. This command does not accept any arguments.

<br>
===
<br>

### location

#### [cy.location()](#location-usage)

<br>
===
<br>

### map

#### [cy.map()](#map-usage)

Pass each element in the current matched set through a function, producing a new object containing the return values.

<br>
===
<br>

### mock

#### [cy.mock()](#mock-usage)

<br>
===
<br>

### navigate

#### [cy.navigate()](#navigate-usage)

<br>
===
<br>

### next

#### [cy.next()](#next-non-selector-usage)

Get the immediately following sibling of each element in the set of matched elements. If a selector is provided, it retrieves the next sibling only if it matches that selector.

#### [cy.next( *selector* )](#next-selector-usage)

Get the immediately following sibling of each element in the set of matched elements. If a selector is provided, it retrieves the next sibling only if it matches that selector.

##### next Non Selector Usage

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

##### next Selector Usage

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

<br>
===
<br>

### ng (binding)

<br>
===
<br>

### ng (model)

<br>
===
<br>

### ng (repeater)

<br>
===
<br>

### not

#### [cy.not( *selector* )](#not-selector-usage)

Remove elements from the set of matched elements. Opposite of [.filter()](https://github.com/cypress-io/cypress/wiki#filter)

<br>
===
<br>

### options

#### [cy.options()](#options-usage)

<br>
===
<br>

### parent

#### [cy.parent()](#parent-usage)

Get the parent of each element in the current set of matched elements.

#### [cy.parent( *selector* )](#parent-selector-usage)

Get the parent of each element in the current set of matched elements filtered by selector.

<br>
===
<br>

### parents

#### [cy.parents()](#parents-usage)

Get the ancestors of each element in the current set of matched elements.

#### [cy.parents( *selector* )](#parents-selector-usage)

Get the ancestors of each element in the current set of matched elements filtered by selector

<br>
===
<br>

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

<br>
===
<br>

### root

#### [cy.root()](#root-usage)

<br>
===
<br>

### route

#### [cy.route( *url*, *response* )]()

Navigates the focused window to a new URL.

By default, `cy.route()` will assume the route is of `method: "GET"` and `status: 200`. This can be overwritten by passing in a method or status to the route.

##### route Short Form (method "GET")
```js
cy.route(/users/, {items: [{id: 108, name: "John Doe"}]})
```

##### route Short Form (method "DELETE")
```js
cy.route("DELETE", /users\/\d+/, {})
```

##### route Long Form (method "GET")
```js
cy.route({
  url: /users/,
  response: {
    items: [
      {
        id: 108,
        name: "John Doe"
      }
    ]
  }
})
```

##### route Long Form (method "DELETE" / status 412)
```js
cy.route({
  method: "DELETE",
  url: /user\/\d+/,
  status: 412,
  response: {
    rolesCount: 45
  }
})
```
<br>
===
<br>

### server

#### [cy.server()](#server-usage)

<br>
===
<br>

### should

#### [cy.should()](#should-usage)

<br>
===
<br>

### siblings

#### [cy.siblings()](#siblings-usage)

Get the siblings of each element in the set of matched elements.

#### [cy.siblings( *selector* )](#siblings-selector-usage)

Get the siblings of each element in the set of matched elements filtered by a selector.

<br>
===
<br>

### spy

#### [cy.agents().spy()](#spy-usage)

<br>
===
<br>

### stub

#### [cy.agents().stub()](#stub-usage)

<br>
===
<br>

### submit

#### [cy.submit()](#submit-usage)

Submits the element, if it is a form.

##### submit Usage

> Submit a form

```html
<form id="contact">
  <input type="text" name="message">
  <button type="submit">Send</button>
</form>
```

```js
// returns <form id="contact"></form>
cy].get("#contact").submit()
```

<br>
===
<br>

### then

> **note:** *`cy.then()` is an alias of [`cy.and()`](https://github.com/cypress-io/cypress/wiki#and).  They're 100% identical.*

#### [cy.then( *function* )](#then-usage)

`cy.then()` will yield you the current subject as the first argument.  Be sure to read about [commands](commands) in detail if this sounds unfamiliar.

`cy.then()` is modeled identically to the way `Promises` work in Javascript.  Whatever is returned from the callback function becomes the new subject, and will flow into the next commands, with the exception of `null` and `undefined`.

When `null` or `undefined` is returned by the callback function, the subject will not be modified and will instead carry over to next command.

Just like `Promises`, you can return any compatible `thenable` (anything that has a `.then()` interface) and Cypress will wait for that to resolve before continuing forward through the chain of commands.

***

##### then Usage

> The element `input` is yielded

```js
cy.get("form").find("input").then(function($input){
  // work with $input subject here
  // we can potentially use it within an assertion
  // or just call some methods on it and return a new subject
})
```

***

> Asserting explicitly about the subject `li's`

```js
cy.get("#todos li").then(function($lis){
  expect($lis).to.have.length(3)
  expect($lis.eq(0)).to.contain("walk the dog")
  expect($lis.eq(1)).to.contain("feed the cat")
  expect($lis.eq(2)).to.contain("write javascript")
})
```

Normally you'd use implicit subject assertions via [should](https://github.com/cypress-io/cypress/wiki#should) or [to](https://github.com/cypress-io/cypress/wiki#to), but it's sometimes convenient to write explicit assertions about a given subject.

**Note:** *any errors raised by failed assertions will immediately bubble up and cause the test to fail.  This is opposite of [`wait`](https://github.com/cypress-io/cypress/wiki#wait).*

***

> The subject is changed by returning `{foo: 'bar'}`

```js
cy.then(function(){
  return {foo: "bar"}
}).then(function(obj){
  // subject is now the obj {foo: "bar"}
})
```

***

> Cypress waits for the Promise to resolve before continuing

```js
// if using Q
cy.get("button").click().then(function($button){
  var p = Q.defer()

  setTimeout(function(){
    p.resolve()
  }, 5000)

  return p.promise
})


// or bluebird
cy.get("button").click().then(function($button){
  return Promise.delay(5000)
})


// or jquery deferred's
cy.get("button").click().then(function($button){
  var df = $.Deferred()

  setTimeout(function(){
    df.resolve()
  }, 5000)

  return df
})
```

***

> returning `null` or `undefined` will not modify the subject

```js
cy.get("form").then(function($form){
  console.log("form is:", $form)
  // undefined is returned here, therefore
  // the $form subject will automatically
  // carry over and allow for continued chaining
}).find("input").then(function($input){
  // we have our real $input element here since
  // our form element carried over and we called
  // .find("input") on it
})
```

##### Related
1. [and](https://github.com/cypress-io/cypress/wiki#and)
2. [wait](https://github.com/cypress-io/cypress/wiki#wait)

<br>
===
<br>

### title

#### [cy.title()](#title-usage)

<br>
===
<br>

### to

#### [cy.to()](#to-usage)

<br>
===
<br>

### type

#### [cy.type( *text* )](#type-text-usage)

Types into the element.

##### type Text Usage

> Type into the textarea.

```html
<form>
  <textarea rows="4" cols="50"></textarea>
</form>
```

```js
// returns <textarea rows="4" cols="50"></textarea>
cy.get("textarea").type("Hello world")
```

<br>
===
<br>

### uncheck

#### [cy.uncheck()](#uncheck-usage)

<br>
===
<br>

### until

#### [cy.until()](#until-usage)

<br>
===
<br>

### url

#### [cy.url()](#url-usage)

<br>
===
<br>

### visit

#### [cy.visit( *url* )](#visit-usage)

***

#### [cy.visit( *url*, *options* )](#visit-usage)

***

##### visit usage

<br>
===
<br>

### wait

#### [cy.wait( *cb*)](#wait-callback-usage)

run the function until returns true

#### [cy.wait( *alias* )](#wait-alias-usage)

wait until route is found

##### wait Callback Usage
```js
cy.get(".collapse-target").wait(function($target) {
  expect($target).to.have.class("collapse")
})
```
##### wait Alias Usage
```js
cy
  .route({
    method: "PUT",
    url: /^\/accounts\/\d+/,
    response: {},
  }).as("accountPut")

cy
  .get("form").submit()
  .wait("@accountPut").its("requestJSON")
    .should("have.property", "teamIds")
    .to("deep.eq", [1, 2])
```

<br>
===
<br>

### window

#### [cy.window()](#window-usage)

<br>
===
<br>

### within

#### [cy.within( *function* )](#within-usage)

***

##### within Usage

```html
<form>
  <input name="email" type="email">
  <input name="password type="password">
  <button type="submit">Login</button>
</form>
```

```js
cy.get("form").within(function(){
  cy
    .get("input[name='email']").type("john.doe@email.com")
    .get("input[name='password']").type("password")
    .root().submit()
})
```

<br>
===
<br>