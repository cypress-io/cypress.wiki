By default, `cy.route()` will assume the route is of `method: "GET"` and `status: 200`. This can be overwritten by passing in a method of status argument.

#### Short Form (method "GET")
```js
cy.route(/users/, {items: [{id: 108, name: "John Doe"}]})
```

#### Short Form (method "DELETE")
```js
cy.route("DELETE", /users\/\d+/, {})
```


#### Long Form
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