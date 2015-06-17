### [cy.click()](#usage)

Clicks the current subject.

Like all child commands, `click` returns the current subject for further chaining.

Like all `action` commands, the DOM subject must be in a "clickable" state prior to the click event happening.

Click will automatically wait and retry until the element becomes "clickable". It must be visible and not covered by another element.

Cypress will scroll the element into view prior to attempting the click.

***

### [cy.click( *options* )](#options-usage)

Click supports these options:

Option | Default | Notes
--- | --- | --- 
force | false | Forces click, disables error checking prior to click
timeout | 4000 | Total time to retry the click
interval | 50 | Interval which to retry a click

***

### Usage

> Click the button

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
cy.get("input[type=submit]").click({force: true})
```

This is useful when you want the click issued no matter what. Forcing a click disables the error checking that happens prior to a click.

Be careful with this option because it allows the click to happen where it might actually be impossible for a real user to click.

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


