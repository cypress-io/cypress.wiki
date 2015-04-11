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