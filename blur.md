### [cy.blur()](#usage)

Force blur of the current subject.

Returns the existing subject.

***

### [cy.blur( *options* )](#options-usage)

Blur supports these options:

Option | Default | Notes
--- | --- | --- 
force | false | Forces blur, disables error checking prior to blur

***

### Usage

#### Blur the comment input.

```js
// causes the blur event to fire on the <textarea>
// and returns the same <textarea> for further chaining
cy.get("[name='comment']").type("Nice Product!").blur()
```

### Options Usage

#### Blur the first input ignoring whether the input is currently focused.

```js
// forces blur event to fire whether or not
// the element is currently focused
cy.get("input:first").blur({force: true})
```

***

### Command Log

```js
cy.get(".left-nav").find("li.active").next()
```

The commands above will display in the command log as:

<img width="524" alt="screen shot 2015-11-27 at 1 37 36 pm" src="https://cloud.githubusercontent.com/assets/1271364/11446921/58a14e34-950c-11e5-85ba-633b7ed5d7f1.png">

When clicking on the `blur` command within the command log, the console outputs the following:

<img width="525" alt="screen shot 2015-11-27 at 1 37 53 pm" src="https://cloud.githubusercontent.com/assets/1271364/11446923/5c44a2ca-950c-11e5-8080-0dc108bc4959.png">

### Related
1. [focused](focused)
2. [focus](focus)