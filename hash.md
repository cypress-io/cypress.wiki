### [cy.hash()](#usage)

Returns the current URL hash as a string, including the `#` character.

If no `#` character is present, an empty string will be returned.

***

### Usage

#### Assert the hash is `#/users/1`

Given this remote URL:
`http://localhost:8000/app/#/users/1`

Hash would return `#/users/1`

```js
cy.hash().should("eq", "#/users/1") // => true
```

***

#### Assert the hash matches via regex

```html
<ul id="users">
  <li>
    <a href="#/users/8fc45b67-d2e5-465a-b822-b281d9c8e4d1">
      <img src="/some/picture.png" />
    </a>
  </li>
</ul>
```

```js
cy
  .get("#users li").find("a").click()
  .hash().should("match", /users\/.+$/) // => true
```

***

### Notes

#### Hash is a shortcut for `cy.location().hash`

These 3 assertions are all the same.

```js
// verbose
cy.location().then(function(location){
  expect(location.hash).to.eq("#/users/1")
})

// better
cy.location().its("hash").should("eq", "#/users/1")

// best
cy.hash().should("eq", "#/users/1")
```

***

### Related
1. [location](location)
1. [url](url)