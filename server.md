#### **New to Cypress?** [Read about XHR strategy first.](xhr)

Use `cy.server` to control the behavior of requests and responses.

### [cy.server()](#default-usage)

Start a server to begin routing responses to your requests.

***

### [cy.server( *options* )](#options-usage)

`cy.server` takes options that are used for 2 different purposes:

1. As defaults which are merged into `cy.route`
2. As configuration behavior for all requests

The following options will automatically be merged in as defaults for `cy.route`

Option | Default | Notes
--- | --- | ---
delay | 0 | Default delay for responses
method | GET | Default method to match against requests
status | 200 | Default response Status code
headers | null | Default response Headers
response | null | Default response Body
onRequest | null | Default function callback when a request is sent
onResponse | null | Default function callback when a response is returned
stub | true | Whether cy.routes should stub responses

And these options control the behavior of the server affecting all requests.

Option | Default | Notes
--- | --- | ---
enable | true | Pass `false` to disable all routes within a single test
force404 | true | Forces requests which don't match your routes to be sent back `404`.
whitelist | function | A function which whitelists requests from ever being logged or stubbed. By default this matches against asset-like requests such as `.js`, `.jsx`, `.html`, `.css`, etc

***

## Default Usage

#### Start a server

```js
cy.server()
```

By default after starting a server:
- Any request which does not match a `cy.route` will be sent `404`
- Any request that matches the `options.whitelist` function will **NOT** be logged or stubbed. In other words it is "whitelisted" and ignored.
- You will see requests named as `XHR Stub` in the Command Log.

***

## Options Usage

#### Change the default delay for all routes

```js
// delay each response 1500ms
cy.server({delay: 1500})
```

Adding delay helps simulate real world network latency. Normally stubbed responses return in under <20ms. Adding a delay can help you visualize how your application's state reacts to requests that are in flight.

***

#### Prevent sending 404's to unmatched requests

By default, once you start a `server` Cypress will automatically send requests that don't match routes the following:

Status | Body | Headers
--- | --- | ---
404 | "" | null

If you'd like to disable this behavior and enable requests which do NOT match your routes to continue to reach your server, then pass `{force404: false}`.

```js
// Test Code

cy
  .server({force404: false})
  .route(/activities/, "fixture:activities.json")
```

```js
// Application Code

$(function(){
  // sent back activities.json response fixture
  $.get("/activities")

  // normally this would be sent back 404
  // since it does not match any of your
  // cy.routes - but by turning off `force404`
  // it will not be stubbed and will hit your
  // server like normal
  $.get("/users")
})
```

***

#### Turn off all route stubbing for all routes

Typically when you turn on `cy.server` you're going to stub responses, wait on responses, and make assertions. However you can still get all the benefits of being able to **wait** and **assert** on XHR objects without stubbing or modifying the responses at all.

```js
cy
  .server({stub: false})
  .route("PUT", /todos/).as("updateTodo")
  .visit("/todos")
  .get("#todo").type("foo{enter}")
  .wait("@updateTodo")
    .its("requestBody").should("deep.eq", {todo: "foo"})
```

In this example above we still used a `cy.route` and aliased it, but by passing `{stub: false}` to the server we've preventing actually stubbing or modifying the response. Note that we still were able to `wait` for the request, and make assertions about the underlying `XHR` object.

`cy.routes` simply inherit the default options from `cy.server`, so this is the same thing as below:

```js
cy
  .server()
  .route({
    method: "PUT",
    url: /todos/,
    stub: false
  }).as("updateTodo")
  .visit("/todos")
  .get("#todo").type("foo{enter}")
  .wait("@updateTodo")
    .its("requestBody").should("deep.eq", {todo: "foo"})
```

***

#### Change the default response headers for all routes

When you stub requests, you can automatically control their response headers.

> **Note:** Cypress automatically sets `Content-Length` and `Content-Type` based on the response body you've stubbed

This is useful when you want to send back meta data in the headers, such as **pagination** or **token** information.

```js
// Test Code

cy
  .server({
    headers: {
      "x-token": "abc-123-foo-bar"
    }
  })
  .route("GET", "/users/1", {id: 1, name: "Brian"}).as("getUser")
  .visit("/users/1/profile")
  .wait("@getUser")
    .its("responseHeaders")
    .should("have.property", "x-token", "abc-123-foo-bar") // true
```

```js
// Application Code

// lets use the native XHR object
var xhr = new XMLHttpRequest

xhr.open("GET", "/users/1")

xhr.onload = function(){
  var token = this.getResponseHeader("x-token")
  console.log(token) // => abc-123-foo-bar
}

xhr.send()

```

***

#### Change the default whitelisting

***

#### Turn off the server after you've started it

You can disable all stubbing and its effects and restore to the default behavior as a test is running.

```js
cy
  .server()
  .route("POST", /users/, {}).as("createUser")

  ...

  // this now disables stubbing routes and XHR's
  // will no longer show up as (XHR Stub) in the
  // Command Log. However routing aliases can
  // continue to be used and will continue to
  // match requests, but will not affect responses
  .server({enable: false})
```

***

## Notes

#### Permanantly override default server options

Any configuration you pass to `cy.server` will only persist until the end of the test. If you find yourself passing the same configuration to each `cy.server`, then you might want to permanently change the default options for all `cy.server` instances.

<!-- explain setting defaults on Cypress.Server.defaults({}) and do this in spec_helper file -->

***

#### Server persists until the next test runs

Cypress automatically continues to persist server + routing configuration even after a test ends. This means you can continue to use your application and still benefit from stubbing or other server configuration.

However between tests, when a new test runs, the previous configuration is restored to a clean state. No configuration will leak between tests.

***

#### Outstanding requests are automatically aborted between tests

When a new test runs, any oustanding requests still in flight are automatically aborted. In fact this happens by default whether or not you've even started a `cy.server`.

***

#### Server can be started before you `cy.visit`

Oftentimes your application may make initial requests immediately when it loads (such as authenticating a user). Cypress makes it possible to actually start your server and define routes before a `cy.visit`. Upon the next visit, the server + routes will be instantly applied before your application loads.

You can [read more about XHR strategy here](xhr).

***

## Related
1. [route](route)
2. [wait](wait)
3. [get](get)
4. [as](as)
5. [request](request)
