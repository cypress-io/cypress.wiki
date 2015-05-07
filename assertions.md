TODO:
 1. add screenshots for assertions.
 2. describe how multiple assertions are recommended now since they're obvious in the log
 3. talk about the 3rd party tools

### Assertions
- [Explicit](#explicit)
- [Implicit](#implicit)
- [Customizing](#customizing)

Assertions verify an expectation.

Cypress emphasizes assertions in the commands UI and attempts to make failed assertions easy to debug.

Under the hood Cypress has automatically bundled [Chai](tools#chai).

Chai by default has **3** interfaces: `expect`, `assert`, and `should`.

Cypress automatically makes [expect](http://chaijs.com/api/bdd/) and [assert](http://chaijs.com/api/assert/) available in your tests, however `should` is overloaded by Cypress as part of its Command API and is thus not available.

Chai's methods are extended by several 3rd party modules, which are automatically included. You can [read all about these additional tools here](tools).

## Explicit

An explicit assertion is an assertion that is written utilizing Chai's `expect` or `assert`. There is no magic to these assertions. Whatever you assert inside or outside of Cypress is identical.

***

> Chai `expect` is globally available

```js
expect(true).to.be.true // passes
```

***

> Chai `assert` is globally available too

```js
assert.isTrue(true, "true should be true") // passes

```

***

> Combining commands + assertions

In almost all JavaScript testing tools, this is the norm of what you would see.

```js
cy.get("input").then(function($input){
  expect($input).to.have.attr("name", "firstName")
})
```

In this example we have written an explicit assertion. The subject of the last command, the `<input>`, is yielded and our `expect` method operates on this DOM object.

When writing **unit tests** in Cypress, you'll mostly use this method of writing assertions.

There's nothing wrong with this example, but it's very verbose.

When writing **functional** / **integration** tests it will almost always make more sense to use [implicit](#implicit) assertions.

***

> Writing multiple assertions

One useful example of writing **explicit** assertions is when you need to assert multiple things about the same subject.

In this example, we assert 3 different things on 3 different objects, all originating from the `xhr` subject.

```js
cy
  .server()
  .route("PUT", /users/, {...}).as("putUser")
  .get("form").submit()
  .wait("@putUser").then(function(xhr){
    expect(xhr.url).to.match(/users/)
    expect(xhr.requestJSON).to.deep.eq({name: "Brian", age: 29})
    expect(xhr.getRequestHeader("X-Token")).to.eq("abc-123-456-defg")
  })
```

## Implicit

The highly preferred way of writing assertions is to implicitly chain these on top of other commands.

All implicit assertions utilize the `should` method. This method comes from Cypress, and is **not** the `chai.should` method.

Under the hood, Cypress will construct the assertion identically to the explicit variety.

***

> Implicit assertions are less verbose and more readable

```js
// have.attr comes from chai-jquery
cy.get("input").should("have.attr", "name", "firstName")
```

This is 100% identical to writing:

```js
cy.get("input").then(function($input){
  expect($input).to.have.attr("name", "firstName")
})
```

The `should` method will automatically operate on the current subject. The first argument to `should` represents the method getters you would write in chai. All other arguments are passed to the method getters.

You can [read more about should](should) in detail.

***

> Retry support via `eventually`

Cypress automatically supports retrying assertions until they pass or time out.

You can [read more about eventually](should#retry-support-with-eventually) in detail.

```js
// after we click the button assert that the button should
// eventually have the '.active' class
cy.get("a.active").should("eventually.not.have.class", "focused")
```

***

> Implicit commands without an assertion

Cypress allows you to additionally omit an assertion where commands automatically guarantee you a given state.

For instance, given a DOM element, you may want to assert that it contains specific `text` content.

You may write this:

```js
// this assertion is unncessary
cy.get("#header").should("contain", "Hello, John Doe!")
```
Once again this is the same thing as writing:

```js
// same as above, but much more verbose
cy.get("#header").then(function($header){
  expect($header).to.contain("Hello, John Doe!")
})
```

There's nothing wrong with this example. You've written an assertion and you will see this assertion printed out to the Command Log.

However, its unnecessary.

The `cy.contains` command already does this, and will **only** resolve when an element is matched with the specific text content. Additionally utilizing Cypress commands gives you the added benefit of retry capability, and highly focused and accurate error messages.

You can remove the implicit assertion and just write:

```js
// much better, no assertion
cy.get("#header").contains("Hello, John Doe!")
```

Additionally you won't see an assertion in the Command Log, which reduces noise.

```js
// this assertion is also unnecessary
cy.get("button[type=submit]").should("not.be.visible")
```

This is unnecessary as well. All DOM commands support the same [command options](commands#options).

```js
// much better, use command options
cy.get("button[type=submit]", {visible: false})
```

Using command options gives you many benefits over an implicit assertion, such as retry capabilities.

***

> Errors are more obvious

Writing implicit assertions will automatically provide you a specific error message when using an incorrect chai chainer getter method.

```js
expect({foo: "foo"}).to.deel.eq({foo: "foo"}) // undefined is not a function
```

In this example we mistyped the chainer getter method: `deel` when we meant to type `deep`. We would have to additionally debug `undefined is not a function` to figure out what went wrong.

Alternatively using an implicit assertion makes this immediately obvious.

```js
cy.get("button").should("not.have.clas", "active") // The chainer: 'clas' was not found. Building implicit assertion failed.
```

## Customizing

Cypress formats assertions to prominently indicate expected values, actual values, and messages.

It does this by bolding these values in the Command Log.

Additionally clicking any assertion will print out the raw Javascript objects or values. This allows you to inspect them in your console and / or work with them. This makes debugging complex object structures much easier.