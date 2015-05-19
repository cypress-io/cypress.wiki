> **note:** [`cy.and`](and) is an synonym of [`cy.should`](should)

`cy.and` exists because it grammatically flows better when chaining together multiple assertions.

Take this **explicit** assertion for example in raw `chai`.

```js
expect({foo: "bar"}).to.have.property("foo").and.eq("bar")
```

Cypress adds the `and` method to reproduce this same assertion behavior.

It works well when the subject is changed by an assertion, but also when the subject remains the same.

***

> Chain assertions together about the same subject

```js
cy.get("button").should("have.class", "active").and("not.be.disabled")
```

***

> Chain assertions together when the subject changes

```html
<ul>
  <li>
    <a href="users/123/edit">Edit User</a>
  </li>
</ul>
```

```js
// 'have.attr' changes the subject to the return of the 'href' attribute
// which returns the string: 'users/123/edit' which match using a regex
cy.get("a").should("have.attr", "href").and("match", /users\/\d+\/edit/)
```

***

### Related
1. [should](should)
