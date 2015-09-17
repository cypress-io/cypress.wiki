#### **New to Cypress?** [Read about assertions first.](assertions)

***

`cy.and` makes assertions about the current subject.

When chaining multiple assertions together, `cy.and` reads very well.

`cy.and` is identical to [`cy.should`](should).

***

## Chaining Assertions

```js
cy.get("button").should("have.class", "active").and("not.be.disabled")
```

***

## Asserting On Subject Changes

```html
<!-- App Code -->
<ul>
  <li>
    <a href="users/123/edit">Edit User</a>
  </li>
</ul>
```

```js
cy
  // subject is now <a>
  .get("a")

  // assert <a> contains text: "Edit User"
  // subject is still the <a>
  .should("contain", "Edit User")

  // assert subject has 'href' attribute
  // subject now changes to return value from the 'href' attribute
  .and("have.attr", "href")

  // assert that the string returned from 'href'
  // matches the RegExp /users/
  // the subject is still the same string
  .and("match", /users/)

  // assert that the string does not
  // have a '#' character within it
  .and("not.include", "#")
```

***

## Notes

If you've worked in `Chai` before, you will recognize that `cy.and` matches the same fluent assertion syntax.

Take this *explicit* assertion for example:

```js
expect({foo: "bar"}).to.have.property("foo").and.eq("bar")
```

`cy.and` reproduces this same assertion behavior.

***

### Related
1. [should](should)
2. [Assertions](assertions)