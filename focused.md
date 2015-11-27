### [cy.focused()](#basic-usage)
Returns the current element that is focused.

If Cypress does not find any element with focus, it will return `null`.

***

### Basic Usage

> Find the element that is focused.

```js
cy.focused()
```


> Find the element that is focused and make an assertion on element.

```js
cy.focused().should("have.attr", "name", "email")
```

***

### Command Log

When clicking on the `focused` command within the command log, the following attributes will be printed to the console:

| Attr | Description |
| ---- | ----------- |
| Command | The command issued (focused) |
| Returned | The DOM element returned |
| Elements | Number of elements returned |
