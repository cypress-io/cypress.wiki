### [cy.location()](#usage)

Returns an object literal which matches the `window.location` spec.

Given a remote URL of:

`http://localhost:8000/app/index.html?q=brian#/users/123/edit`

An object would be returned with the following properties:

Key | Type | Returns
--- | --- | ----
hash | string | #/users/123/edit
host | string | localhost:8000
hostname | string | localhost
href | string | http://localhost:8000/app/index.html?q=brian#/users/123/edit
origin | string | http://localhost:8000
pathname | string | /app.index.html
port | string | 8000
protocol | string | http:
search | string | ?q=brian
toString | function | http://localhost:8000/app/index.html?q=brian#/users/123/edit

***

### Usage

> Test a redirect works

```js
// we should be redirected to the login page
cy
  .visit("http://localhost:3000/admin")
  .location().its("pathname").should("eq", "/login")
```

***

> Test searching for a user

```js
// we can yield the location subject and work with
// it directly as an object
cy
  .get("#search").type("brian{enter}")
  .location().then(function(location){
    expect(location.search).to.eq("?search=brian")
    expect(location.pathname).to.eq("/users")
    expect(location.toString()).to.eq("http://localhost:8000/users?search=brian")
  })
```

***

### Notes

> Do not use `window.location`

Let's examine the following scenario:

```js
// get our remote window and log out
// the window.location object
cy.window().then(function(window){
  console.log(window.location)
})
```

```js
// go through the location command
// and log out this object
cy.location().then(function(location){
  console.log(location)
})
```

Cypress automatically normalizes the `cy.location()` command and strips out extrenuous values and properties found in `window.location`.

Also the object literal returned by `cy.location()` is just a basic object literal, not the special `window.location` object.

When changing properties on the real `window.location` object, it will force the browser to navigate away.

In Cypress, the object we returned is a plain object, and changing or affecting its properties will have no effect on navigation.

***

### Related
1. [hash](hash)
1. [url](url)