#### [cy.click()](#click-usage)

Clicks the current subject.

Like all child commands, `click` returns the current subject for further chaining.

##### Usage

> Click the button

```html
<button type="submit">Submit</button>
```

```js
// returns <button type="submit">Submit</button>
cy.get("button").click()
```
