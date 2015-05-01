### [cy.submit()](#usage)

Submits the current subject, if it is a form.

Follows all of the rules of form submission per the w3c spec.

***

### Usage

> Submit a form

```html
<form id="contact">
  <input type="text" name="message">
  <button type="submit">Send</button>
</form>
```

```js
// submits the form and performs all default actions
// and returns <form> for further chaining
cy.get("#contact").submit()
```
