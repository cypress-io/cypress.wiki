Type | Returns
--- | ---
[Child Command](/commands#child) | Current Subject

### [cy.click()](#usage)

Clicks the current subject.

Like all child commands, `click` returns the current subject for further chaining.

Like all `action` commands, the subject must be visible in order to be clicked.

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


