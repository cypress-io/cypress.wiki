### type

#### [cy.type( *text* )](#type-text-usage)

Types into the element.

##### type Text Usage

> Type into the textarea.

```html
<form>
  <textarea rows="4" cols="50"></textarea>
</form>
```

```js
// returns <textarea rows="4" cols="50"></textarea>
cy.get("textarea").type("Hello world")
```
