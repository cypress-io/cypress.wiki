#### [cy.within( *function* )](#within-usage)

***

### Within Usage


```html
<form id="login">
  <input name="email" type="email" />
  <input name="password type="password" />
  <button type="submit">Login</button>
</form>
```

```js
cy.get("#login").within(function() {
  cy
    .get("input[name='email']").type("john.doe@email.com")
    .get("input[name='password']").type("password")
    .get("form").submit()
})
```
***

### Errors

***