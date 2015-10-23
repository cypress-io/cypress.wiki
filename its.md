`cy.its` calls properties on the current subject.

`cy.its` is identical to [`cy.invoke`](invoke), which reads better when invoking function properties.

### [cy.its( *propertyName* )](#property-name-usage)

Calls a property on the current subject and returns that new value.

```js
cy.wrap({foo: "bar"}).its("foo").should("eq", "bar") // true
```

***

### Property Name Usage

> Call the `length` property on the current subject

```js
cy
  .get("ul li") // this returns us the jquery object
  .its("length") // calls the 'length' property returning that value
  .should("be.gt", 2) // ensure this length is greater than 2
})
```

***

### Errors
* can not start a sequence of commands
* may only be called on existing subject
* undefined properties or functions will throw

***

### Related
1. [invoke](invoke)
