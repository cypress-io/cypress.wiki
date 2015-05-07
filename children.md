### children

#### [cy.children()](#children-usage)

Get the children of each element in the set of matched elements, optionally filtered by a selector.

#### [cy.children( *selector* )](#children-selector-usage)

The `.children()` method optionally accepts a selector expression. If the selector is supplied, the elements will be filtered by testing whether they match it.

##### children Usage

```html
<ul class="level-1">
  <li class="item-i">I</li>
  <li class="item-ii">II
    <ul class="level-2">
      <li class="item-a">A</li>
      <li class="item-b">B
        <ul class="level-3">
          <li class="item-1">1</li>
          <li class="item-2">2</li>
          <li class="item-3">3</li>
        </ul>
      </li>
      <li class="item-c">C</li>
    </ul>
  </li>
  <li class="item-iii">III</li>
</ul>
```

```js
// returns [
//  <li class="item-a"></li>, 
//  <li class="item-b"></li>, 
//  <li class="item-c"></li>
// ]
cy.get("ul.level-2").children()
```

##### children Selector Usage

```html
<div>
  <span>Hello</span>
  <p class="selected">Hello Again</p>
  <div class="selected">And Again</div>
  <p>And One Last Time</p>
</div>
```

```js
// returns [<p class="selected">Hello Again</p>, <div class="selected">And Again</div>]
cy.get("div").children(".selected")
```
