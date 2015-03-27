#### Description
Clears an input field of it's text. It's implementation actually does `{select all}{backspace}` in [jQuery Simulate Ext](https://github.com/j-ulrich/jquery-simulate-ext)

#### Use
```
cy.get("input[name=firstName].type('Joseph').clear()
```