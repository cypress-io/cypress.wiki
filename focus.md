### focus

#### [*selector*.focus()](#focus-usage)

Have a parent element gain focus. `.focus()` is a child command and should be applied to an existing Cypress scope.

```html
<textarea name="comment"></textarea>
```

```js
// returns <textarea name="comment"></textarea>
cy.get("[name='comment']").focus()
```