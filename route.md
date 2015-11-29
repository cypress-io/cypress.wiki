#### **New to Cypress?** [Read about XHR strategy first.](xhr)

***

Use `cy.route` to route responses to matching requests.

### [cy.route( *url*, *response* )](#url-and-response-usage)

Set a route matching the `url` with the supplied `response`.

By default this will match `GET` request methods.

***

### [cy.route( *method*, *url*, *response* )](#method-url-and-response-usage)

Set a route matching the `method` and `url` with the supplied `response`.

***

### [cy.route( *options* )](#options-usage)

Pass in an object containing the following key/values.

| Option | Default |
| ------ | ------- |
|`method`|      "GET"|
|`url`|         null|
|`response`|    null|
|`status`|      200|
|`headers`|     {}|
|`contentType`| "application/json"|
|`delay`|       (inherited from `cy.server` **delay** option)|
|`onRequest`|   function(){}|
|`onResponse`|   function(){}|

***

### Url and Response Usage

#### Url as a string

```js
cy
  .server()
  .route("/users", {id: 1, name: "Brian"})
```

***

#### Url as a regex

```js
cy
  .server()
  .route(/users\/\d+/, {errors: ["name can't be blank"]})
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

All of these responses were **automatically** responded to after `10ms` which is the default delay.

***

### Method, Url, and Response Usage

#### Specify the method

```js
cy
  .server()

  // match all DELETE requests to "/users"
  // and respond with an empty JSON object
  .route("DELETE", "/users", {})
```

***

### Options Usage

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

#### Setting a delay for one specific route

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

### Notes

#### Requests which don't match a route

By default, **all** requests which do not match a route will automatically be handed back:

- Status: `404`
- Response: `""`
- Headers: `{}`

***

#### Responses are automatically JSON.stringify()

By default, passing an `object literal` as the `response` will go through `JSON.stringify()` before being handed off as the actual response.

In other words, you don't have to worry about converting between JSON and basic object literals. Just set your response and Cypress will figure out the conversion.

If you pass a string instead of an object, it is passed on as is without being transformed.

***

### Command Log

```js
cy
  .route(/^\/company/, "fixture:company").as("companyGet")
  .route(/^\/roles/, "fixture:roles").as("rolesGet")
  .route(/^\/users\/\d+$/, "fixture:user").as("userGet")
```

The commands above will display in the command log as:

<img width="572" alt="screen shot 2015-11-29 at 1 46 13 pm" src="https://cloud.githubusercontent.com/assets/1271364/11459211/b3750226-969f-11e5-993e-4ddf2e6912cd.png">

Additionally, the defined routes will display in the Routes instrument panel:

<img width="530" alt="screen shot 2015-11-29 at 1 49 33 pm" src="https://cloud.githubusercontent.com/assets/1271364/11459236/1bbc4d76-96a0-11e5-84e8-4dd2a28a4a4b.png">

When clicking on `XHR Stub` within the command log, the console outputs the following:

<img width="707" alt="screen shot 2015-11-29 at 1 46 48 pm" src="https://cloud.githubusercontent.com/assets/1271364/11459213/b6d22d40-969f-11e5-89cc-f7dde92f99d9.png">

***
### Related
1. [server](server)