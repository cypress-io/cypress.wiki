> **note:** [`cy.should`](should) is a synonym of [`cy.and`](and)

Use `cy.should` to construct implicit assertions based on the current subject.

Make sure to [read all about assertions](assertions) first if this is unfamiliar.

Also be sure to [read about 3rd party tools](tools) Cypress bundles in.

### [cy.should( *chainers* )](#chainers-usage)

Implicitly assert about the current subject.

Returns the existing current subject.

```js
cy.get("button[type=submit]").should("not.be.disabled")
```
***

### [cy.should( *chainers*, *value* )](#chainers-with-value-usage)

Implicitly assert a value about the current subject.

Returns the existing current subject (usually).

Some chai methods and chai-jQuery methods return a new (different) subject for chain-ability.

```js
cy.get("li").should("have.class", "active")
```
***

### [cy.should( *chainers*, *method*, *value* )](#chainers-with-method-and-value-usage)

Implicitly assert about the subject by calling a method and providing a value to that method.

Returns the new assertion subject for further assertion chain-ability.

```js
// have.attr comes from chai-jquery
cy.get("input").should("have.attr", "name", "firstName")
```

***

### Chainers Usage

> Assert the checkbox is disabled

```js
cy.get(":checkbox").should("be.disabled")
```

***

> The current subject is returned

```js
cy.get("option:first").should("be.selected").then(function($option)){
  // $option is still the current subject
})
```

***

### Chainers with Value Usage

> Assert the class is 'form-horizontal'

```js
cy.get("form").should("have.class", "form-horizontal")
```

***

> Assert the value is not 'foo'

```js
cy.get("input").should("not.have.value", "foo")
```

***

> The current subject is returned

```js
cy.get("button").should("have.id", "new-user").then(function($button){
  // $button is still the current subject
})
```

***

### Chainers with Method and Value Usage

> Assert the href is equal to '/users'

```js
cy.get("#header a").should("have.attr", "href", "/users")
```

Internally Cypress constructed the following explicit assertion:

```js
cy.get("#header a").then(function($a){
  expect($a).to.have.attr("href", "/users")
})
```

Keep in mind these methods will internally change the chai subject, which Cypress inherits.

In other words, instead of the `$a` being returned, in fact the href's **value** is what is returned.

***

### Retry Support with Eventually

You can easily cue Cypress to retry an assertion until it passes or times out.

Simply use the chainer: `eventually` before your assertion.

> Retry until the assertion passes

```js
// Application Code
$("button").click(function(){
  $button = $(this)

  setTimeout(function(){
    $button.addClass("active")
  }, 1000)
})
```

```js
cy.get("button").click().should("eventually.have.class", "active")
```

***

### Notes

The `chainers` that `cy.should` accepts come from a variety of places. These are the language chain getter methods that [chai](http://chaijs.com/api/bdd/) introduces in their API.

Additionally they come from [chai-jquery](https://github.com/chaijs/chai-jquery).

Finally, Cypress adds its own `eventually` chainer which will automatically [retry an assertion](#retry-support-with-eventually).

List of chainers:

**[Chai](http://chaijs.com/api/bdd/)**
- to
- be
- been
- is
- that
- which
- and
- has
- have
- with
- at
- of
- same
- not
- deep
- any
- all
- a / an
- include / contain / includes / contains
- ok
- true
- false
- null
- undefined
- exist
- empty
- arguments / Arguments
- equal / equals / eq / deep.equal
- eql / eqls
- above / gt / greaterThan
- least / gte
- below / lt / lessThan
- most / lte
- within
- instanceof / instanceOf
- property / deep.property
- ownProperty / haveOwnProperty
- length / lengthOf
- match
- string
- keys / key
- throw / throws / Throw
- respondTo
- itself
- satisfy
- closeTo
- members
- change / changes / Change
- increase / increases / Increase
- decrease / decreases / Decrease

**[Chai-jQuery](https://github.com/chaijs/chai-jquery)**
- attr
- prop
- css
- data
- class
- id
- html
- text
- value
- visible
- hidden
- selected
- checked
- enabled
- disabled
- empty
- exist
- match
- contain
- descendents

**[Cypress](#retry-support-with-eventually)**
- eventually

***

> Use these chainers as strings

When utilizing these chainers you write them as `strings`. Cypress automatically splits the strings by `.` via a `reduce` to chain them all together.

In other words, Cypress isn't doing an eval. Therefore passing anything that isn't a valid chainer will result in an explicit error message.

***

> Chaining multiple assertions

Cypress makes it easy to chain assertions together. Just be wary that your assertion does not change the subject.

In this example we use `and` which is the alias of `should`. Both of these methods are identical, and work well together.

```js
// our subject is not changed by our first assertion, therefore we can use
// continue to assert against it
cy.get("option:first").should("be.selected").and("have.value", "Metallica")
```
***

> Assertions may change the subject

Sometimes using a specific chainer will automatically change the assertion subject. Cypress will follow this new subject. If `chai` internally changes the subject, then that is what is returned.

For instance in `chai`, the method [`have.property("...")`](http://chaijs.com/api/bdd/) will automatically change the subject.

Additionally in [`jquery-chai`](https://github.com/chaijs/chai-jquery#attrname-value), the methods: `attr`, `prop`, `css`, and `data` also change the subject.

As long as you're aware of the internal subject changing, you can still continue to chain assertions.

```js
// in this example our subject was changed to the string 'sans-serif' because
// have.css("font-family") internally changed the assertion subject
// which overrode what we normally return
cy.get("body").should("have.css", "font-family").and("match", /sans-serif/)
```

***

### Related
1. [and](and)
