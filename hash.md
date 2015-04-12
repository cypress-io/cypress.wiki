### [cy.hash()](#usage)

Returns the current hash in the URL as a string.

***

### Usage

> Assert the hash is correct

```js
// URL is currently: http://localhost:8000/app/#/users/1
// hash() will return '/users/1'
cy.hash().should("eq", "/users/1")
```

> Assert the hash matches via regex

```js
cy
  .get("#images li").find("a").click()
  .hash().should("match", /\images\/.+$/)
```

***

### Notes

> Hash is a shortcut for cy.location().hash

These 3 expectations are all the same.

```js
// verbose
cy.location().then(function(location){
  expect(location.hash).to.eq("/users/1")
})

// better
cy.location().its("hash").should("eq", "/users/1")

// best
cy.hash().should("eq", "/users/1")
```

### Related
1. [location](location)
1. [url](url)