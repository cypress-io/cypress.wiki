## Getting Started
- [System Requirements](#system-requirements)
- [Installing](#installing)
- [Adding Projects](#adding-projects)
- [Writing Tests](#writing-tests)
- [Configuration](#configuration)

## System Requirements

Cypress comes packaged as a standard desktop application. This desktop application is the equivalent replacement of `Selenium Server` and must be running for Cypress to work correctly.

> **Note:** Not to worry, you will do all your work and programming in the **browser**, not the desktop application.

The desktop application can be installed in the following operating systems:

| Operating System |
------
| Linux |
| OSX |
| [Windows *(not yet working)*](https://github.com/cypress-io/cypress/issues/74) |

There are no depedencies to install the Desktop Application, although if you want to [use Cypress from the Command Line](https://github.com/cypress-io/cypress-cli) you'll need to have `node` installed.

You can install Cypress one of two ways:
* From the command Line
* By direct download

#### From the command line

```bash
## install the Cypress CLI tool
npm install -g cypress

## install the Desktop Cypress app
cypress install
```

![cypress-install](https://cloud.githubusercontent.com/assets/1268976/9279271/5c3826ba-4284-11e5-969b-91b0c27a8dee.gif)

#### Direct Download

You can download Cypress directly [here.](http://download.cypress.io/latest)

## Add Project to Cypress

* Open the Cypress App -- just double click the app here: `/Applications/Cypress.app`.
* Authorize GitHub access to your account (**Note: this requires direct authorization from the Cypress team during Beta to allow your account email.**)
* Add your project directory into Cypress by clicking the `+` icon.
* Click on the project, and you'll see the `Server is Running` message.
* Click on `http://localhost:2020`.

![project](https://cloud.githubusercontent.com/assets/1268976/9286780/adad94b8-42c9-11e5-9a67-df7abb87fac0.gif)

After adding your project to Cypress, Cypress will generate a `cypress.json` file here:

```
your-project-directory/cypress.json
```

This file contains your unique `projectId`, and any specific Cypress configuration you add.

It is okay to commit this file to `git`.

## Writing Tests

## Configuration

Every project has a `cypress.json` file with configuration options including:

Option | Default | Notes
----- | ---- | ----
baseUrl | null | Prefixes [`cy.visit`](https://github.com/cypress-io/cypress/wiki/visit) with a base url.
commandTimeout | 4000 | Time to wait until normal commands time out
visitTimeout | 30000 | Time to wait until [`cy.visit`](https://github.com/cypress-io/cypress/wiki/visit) times out
requestTimeout | 20000 | Time to wait until [`cy.request`](https://github.com/cypress-io/cypress/wiki/request) times out
testFolder | `/tests` | Where Cypress will look for test files
fixturesFolder | `/tests/_fixtures` | Where Cypress will look for fixture files
supportFolder | `/tests/_support` | Where Cypress will auto load support files
viewportWidth | 1000 | Initial width in pixels for [`cy.viewport`](https://github.com/cypress-io/cypress/wiki/viewport)
viewportHeight | 660 | Initial hidth in pixels for  [`cy.viewport`](https://github.com/cypress-io/cypress/wiki/viewport)
port | 2020 | Port to run Cypress on
env | `{}` | [Environment Variables](https://github.com/cypress-io/cypress/wiki/environment_variables)