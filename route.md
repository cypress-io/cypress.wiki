### route

#### [cy.route( *url*, *response* )]()

Navigates the focused window to a new URL.

By default, `cy.route()` will assume the route is of `method: "GET"` and `status: 200`. This can be overwritten by passing in a method or status to the route.

##### route Short Form (method "GET")
```js
cy.route(/users/, {items: [{id: 108, name: "John Doe"}]})
```

##### route Short Form (method "DELETE")
```js
cy.route("DELETE", /users\/\d+/, {})
```

##### route Long Form (method "GET")
```js
cy.route({
  url: /users/,
  response: {
    items: [
      {
        id: 108,
        name: "John Doe"
      }
    ]
  }
})
```

##### route Long Form (method "DELETE" / status 412)
```js
cy.route({
  method: "DELETE",
  url: /user\/\d+/,
  status: 412,
  response: {
    rolesCount: 45
  }
})
```

##### route Long Form (no response)
This will cause the request to never respond. This is great for when testing how your UI performs while waiting for a response from a route (such as loading).

```js
cy.route({
  method: "PATCH",
  url: /answers\/\d+/,
  response: {},
  respond: false
});
```

##### route Long Form (delay in response)
You can optionally pass in a delay options which will cause a delay (in ms) to the response. The example below will cause the response to be delayed by 3 secs.

```js
cy.route({
  method: "PATCH",
  url: /answers\/\d+/,
  response: {},
  delay: 3000
});
```