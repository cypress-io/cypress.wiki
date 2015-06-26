### [cy.type( *text* )](#usage)

Types into the current DOM subject.

Prior to typing, Cypress will issue a [click action command](click), which will cause the element to receive focus.

Text may include these special character sequences:

Sequence | Notes
--- | ---
{{} | Types the literal `{` key
{esc} | Types the Escape Key
{enter} | Types the Enter Key
{selectall} | Selects all text by creating a `selection range`
{del} | Deletes character to the right of the cursor.
{backspace} | Deletes character to the left of the cursor
{leftarrow} | Moves cursor left.
{rightarrow} | Moves cursor right.
***

### [cy.type( *text*, *options* )](#options-usage)

Click supports these options:

Option | Default | Notes
--- | --- | --- 
force | false | Forces click, disables error checking prior to click
timeout | 4000 | Total time to retry the click
interval | 50 | Interval which to retry a click
delay | 10 | Delay after each keypress

***

### Usage

> Type into the textarea.

```html
<form>
  <textarea rows="4" cols="50"></textarea>
</form>
```

```js
// issues all key-based events
// and returns <textarea> for further chaining
cy.get("textarea").type("Hello world")
```

### Notes

> Simulated Events vs Native Events

When Cypress is running on your local computer, all events are simulated identically to real native events.

There should be no distinguishable difference between these simulated events and real native events. We chose to model these simulated events to match what `Chrome` fires. In other words, using `cy.type` should essentially match actually typing keys on your keyboard while in `Chrome`.

However, when Cypress is run in `cross browser mode`, Cypress uses the actual `OS keyboard` to type, and therefore the browser will fire all of its native events as you'd expect.

This strategy works well because when you are in development you are working in `Chrome`.  Using simulated events is extremely fast, the browser window does **NOT** need to be in focus, and because we simulate events identically to their native counterpart, your application code won't be able to tell the difference anyway. But what about when you run your Cypress tests in other browsers?

Because browsers implement events differently it's important to ensure each browser fires it's native events as it's programmed to do. Therefore when you run Cypress in `cross browser mode` we use the operating system to control the keyboard. In doing so, each browser will fire their native events with no event simulation. 

