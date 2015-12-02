## Errors

Errors which require additional explanation are listed here.

- [Sorry, there's something wrong with this file](#sorry-theres-something-wrong-with-this-file)
- [Cypress cannot execute commands outside a running test](#cypress-cannot-execute-commands-outside-a-running-test)
- [cy.method() failed because the element you are chaining off of has become detached or removed from the dom](#cymethod-failed-because-the-element-you-are-chaining-off-of-has-become-detached-or-removed-from-the-dom)

## Sorry, there's something wrong with this file

![screen shot 2015-12-01 at 12 29 06 pm](https://cloud.githubusercontent.com/assets/1268976/11508539/553573ba-9827-11e5-956b-e849b95e806c.png)

This message means that Cypress was unable to read or find any tests in the specified file.

You'll typically receive this message due to:

- JavasScript syntax errors which prevent Cypress from reading your tests
- Compilation errors from typos in `.coffee` files

Check your Dev Tools Console for JavaScript errors or warnings. If Cypress failed to compile a `.coffee` file, you will see the network request have a `500` status code in the Network tab.

You'll also get this message if you've just created an empty file, and have not yet written any tests.

*TODO: we should not display this message if the file is empty, and instead provide a more accurate error message*

## Cypress cannot execute commands outside a running test

![screen shot 2015-12-01 at 12 45 55 pm](https://cloud.githubusercontent.com/assets/1268976/11508983/8563b478-9829-11e5-85ef-3a7c73b8857d.png)

This message means you tried to execute one or more Cypress commands outside of a currently running test. Cypress has to be able to associate commands to a specific test, which is why this is an error.

Typically this happens accidentally, such as the following situation.

```js
describe("Some Tests", function(){
  it("is true", function(){
    expect(true).to.be.true // yup, fine
  })

  it("is false", function(){
    expect(false).to.be.false // yup, also fine
  })
  
  context("some nested tests", function(){
    // oops you forgot to write an it(...) here
    // and therefore these cypress commands below
    // are run outside of a test and cypress
    // throws an error
    cy
      .visit("http://localhost:8080")
      .get("h1").should("contain", "todos")
  })
})
```

Simply move those Cypress commands into an `it(...)` and everything will be ok. 

If you are purposefully writing commands outside of a test then you are doing something really weird and its almost certainly wrong. There is a better way to accomplish whatever you're trying to do. Read through the [Example Repos](examples), open an issue if you have a question, or [come talk to someone in Gitter](https://gitter.im/cypress-io/cypress).

## cy.method() failed because the element you are chaining off of has become detached or removed from the dom

WIP