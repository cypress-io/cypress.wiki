### [cy.wait( *number* )](#number-usage)

Wait a specific amount of `ms` before resolving and continuing onto the next command.

***

### [cy.wait( *alias* )](#alias-usage)

wait until the `nth` request matches this route alias

***

### Number Usage

```js
// wait 500ms before resolving
cy.wait(500)
```

***

### Alias Usage

```js
cy
  .route({
    method: "PUT",
    url: /^\/accounts\/\d+/,
    response: {},
  }).as("putAccount")

cy
  .get("form").submit()
  .wait("@putAccount").its("requestJSON")
    .should("have.property", "teamIds")
    .and("deep.eq", [1, 2])
```

