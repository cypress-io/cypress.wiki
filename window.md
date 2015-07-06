### [cy.window()](#usage)

Returns the global window object of the remote application you've visited.

### Usage

> Returns the remote window object

```js
cy
  .visit("http://localhost:8080/app")
  .window().then(function(win){
    // win is the remote window
    // of the page at: http://localhost:8080/app
  }) 
```