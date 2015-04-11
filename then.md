### then

> **note:** *`cy.then()` is an alias of [`cy.and()`](https://github.com/cypress-io/cypress/wiki#and).  They're 100% identical.*

#### [cy.then( *function* )](#then-usage)

`cy.then()` will yield you the current subject as the first argument.  Be sure to read about [commands](commands) in detail if this sounds unfamiliar.

`cy.then()` is modeled identically to the way `Promises` work in Javascript.  Whatever is returned from the callback function becomes the new subject, and will flow into the next commands, with the exception of `null` and `undefined`.

When `null` or `undefined` is returned by the callback function, the subject will not be modified and will instead carry over to next command.

Just like `Promises`, you can return any compatible `thenable` (anything that has a `.then()` interface) and Cypress will wait for that to resolve before continuing forward through the chain of commands.

***

##### then Usage

> The element `input` is yielded

```js
cy.get("form").find("input").then(function($input){
  // work with $input subject here
  // we can potentially use it within an assertion
  // or just call some methods on it and return a new subject
})
```

***

> Asserting explicitly about the subject `li's`

```js
cy.get("#todos li").then(function($lis){
  expect($lis).to.have.length(3)
  expect($lis.eq(0)).to.contain("walk the dog")
  expect($lis.eq(1)).to.contain("feed the cat")
  expect($lis.eq(2)).to.contain("write javascript")
})
```

Normally you'd use implicit subject assertions via [should](https://github.com/cypress-io/cypress/wiki#should) or [to](https://github.com/cypress-io/cypress/wiki#to), but it's sometimes convenient to write explicit assertions about a given subject.

**Note:** *any errors raised by failed assertions will immediately bubble up and cause the test to fail.  This is opposite of [`wait`](https://github.com/cypress-io/cypress/wiki#wait).*

***

> The subject is changed by returning `{foo: 'bar'}`

```js
cy.then(function(){
  return {foo: "bar"}
}).then(function(obj){
  // subject is now the obj {foo: "bar"}
})
```

***

> Cypress waits for the Promise to resolve before continuing

```js
// if using Q
cy.get("button").click().then(function($button){
  var p = Q.defer()

  setTimeout(function(){
    p.resolve()
  }, 5000)

  return p.promise
})


// or bluebird
cy.get("button").click().then(function($button){
  return Promise.delay(5000)
})


// or jquery deferred's
cy.get("button").click().then(function($button){
  var df = $.Deferred()

  setTimeout(function(){
    df.resolve()
  }, 5000)

  return df
})
```

***

> returning `null` or `undefined` will not modify the subject

```js
cy.get("form").then(function($form){
  console.log("form is:", $form)
  // undefined is returned here, therefore
  // the $form subject will automatically
  // carry over and allow for continued chaining
}).find("input").then(function($input){
  // we have our real $input element here since
  // our form element carried over and we called
  // .find("input") on it
})
```

##### Related
1. [and](https://github.com/cypress-io/cypress/wiki#and)
2. [wait](https://github.com/cypress-io/cypress/wiki#wait)
