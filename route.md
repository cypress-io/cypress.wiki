#### Short Form
```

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