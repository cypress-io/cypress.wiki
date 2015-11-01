#### **New to Cypress?** [Read about environment variables first.](environment_variables)

***

`Cypress.env` allows you to `get` and `set` your environment variables.

This document covers the API for consuming your environment variables. The [Environment Variable Guide](environment_variables) explains the 4 ways you can set them outside of your tests.

### [Cypress.env()](#no-arguments-usage)

Returns all of your environment variables as an object literal.

***

### [Cypress.env( *key* )](#key-usage)

Returns the value of a single environment variable by its key.

***

### [Cypress.env( *key*, *value*)](#key-value-usage)

Sets an environment variable for a specific key.

***

### [Cypress.env( *object* )](#object-usage)

Sets multiple environment variables.

***

## Notes

#### Why did you use `Cypress.env` instead of `cy.env`?

As a rule of thumb anything you call from `Cypress` affects global state. Anything you call from `cy` affects local state.

Methods on `cy` are local and specific to a single test. Side effects from `cy` methods are restored between each test. We chose to use `Cypress` because changes to your environment variables take effect for the remainder of **ALL** tests.