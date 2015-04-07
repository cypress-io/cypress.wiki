#### [cy.route( *alias* )]()

#### Example of `cy.wait()` for route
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