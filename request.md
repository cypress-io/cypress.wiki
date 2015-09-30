Use `cy.request` to make XHR requests. Great for talking to an external endpoint before, during, or after your tests.

`cy.request` always returns the `response` as an object literal.

### [cy.request( *url* )](#url-usage)

Makes a `GET` request to the url.

***

### [cy.request( *method*, *url* )](#method-and-url-usage)

Makes a request using the provided method to the url.

***

### [cy.request( *method*, *url*, *body* )](#method-and-url-and-body-usage)

Additionally pass in the request `body` as a `String` or `Object Literal`. Cypress will automatically set the `Content-Type` based on the body.

***

### [cy.request( *url*, *body* )](#url-and-body-usage)

Cypress will make a `GET` request to the provided url with the provided body.

***

### [cy.request( *options* )](#options-usage)

You can additionally specify the following options:

Option | Default | Notes
--- | --- | --- 
timeout | 20000 | Total time to wait for a response
log | true | Whether to log the request in the Command Log
url | null | The URL to make the request
method | `GET` | The HTTP method to use when making the request
body | null | The Request Body to send along with the request
headers | null | Any additional headers to send. Accepts an object literal.
cookies | false | Whether to send the current browser cookies. Can also accept an object literal.
gzip | true | Whether to accept the `gzip` encoding. 
failOnStatus | true | By default Cypress will fail on any response code other than `2xx`.

***

### URL Usage

> Make a GET request

```js
// make a request to seed the database prior to running each test
beforeEach(function(){
  cy.request("http://localhost:8080/db/seed")
})
```

***

> Sets the subject to the XHR's response

```js
// the response object is an object literal
// containing status, body, headers, and duration
cy.request("http://dev.local/users").then(function(response){
  // subject is now this response object
  // { 
  //   status: 200, 
  //   headers: {...}, 
  //   body: [{id: 1, name: "Brian"}, {id: 2, name: "Jennifer"}],
  //   duration: 28 
  // {
})
```

***

