### clear

#### [cy.clear()](#clear-usage)

Clears an input field of it's text. It's implementation actually does `{select all}{backspace}` in [jQuery Simulate Ext](https://github.com/j-ulrich/jquery-simulate-ext)

##### clear Usage

```html
<input type="text" name="firstName" />
```

```js
cy.get("input[name=firstName]").type('Joseph').clear()
```