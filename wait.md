#### [cy.route( *cb*)](#callback-usage)

run the function until returns true

#### [cy.route( *alias* )](#alias-usage)

wait until route is found

#### Callback Usage
```js
cy.get(".collapse-target").wait(function($target) {
  return expect($target).to.have["class"]("collapse");
});
```
#### Alias Usage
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