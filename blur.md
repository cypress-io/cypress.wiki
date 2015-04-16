### blur

#### [*selector*.blur()](#blur-usage)

Have a parent element lose focus. `.blur()` is a child command and should be applied to an existing Cypress scope.

```html
<textarea name="comment"></textarea>
```

```js
// returns <textarea name="comment"></textarea>
cy.get("[name='comment']").type("foo").blur()
```