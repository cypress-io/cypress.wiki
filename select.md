### [cy.select( *text* )](#text-usage)

Selects an option within a `<select>` element based on the text content within the option.

***

### [cy.select( *value* )](#value-usage)

Selects an option within a `<select>` element based on the value of the option.

***

### Text Usage

> Select the option with the text `apples`

```html
<select>
  <option value='456'>apples</option>
  <option value='457'>oranges</option>
  <option value='458'>bananas</option>
</select>
```

```js
cy.get("select").select("apples")
```

***

### Value Usage

> Select the option with the value "456"

```html
<select>
  <option value='456'>apples</option>
  <option value='457'>oranges</option>
  <option value='458'>bananas</option>
</select>
```

```js
cy.get("select").select("456")
```