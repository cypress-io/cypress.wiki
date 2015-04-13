- [Async](#async)
- [Subjects](#subjects)
- [Options](#options)
- [Events](#events)
- [Customizing](#customizing)

### Async

When writing functional (integration) tests, you will inevitably traverse the DOM, and apply user actions to it. In traditional server-side rendered views, it's unlikely you'll be dealing with much dynamic application state. However, if you're writing an application using a modern Javascript framework, you'll likely need to navigate through highly complex, dynamic situations.

Luckily, Cypress is designed to handle both of these situations perfectly well.

The architecture of Cypress focuses around asynchronousity. The DOM is a highly complex, mutable object, and to handle the indeterminate state of the DOM, we've designed our commands to be async.

Because all commands are async, this gives us many advantages. All commands can retry until a certain condition you've specified is met. Commands can be replayed, inserted between others, or even conditionally run. Cypress has designed around async disadvantages such as introducing a concept known as [aliasing](aliasing). This works around the need to assign values to variables.

The Command API perfectly balances readability, terseness, flexibility, and capability all while being designed similar to API's you're already familiar with.

You'll quickly notice that the Command API is fluent - that is, you chain all commands together - similar to how jQuery's API is designed.

### Subjects

Commands work just like Javascript `Promises`. That is, the resolved value of one command becomes the `subject` of the next command - just like a waterfall.

```js
cy
  // when 'get' resolves the subject
  // becomes the DOM element <div#main>
  .get("#main")

  // once 'get' resolves, the find command
  // runs, and is passed <div#main> as its subject.
  // this becomes the subject that we 'find' into.
  .find("button")

  // once 'find' resolves the <button>
  // becomes the new subject which is
  // what the click operates on.
  // this is functionally equivalent to
  // writing $("#main").find("button").click() in jQuery.
  .click()
```

The difference between this API and jQuery's, is that all commands are async. No command returns an actual assignable value. That is because every command is queued, ran, and retried until it resolves. Some commands may not resolve until several seconds after they run. You can't assign AJAX requests to variables for the same reasons.

For instance you **cannot** do this:

```js
// THIS WILL NOT WORK!
button = cy.get("#main").find("button")
```

Just like `Promises`, the value which async commands return can only be yielded in a callback function.

If you want to retrieve the resolved value (the subject) of each command, simply use a `then` command, the same way you would with `Promises`.

```js
cy.get("#main").find("button").then(function($button){
  // when the 'find' command resolves, we can yield its
  // resolved value (the new subject) in a callback function.
  // now we can work with this value directly.
})
```

When chaining together multiple commands you rarely have to yield it via a `then`. Cypress favors readability and terseness, and even [assertions](assertions) can be implicitly run without having to use a `then` command.

### Options

### Events

### Customizing