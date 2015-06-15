### Fixtures
- [What are Fixtures](#what-are-fixtures)
- [Supported Formats](#supported-formats)
- [Fixtures vs Factories](#fixtures-vs-factories)
- [Routing Responses](#routing-responses)
- [Organizing](#organizing)

Cypress has first class support for managing fixtures in your test files.

## What are Fixtures

## Supported Formats

## Fixtures vs Factories

## Routing Responses

## Organizing

Cypress will automatically scaffold out a suggested folder structure for organizing your fixtures.

By default it will create this for when you boot your project:

```javascript
// within your project's root folder
/tests/_fixtures/example.json
```

Your fixtures can be further organized within additional folders.

For instance, if you created the folder `images` and added the following images:

```
/tests/_fixtures/images/cats.png
/tests/_fixtures/images/dogs.png
/tests/_fixtures/images/birds.png
```

To access the fixtures nested within the `images` directory would simply include the directory in your `cy.fixture` command.

```javascript
cy.fixture("images/dogs.png") //returns dogs.png as Base64
```
