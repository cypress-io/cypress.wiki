#### [cy.contains( *text* )](#text-usage)

Returns the first (deepest) element containing the text.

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

> Cypress will favor `button`

TODO

***

> Cypress will favor `a`

TODO

***

> Cypress will favor `label`

TODO

***

> Only the first matched element will be returned

TODO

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
//technically the <html>, <body>, <ul>, and <li> all contain "apples"

//normally Cypress would return the <li> since that is the deepest first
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
//contains is now scoped to the aside element and will
//only search its DOM descendents for the content
cy.get("#main-container").find("aside").contains("Add a user")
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
//you can also do this (which is the most typical example)
cy
  .contains("Delete User").click()

  //by using the parent command .get(...) we automatically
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