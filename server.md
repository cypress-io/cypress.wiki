### server

#### [cy.server( *options* )](#server-usage)

If you want the server to not respond to any requests within your test, simply past `respond: false` to the options object within `cy.server()`. This is useful when writing unit tests where you do not need requests / responses to go out.

```
cy.server({
  respond: false
});
```


