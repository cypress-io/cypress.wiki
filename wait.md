### [cy.wait( *number* )](#number-usage)

Wait a specific amount of `ms` before resolving and continuing onto the next command.

***

### [cy.wait( *alias* )](#alias-usage)

wait until the `nth` request matches this route alias

***

### Number Usage

#### Wait 500ms before resolving

```js
cy.wait(500)
```

***

### Alias Usage

#### Wait for the route aliased as `putAccount` to respond.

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

***

### Command Log

```js
cy
  .route("PUT", /^\/users\/\d+/, "fixture:user").as("userPut")
  .get("form").submit().wait("@userPut")
    .its("url").should("contain", "users")
```

The commands above will display in the command log as:

<img width="584" alt="screen shot 2015-11-29 at 2 20 53 pm" src="https://cloud.githubusercontent.com/assets/1271364/11459433/7eabc516-96a4-11e5-90c3-19f8e49a0b0c.png">

When clicking on `wait` within the command log, the console outputs the following:

<img width="952" alt="screen shot 2015-11-29 at 2 21 11 pm" src="https://cloud.githubusercontent.com/assets/1271364/11459434/81132966-96a4-11e5-962f-41718b49b142.png">

***

### Related
1. [route](route)
2. [as](as)