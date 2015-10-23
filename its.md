> **note:** *`cy.its()` is an synonym of [`cy.invoke()`](invoke).  They're 100% identical.  `cy.its()` grammatically works better when used in an implicit assertion.*

`cy.its` calls properties on the current subject.

`cy.its` is identical to [`cy.invoke`](invoke), which reads better when invoking function properties.

### [cy.its( *propertyName* )](#property-name-usage)

`cy.its("length")` is a convenience method for returning a property's value from the current subject.  The return value will then become the next subject.

***

### [cy.its( *functionName* )](#function-usage)

`cy.its("val")` can also be used to invoke functions on the subject.  The return value from this function will then become the next subject.

***

### [cy.its( *functionName*, \**arguments* )](#function-with-arguments-usage)

`cy.its("attr", "class")` will forward any additional arguments to the function call.  There are no limits to the number of arguments.

***

### Property Name Usage

> The current subject's `length` property becomes the new subject

```js
cy.get("ul li").its("length").then(function(length){
  // the Number length is the current subject now
})
```

***

> Easy implicit subject assertions

```js
cy.get("ul li").its("length").should("eq", 3)
```

***

### Function Usage

> Functions are automatically invoked

```js
// force a hidden div to be 'display: block'
// so we can interact with its children elements
cy
  .get("div.container").should("be.hidden") // true
  .invoke("show") // call the jquery method 'show' on the 'div.container'
    .should("be.visible") // true
    .find("input").type("cypress is great") 
```

***

> Useful for 3rd party plugins

```js
// as a slightly verbose approach
cy.get("input").its("getKendoDropDownList").then(function(dropDownList){
  // the return of $input.getKendoDropDownList() has now become the new subject

  // whatever the select method returns becomes the next subject after this
  return dropDownList.select("apples")
})
```

`cy.its()` compliments `cy.invoke()` and should be used interchangeably.  We can rewrite the previous example in a more terse way and add an assertion.

```js
cy
  .get("input")
    .invoke("getKendoDropDownList")
    .invoke("select", "apples")
  .its("val").should("eq", "apples")
```

***

### Function with Arguments Usage

> Arguments are automatically forwarded to the function

```js
cy.get("button").click().its("attr", "class").should("not.eq", "enabled")
```

This is the same as the following explicit assertion:

```js
cy.get("button").click().then(function($button){
  expect($button.attr("class")).not.to.eq("enabled")
})
```

Additionally the same as jQuery-chai assertions:

```js
cy.get("button").click().then(function($button){
  expect($button).not.to.have.class("enabled")
})
```

***

> Don't use `cy.its()` unless necessary <br>
> This is the most terse way of writing the previous examples

```js
cy.get("button").click().should("not.have.class", "enabled")
```

***

### Errors
* can not start a sequence of commands
* may only be called on existing subject
* undefined properties or functions will throw

***

### Related
1. [invoke](invoke)
