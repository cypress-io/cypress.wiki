### [cy.wrap()](#usage)

***

### Usage

Invokes the function on the subject in wrap and returns that new value.

```js
var fn = function(){
  return "bar"
}

cy.wrap({foo: fn}).invoke("foo").should("eq", "bar") // true
```

***

### Related
1. [invoke](invoke)
2. [then](then)