### and

> **note:** *`cy.and()` is an alias of [`cy.then()`](https://github.com/cypress-io/cypress/wiki#then).  They're 100% identical.*

#### [cy.and( *function* )](#and-usage)

`cy.and()` exists for vocal fluency and personal preference.  Cypress encourages english based sentences that most clearly convey your tests' intent.

##### and Usage

> The subject `li's` is yielded identically to `cy.then()`

```js
cy.get("#todos li").and(function($lis){
  expect($lis).to.have.length(3)
  expect($lis.eq(0)).to.contain("walk the dog")
  expect($lis.eq(1)).to.contain("feed the cat")
  expect($lis.eq(2)).to.contain("write javascript")
})
```
Normally you'd use implicit subject assertions via [should](should) or [to](to), but it's sometimes convenient to write explicit assertions about a given subject.

***

> Sometimes `cy.and()` connects better verbally

```js
cy.get("button").as("primaryBtn").and(function($button){
  $button.toggle()
})
```

##### Related
1. [then](https://github.com/cypress-io/cypress/wiki#then)
2. [wait](https://github.com/cypress-io/cypress/wiki#wait)
