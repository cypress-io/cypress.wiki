### [cy.blur()](#usage)

Force the blur event to trigger on the current subject.

Returns the existing subject.

***

### [cy.blur( *options* )](#options-usage)

Blur supports these options:

Option | Default | Notes
--- | --- | --- 
force | false | Forces blur, disables error checking prior to blur

***

### Usage

```html
<textarea name="comment"></textarea>
```

```js
// causes the blur event to fire on the <textarea>
// and returns the same <textarea> for further chaining
cy.get("[name='comment']").type("foo").blur()
```

### Options Usage

```js
// forces blur event to fire whether or not
// the element is currently in focus
cy.get("input:first").blur({force: true})
```