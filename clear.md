### [cy.clear()](#usage)

Clears an value of an `<input />` or `<textarea>`.

Under the hood this is actually a shortcut for writing `cy.type("{selectall}{backspace}").

### Usage

```html
<input type="text" name="firstName" value="John Doe" />
```

```js
// clears the existing value first before typing
cy.get("input[name=firstName]").clear().type("Brian")
```