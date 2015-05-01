### [cy.wait( *number* )](#number-usage)

Wait a specific amount of `ms` before resolving and continuing onto the next command.

***

### [cy.wait( *function* )](#function-usage)

run the function until it does not throw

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

### Function Usage

```js
cy.get(".collapse-target").wait(function($target) {
  expect($target).not.to.have.class("collapsing")
  expect($target).to.have.class("collapsed")
})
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

