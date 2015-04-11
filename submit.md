### submit

#### [cy.submit()](#submit-usage)

Submits the element, if it is a form.

##### submit Usage

> Submit a form

```html
<form id="contact">
  <input type="text" name="message">
  <button type="submit">Send</button>
</form>
```

```js
// returns <form id="contact"></form>
cy].get("#contact").submit()
```
