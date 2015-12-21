#### **New to Cypress?** [Read about XHR strategy first.](xhr)

***

### [cy.wait( *number* )](#number-usage)

Wait a specific amount of `ms` before resolving and continuing onto the next command.

***

### [cy.wait( *alias* )](#alias-usage)

Wait until the matching aliased XHR has a response.

***

### [cy.wait( *\[alias1*, *alias2*, *alias3\]* )](#alias-array-usage)

Wait for an array of aliases to have responses.

***

## Number Usage

```js
// Wait 500ms before resolving
cy.wait(500)
```

***

## Alias Usage

#### Wait for a specific XHR to finish

```js
// Wait for the route aliased as `getAccount` to respond
// without actually changing or stubbing its response
cy
  .server()
  .route(/accounts\/d+/).as("getAccount")
  .visit("/accounts/123")
  .wait("@getAccount").then(function(xhr){
    // we can now access the low level xhr
    // which contains the request body,
    // response body, status, etc
  })
```

#### Wait automatically increments responses

```js
// each time we cy.wait() for an alias Cypress will
// wait for the next nth matching request
cy
  .server()
  .route(/books/, []).as("getBooks")
  .get("#books").type("Grendel")

  // wait for the first response to finish
  .wait("@getBooks")

  // the results should be empty because we
  // responded with an empty array first
  .get("#book-results").should("be.empty")

  // now re-route the books endpoint and force it to
  // have a response this time
  .route(/books/, [{name: "Emperor of all maladies"}])

  .get("#books").type("Emperor of")

  // now when we wait for 'getBooks' again Cypress will
  // automatically know to wait for the 2nd response
  .wait("@getBooks")

  // we responded with 1 book item so now we should
  // have one result
  .get("#book-results").should("have.length", 1)
```

***

## Alias Array Usage

You can pass an array of aliases which will be waited on before resolving.

```js
cy
  .server()
  .route(/users/).as("getUsers")
  .route(/activities/).as("getActivities")
  .route(/comments/).as("getComments")
  .visit("/dashboard")
  .wait(["@getUsers", "@getActivities", "getComments"])
  .then(function(xhrs){
    // xhrs will now be an array of matching XHR's
    // xhrs[0] <-- getUsers
    // xhrs[1] <-- getActivities
    // xhrs[2] <-- getComments
  })
```

You could also use the [`spread`](spread) command here to spread out this array into multiple arguments.

```js
cy
  .server()
  .route(/users/).as("getUsers")
  .route(/activities/).as("getActivities")
  .route(/comments/).as("getComments")
  .wait(["@getUsers", "@getActivities", "getComments"])
  .spread(function(getUsers, getActivities, getComments){
    // each XHR is now an individual argument
  })
```

***

## Command Log

```js
cy
  .server()
  .route("PUT", /users/, {}).as("userPut")
  .get("form").submit()
  .wait("@userPut")
    .its("url").should("include", "users")
```

The commands above will display in the command log as:

<img width="584" alt="screen shot 2015-11-29 at 2 20 53 pm" src="https://cloud.githubusercontent.com/assets/1271364/11459433/7eabc516-96a4-11e5-90c3-19f8e49a0b0c.png">

When clicking on `wait` within the command log, the console outputs the following:

<img width="952" alt="screen shot 2015-11-29 at 2 21 11 pm" src="https://cloud.githubusercontent.com/assets/1271364/11459434/81132966-96a4-11e5-962f-41718b49b142.png">

***

## Related
1. [server](server)
2. [route](route)
3. [as](as)