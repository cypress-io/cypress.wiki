## Getting Started
- [Who is Cypress For?](#who-is-cypress-for)
- [Installing Cypress](#installing-cypress)
- [System Requirements](#system-requirements)

## Who is Cypress For?

## Installing Cypress Desktop Application

The steps below will take you all the way through installing Cypress.

It is assumed you have nothing installed except for `node` + `git`.

If you get stuck, here is more help:

* [Gitter Channel](https://gitter.im/cypress-io/cypress)

### 1. Install Cypress

#### From the command line

```bash
## install the Cypress CLI tool
npm install -g cypress

## install the Desktop Cypress app
cypress install
```

![cypress-install](https://cloud.githubusercontent.com/assets/1268976/9279271/5c3826ba-4284-11e5-969b-91b0c27a8dee.gif)

#### Alternative direct download

You can download Cypress directly [here.](http://download.cypress.io/latest)

### 2. Add the project to Cypress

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

## System Requirements

Cypress' desktop application can be installed in the following operating systems:

| Operating System |
------
| Linux |
| OSX |