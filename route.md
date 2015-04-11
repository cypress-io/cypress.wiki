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