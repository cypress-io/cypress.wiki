### blur

#### [cy.blur()](#blur-usage)

Force the blur event to trigger on the current subject.

Returns the existing subject.

```html
<textarea name="comment"></textarea>
```

```js
// causes the blur event to fire on the <textarea>
// and returns the same <textarea> for further chaining
cy.get("[name='comment']").type("foo").blur()
```