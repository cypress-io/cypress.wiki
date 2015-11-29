### [cy.siblings()](#usage)

Get the siblings of each element in the set of matched elements.

***

### [cy.siblings( *selector* )](#selector-usage)

Get the siblings of each element in the set of matched elements filtered by a selector.

***

### Usage

#### Get the siblings of each li.

```html
<ul>
  <li>Home</li>
  <li>Contact</li>
  <li class="active">Services</li>
  <li>Price</li>
</ul>
```

```js
// returns all other li's in list
cy.get(".active").siblings()
```

***

### Selector Usage

#### Get siblings of element with class `active`.

```js
// returns <li class="active">Services</li>
cy.get("li").siblings(".active")
```

***