### [cy.viewport( *width*, *height* )](#usage)

Resizes the viewport to the specified dimensions in pixels.

This command is useful for when you need to test your application in a specific width or height, such as responsive applications or applications utilizing media queries.

`cy.viewport` returns null.

***

### [cy.viewport( *preset* )](#preset-usage)

Viewport supports the following presets (in pixels):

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
// the viewport will now be changed to 1024x768
cy.viewport(1024, 768)
```

***

### Preset Usage

> Resize the viewport to iPhone 6 width and height

```js
// the viewport will now be changed to 1334x750
cy.viewport("iphone-6")
```

***

### Notes


> Cypress will restore the viewport for each command


***

> Default sizing