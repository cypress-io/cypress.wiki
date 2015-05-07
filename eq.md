### [cy.eq( *index* )](#index-usage)

Reduce the set of matched elements to the one at the specified index.

### [cy.eq( *indexFromEnd* )](#index-usage)
Providing a negative number indicates a position starting from the end of the set, rather than the beginning

### Index Usage

> Find the 2nd element within the elements

```html
<ul>
  <li>tabby</li>
  <li>siamese</li>
  <li>persian</li>
  <li>sphynx</li>
  <li>burmese</li>
</ul>
```

```js
cy.get("li").eq(1).contains("siamese") // -> true
```

> Find the 2nd from the last element within the elements

```js
cy.get("li").eq(-2).contains("sphynx") // -> true
```
