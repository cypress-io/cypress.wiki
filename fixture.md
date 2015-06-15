### [cy.fixture( *fixture* )](#single-fixture-usage)
Loads a single fixture by name.

If extension is omitted Cypress will attempt to resolve the fixture's name by order of these extensions:

* `.json`
* `.js`
* `.coffee`

***

### [cy.fixture( *array* )](#array-usage)
Loads an array of multiple fixtures by name.

***

### Single Fixture Usage

> Load the `users.json` fixture

```js
cy.fixture("users.json")
```

***

> Omit the extension

```js
cy.fixture("admin")
```

Cypress will search for files called `admin` and resolve the first one in this order:

1. `{your project root}/tests/_fixtures/admin.json`
2. `{your project root}/tests/_fixtures/admin.js`
3. `{your project root}/tests/_fixtures/admin.coffee`

***

### Array Usage

***

### Notes

> Validation

Cypress will automatically validate your fixtures. If your `.json`, `.js`, or `.coffee`  files contain syntax errors, they will automatically be sent to your client.

***

> Formatting

Cypress will additionally automatically rewrite and format your fixture files. That means you can paste in a single line of `json` for instance, and the next time Cypress serves this fixture, it will format / indent the `json` which makes it easier to read and debug.

***

### More about Fixtures
For a detailed explanation of when and why to use fixtures, [read more about fixtures here](fixtures).

