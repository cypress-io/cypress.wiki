Use `cy.server` to control AJAX requests and automate their responses.

Make sure to [read all about server strategy](xhr) first.

To control responses [be sure to add routes](route).

### [cy.server()](#default-usage)

Start a server which automatically prevents AJAX requests from leaving the browser.

***

### [cy.server( *options* )](#options-usage)

Pass options to the server that affect the `delay`, `automatic responses`, and `filter` criteria for responses.

- `delay`   **Default** 10
- `respond` **Default** true
- `filter`  **Default** true

***

### Default Usage

> Start a server

```js
cy.server()
```

By default a server will automatically respond after `10ms` to any request. Additionally it will automatically ignore (and allow these requests to go out) any `GET` request that has a `url` which ends in `js`, `html`, `css`.

***

### Options Usage

> Change the default delay

```js
// delay each response 1500ms
cy.server({delay: 1500})
```

This is especially useful to simulate real network conditions, or potentially long network connections. This value is often times changed while you're developing and testing at the same time. Just make sure to remove an artificial delay when you're done development, so your tests stay snappy.

If you want to test something about the DOM while your requests are in flight (such as a loading indicator / spinner) its better to use the `{respond: false}` option. Using delays can introduce random failures since Cypress executes everything asynchronously. In other words your tests run in a non-deterministic fashion. Using delays introduces flakiness.

***

> Change the default auto-respond

***

> Turn off default filtering

***

> Change the default filtering

***

### Notes

> Server persists until the test ends

Once you start a server it will be enabled until the end of the test. It will automatically turn off once the test ends, and therefore is a great candidate for a `beforeEach` if you'd like it enabled for a group of tests.

***

> Server can be started before you `cy.visit`

Oftentimes your application may make initial requests immediately when it loads (such as authenticating a user). Cypress makes it possible to actually start your server and define routes before a `cy.visit`. Upon the next visit, the server + routes will be instantly applied before your application loads.

You can [read more about server strategy here](xhr).

### Related
1. [respond](respond)
2. [route](route)
