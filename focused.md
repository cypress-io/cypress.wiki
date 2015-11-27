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

When clicking on the `focused` command within the command log, the console outputs the following:

<img width="407" alt="screen shot 2015-11-27 at 1 02 02 pm" src="https://cloud.githubusercontent.com/assets/1271364/11446771/d104a6d0-9509-11e5-9464-2e397cb1eb24.png">

| Attr | Description |
| ---- | ----------- |
| Command | The command issued (focused) |
| Returned | The DOM element returned |
| Elements | Number of elements returned |
