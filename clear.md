### [cy.clear()](#usage)

Clears an value of an `<input />` or `<textarea>`.

Under the hood this is actually a shortcut for writing:

```js
.type("{selectall}{backspace}")
```

***

### Usage

#### Clear the input and type a new value.

```html
<input name="firstName" value="John Doe" />
```

```js
// clears the existing value first before typing
cy.get("input[name=firstName]").clear().type("Jane Lane")
```