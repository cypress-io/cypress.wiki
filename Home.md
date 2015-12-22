## Why Cypress?
- [Overview](why#overview)
- [Goals](why#goals-of-cypress)
- [FAQ](why#frequently-asked-questions)
- [Screenshots](why#screenshots)

## Getting Started
- [System Requirements](getting-started#system-requirements)
- [Installing](getting-started#installing)
- [Adding Projects](getting-started#adding-projects)
- [Writing Tests](getting-started#writing-tests)
- [Command Line Tools](getting-started#command-line-tools)
- [Configuration](getting-started#configuration)

## Guides

##### [Commands](commands)
- [Async](commands#async)
- [Subjects](commands#subjects)
- [Chaining](commands#chaining)
- [Options](commands#options)
- [DOM Events](commands#dom-events)
- [Page Events](commands#page-events)
- [Customizing](commands#customizing)

##### [Assertions](assertions)
- [Writing an Assertion](assertions#writing-an-assertion)
- [Available Assertions](assertions#available-assertions)
- [Resolving Assertions](assertions#resolving-assertions)
- [Debugging Assertions](assertions#debugging-assertions)
- [Common Assertions](assertions#common-assertions)

##### [AJAX / XHR](xhr)
- [Strategy](xhr#strategy)
- [Requests](xhr#requests)
- [Responses](xhr#responses)
- [Fixtures](xhr#fixtures)
- [Waiting](xhr#waiting)
- [Assertions](xhr#assertions)

##### [Aliasing](aliasing)
- [DOM Elements](aliasing#elements)
- [Routes](aliasing#routes)
- [Objects](aliasing#objects)
- [Hooks](aliasing#hooks)
- [Properties](aliasing#properties)

##### [Environment Variables](environment-variables)
- [Use Case](environment-variables#use-case)
- [Setting Env Vars](environment-variables#setting-env-vars)

##### [Tools](tools)
- [Mocha](tools#mocha)
- [Chai](tools#chai)
- [Chai-jQuery](tools#chai-jquery)
- [Sinon](tools#sinon)
- [Sinon-Chai](tools#sinon-chai)
- [Sinon-As-Promised](tools#sinon-as-promised)
- [Utilities](tools#utilities)

##### [Fixtures](fixtures)
- [What are Fixtures](fixtures#what-are-fixtures)
- [Supported Formats](fixtures#supported-formats)
- [Fixtures vs Factories](fixtures#fixtures-vs-factories)
- [Routing Responses](fixtures#routing-responses)
- [Organizing](fixtures#organizing)

##### [Continuous Integration](continuous-integration)
- [Requirements](continuous-integration#requirements)
- [Supported Services](continuous-integration#supported-services)
- [Examples](continuous-integration#examples)

##### [Troubleshooting](troubleshooting)
- [Installation](troubleshooting#installation)

##### [Debugging](debugging)

## Examples
- [React TodoMVC](https://github.com/cypress-io/examples-react-travis-ci)

## Errors
- [Sorry, there's something wrong with this file](errors#sorry-theres-something-wrong-with-this-file)
- [Cypress cannot execute commands outside a running test](errors#cypress-cannot-execute-commands-outside-a-running-test)
- [cy.method() failed because the element you are chaining off of has become detached or removed from the dom](errors#cymethod-failed-because-the-element-you-are-chaining-off-of-has-become-detached-or-removed-from-the-dom)
- [cy.method() failed because the element cannot be interacted with](#cymethod-failed-because-the-element-cannot-be-interacted-with)

## Commands
##### Querying
* [get](get)
* [contains](contains)
* [within](within)
* [root](root)

#### Navigation
* [visit](visit)
* [navigate](navigate)

##### Assertions
* [and](and)
* [should](should)

##### Connectors
* [then](then)
* [its](its)
* [invoke](invoke)
* [spread](spread)

##### DOM Traversal
* [children](children)
* [closest](closest)
* [eq](eq)
* [filter](filter)
* [find](find)
* [first](first)
* [last](last)
* [not](not)
* [next](next)
* [parent](parent)
* [parents](parents)
* [prev](prev)
* [siblings](siblings)

##### Actions
* [type](type)
* [click](click)
* [dblclick](dblclick)
* [submit](submit)
* [hover](hover)
* [drag](drag)
* [check](check)
* [uncheck](uncheck)
* [fill](fill)
* [clear](clear)
* [focus](focus)
* [blur](blur)

##### Location (URL)
* [hash](hash)
* [location](location)
* [url](url)

##### XHR / AJAX
* [route](route)
* [request](request)
* [respond](respond)
* [server](server)

##### Spies / Stubs / Mocks
* [spy](spy)
* [stub](stub)

##### Window
* [window](window)
* [title](title)
* [document](document)

##### Waiting
* [wait](wait)

##### Aliasing
* [as](as)

##### Angular
* [ng (model)](ng_model)
* [ng (repeater)](ng_repeater)
* [ng (binding)](ng_binding)

##### Fixtures
* [fixture](fixture)

##### Viewport
* [viewport](viewport)

##### Local Storage
* [clearLocalStorage](clearLocalStorage)

##### Cookies
* [clearCookies](clearCookies)

##### Debugging
* [debug](debug)
* [pause](pause)

##### Misc
* [focused](focused)
* [end](end)
* [wrap](wrap)

##### Utilities
* [cy._](underscore)
* [cy.$](jquery)
* [cy.Promise](promise)
* [cy.moment](moment)
* [cy.Blob](blob)

##### Environment Variables
* [Cypress.env](env)

##### Configuration Options
* [Cypress.config](config)

##### Custom Commands
* [Cypress.addParentCommand](custom_commands#add-parent-command)
* [Cypress.addChildCommand](custom_commands#add-child-command)
* [Cypress.addDualCommand](custom_commands#add-dual-command)

##### Cookie Management
* [Cypress.Cookies.get](cookies#get-usage)
* [Cypress.Cookies.set](cookies#set-usage)
* [Cypress.Cookies.remove](cookies#remove-usage)
* [Cypress.Cookies.debug](cookies#debug-usage)
* [Cypress.Cookies.preserveOnce](cookies#preserve-usage)
* [Cypress.Cookies.defaults](cookies#defaults-usage)
