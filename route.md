#### **New to Cypress?** [Read about XHR strategy first.](xhr)

***

Use `cy.route` to route responses to matching requests.

### [cy.route( *url* )](#url-usage)

Set a route matching the specific `url` which is not stubbed but can be waited on later.

***

### [cy.route( *method*, *url* )](#method-and-url-usage)

Set a route matching the specific `method` and `url` which is not stubbed but can be waited on later.

***

### [cy.route( *url*, *response* )](#url-and-response-usage)

Set a route matching the `url` stubbed with the supplied `response`.

By default this will match `GET` request methods.

***

### [cy.route( *method*, *url*, *response* )](#method-url-and-response-usage)

Set a route matching the `method` and `url` stubbed with the supplied `response`.

***

### [cy.route( *options* )](#options-usage)

Pass in an object containing the following key/values.

Option | Default | Notes
--- | --- | ---
method | GET | method to match against requests
url    | null | string or regexp url to match against request urls
response | null | response body when stubbing roues
status | 200 | response status code when stubbing routes
delay | 0 | delay for stubbed responses
headers | null | response headers for stubbed routes
onRequest | null | callback function when a request is sent
onResponse | null | callback function when a response is returned

***

## Url Usage

#### Wait on non-stubbed XHR's by url

```js
// by not passing a response to the route
// Cypress will pass this request through
// without stubbing it - but still allow
// us to wait for it later
cy
  .server()
  .route(/users/).as("getUsers")
  .visit("/users")
  .wait("@getUsers")
```

***

## Method and Url Usage

#### Wait on non-stubbed XHR's by method + url

```js
// by not passing a response to the route
// Cypress will pass this request through
// without stubbing it - but still allow
// us to wait for it later
cy
  .server()
  .route("POST", /users/).as("postUser")
  .visit("/users")
  .get("#first-name").type("Brian{enter}")
  .wait("@postUser")
```

***

## Url and Response Usage

#### Url as a string

When passing a `string` as the `url`, the XHR's URL must match exactly what you've written.

```js
cy
  .server()
  .route("/users", [{id: 1, name: "Brian"}])
```

***

#### Url as a regexp

When passing a `regexp` as the `url`, the XHR's url will be tested against this regular expression and will apply if it passes.

```js
cy
  .server()
  .route(/users\/\d+/, {id: 1, name: "Randall"})
```

```js
// Application Code

$.get("/users/1337", function(data){
  console.log(data) // => {id: 1, name: "Randall"}
})
```

***

#### Matching requests and routes

Any request that matches the `method` and `url` of a route will be responded to based on the configuration of that route.

If a request doesn't match any route [it will automatically receive a 404](#notes).

For instance given we have the following routes:

```js
cy
  .server()
  .route(/users/, [{id: 19, name: "Laura"}, {id: 20, name: "Jamie"}])
  .route("POST", /messages/, {id: 123, message: "foobarbaz!"})
  .get("form").submit()
```

```js
// Application Code

// when our form is submitted
$("form").submit(function(){
  // send an AJAX to: GET /users
  $.get("/users" )

  // send an AJAX to: POST /messages
  $.post("/messages", {some: "data"})

  // send an AJAX to: GET /updates
  $.get("/updates")
})
```

The above application code will issue **3** AJAX requests.

1. The `GET /users` will match our 1st route, it will respond with 200 and the array of users.
2. The `POST /messages` will match our 2nd route, it will respond with 200 with the message object.
3. The `GET /updates` did not match any routes, and its response automatically sent back a **404** with an empty response body.

***

## Method, Url, and Response Usage

#### Specify the method

```js
cy
  .server()

  // match all DELETE requests to "/users"
  // and respond with an empty JSON object
  .route("DELETE", "/users", {})
```

***

## Options Usage

```js
cy
  .server()
  .route({
    method: "DELETE",
    url: /user\/\d+/,
    status: 412,
    response: {
      rolesCount: 45
    },
    delay: 500,
    headers: {
      "X-Token": null
    },
    onRequest: function(xhr) {
      // do something with the
      // raw XHR object when the
      // request initially goes out
    },
    onResponse: function(xhr) {
      // do something with the
      // raw XHR object when the
      // response comes back
    }
  })
```

***

#### Setting a delay for a specific route

You can optionally pass in a delay option which will cause a delay (in ms) to the response for matched requests. The example below will cause the response to be delayed by 3 secs.

```js
cy.route({
  method: "PATCH",
  url: /answers\/\d+/,
  response: {},
  delay: 3000
})
```

***

## Notes

#### Requests which don't match a route

By default, **all** requests which do not match a route will automatically be handed back:

Status | Body | Headers
--- | --- | ---
404 | "" | null

If you'd like to disable this behavior you need to pass:

```js
cy.server({force404: false})
```

You can [read more about this here.](server#prevent-sending-404s-to-unmatched-requests)

***

#### Response Headers are automatically set

By default, Cypress will automatically set `Content-Type` and `Content-Length` based on what your `response body` looks like.

If you'd like to override this, explicitly pass in `headers` as an `object literal`.

***

## Command Log

```js
cy
  .route(/company/,    "fixture:company").as("companyGet")
  .route(/roles/,      "fixture:roles").as("rolesGet")
  .route(/users\/\d+/, "fixture:user").as("userGet")
```

The commands above will display in the command log as:

<img width="572" alt="screen shot 2015-11-29 at 1 46 13 pm" src="https://cloud.githubusercontent.com/assets/1271364/11459211/b3750226-969f-11e5-993e-4ddf2e6912cd.png">

Additionally, the defined routes will display in the Routes instrument panel:

<img width="530" alt="screen shot 2015-11-29 at 1 49 33 pm" src="https://cloud.githubusercontent.com/assets/1271364/11459236/1bbc4d76-96a0-11e5-84e8-4dd2a28a4a4b.png">

When clicking on `XHR Stub` within the command log, the console outputs the following:

<img width="707" alt="screen shot 2015-11-29 at 1 46 48 pm" src="https://cloud.githubusercontent.com/assets/1271364/11459213/b6d22d40-969f-11e5-89cc-f7dde92f99d9.png">

***
## Related
1. [server](server)
2. [wait](wait)
3. [as](as)