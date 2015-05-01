### [cy.focus()](#usage)

Force the focus event to trigger on the current subject.

Returns the existing subject.

If there is currently an `activeElement` (a difference element currently with focus), Cypress will automatically issue a `blur` event to that element first, as per the w3c spec.

***

### Usage

```html
<textarea name="comment"></textarea>
```

```js
// causes focus event on the <textarea>
// and returns the <textarea> for further chaining
cy.get("[name='comment']").focus()
```