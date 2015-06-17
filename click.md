### [cy.click()](#usage)

Clicks the current subject.

Like all child commands, `click` returns the current subject for further chaining.

Like all `action` commands, the subject must be visible in order to be clicked.

### [cy.click( *options* )](#options-usage)

Pass DOM command options including `{force: true}` to change the click's behavior.

### Usage

> Click the button

```html
<button type="submit">Submit</button>
```

```js
// returns <button type="submit">Submit</button>
cy.get("button").click()
```

***

### Options Usage

> Force a click

```javascript
// this will disable the built-in logic for ensuring 
// the element is visible, and is physically clickable
cy.click({force: true})
```

This is useful when you just want a click simulated like a real click but want to disable the error checking that happens prior to a click.

Be careful with this method though because it allows the click to happen where it might actually be impossible for a real user to click.

***

### Notes

> Event Simulation
```js
// mousedown
// mouseup
// click
cy.get("input[type=submit]").click()
```

***

> Coordinates of a click


