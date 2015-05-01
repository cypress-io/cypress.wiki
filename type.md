### [cy.type( *text* )](#usage)

Types into the element.

Issues `keydown`, `keyup`, `keypress` events for each character.

***

### Usage

> Type into the textarea.

```html
<form>
  <textarea rows="4" cols="50"></textarea>
</form>
```

```js
// issues all key-based events
// and returns <textarea> for further chaining
cy.get("textarea").type("Hello world")
```
