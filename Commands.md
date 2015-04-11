## Commands

The Commands API is chainable and is used to execute commands. In order to use the Commands API, you need to begin with a parent command. Once you have created a parent command you can then start chaining methods and they will execute in order one after another.

Because these operations are asynchronous, you need to use a [.then()](https://github.com/cypress-io/cypress/wiki#then) command in order to retrieve the value from the last command.
