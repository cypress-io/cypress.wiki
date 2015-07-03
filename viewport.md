### [cy.viewport( *width*, *height* )](#usage)

Resizes the viewport to the specified dimensions in pixels.

`viewport` returns null.

***

### [cy.viewport( *preset* )](#preset-usage)

Viewport supports the following presets (all width / height in pixels):

| Preset name | width | height |
| ----------- | ----- | ------ |
| macbook-15  | 1440  | 900    |
| macbook-13  | 1280  | 800    |
| macbook-11  | 1366  | 768    |
| ipad-2      | 1024  | 768    |
| ipad-mini   | 1024  | 768    |
| ipad-retina | 2048  | 1536   |
| iphone-6+   | 1920  | 1080   |
| iphone-6    | 1334  | 750    |
| iphone-5    | 1136  | 640    |
| iphone-4    | 960   | 640    |
| iphone-3    | 320   | 480    |

***

### Usage

> Resize the viewport to 1024x768

```js
// returns null
cy.viewport(1024, 768)
```

***

### Preset Usage

> Resize the viewport to iPhone 6 width and height

```js
// returns null
cy.viewport("iphone-6")
```
```

***

### Notes

> Events which are fired

```js
cy.get("input[type=submit]").click()
// mousedown
// focus
// mouseup
// click
```

The events are fired exactly to the spec, including the coordinates of where the event took place.

At the moment, `mouseover` and `mouseout` events are not fired but this will be done soon.

Additionally if the `mousedown` event causes the element to be removed from the DOM, the remaining events should continue to be fired, but to the resulting element left below the removed element.  This has also not been implemented but will be implemented at some point as well.

***

> Focus is given to the first focusable element

Just like real browsers, clicking for example a `<span>` inside of a `<button>` will properly give the focus to the button, since that's what would happen in a real user scenario.

However Cypress additionally handles situations where a child descendent is clicked inside of a focusable parent, but actually isn't visually inside the parent (per the CSS Object Model). In those cases if no focusable parent is found the window is given focus instead (which matches a real browser).

***

> Mousedown cancellation will not cause focus

If the mousedown event has its default action prevented (`e.preventDefault()`) then the element will not receive focus as per the spec.

***

> Coordinates of a click

Additionally the coordinates of the click will be recorded the exact moment the click happens. When hovering over the `click` command Cypress will display a red "hitbox" indicator visually showing you where the click event occurred on the page.
