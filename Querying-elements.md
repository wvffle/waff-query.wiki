#query()

###query(selector, [root])
* `selector` - CSS selector to query element.
* `root` - Optional. An instance of `NodeList`, or `Array`

Finds first element that matches `selector`. If `root` is provided then query is done only from elements of `root`.
For example:
```js
  var header = q('header'); // Looks for `<header>` inside of entire html
  var logo = q('img.logo', header.children) // Finds `<img class='logo'>` inside array of headers children
```

###query.all(selector, [root])
* `selector` - CSS selector to query elements.
* `root` - Optional. An instance of `NodeList`, or `Array`

Finds all elements that are matching `selector`. If `root` is provided then query is done only from elements of `root`.
For example:
```js
  var divs = qq('div'); // Looks for every `<div>` inside of entire html
  var logo = qq('.red', divs) // Finds every div that contains class `red` inside array of every `<div>`
```

# Element.query()

### Element.query(selector)
* `selector` - CSS selector to query element's children.

Finds first child that is matching `selector`. For example:
```js
var header = document.body.q('header'); // Finds first `<header>` inside `<body>`
var nav = header.q('nav'); // Looksfor first `<nav>` inside `<header>`
```

### Element.query.all(selector)
* `selector` - CSS selector to query element's children.

Finds evety child that is matching `selector`. For example:
```js
var p = document.body.qq('p'); // Finds first `<p>` inside `<body>`
```

#q()

###q(selector, [root])
* `selector` - CSS selector to query element.
* `root` - Optional. An instance of `NodeList`, or `Array`

Same as `query(selector, [root])`

#qq()

###qq(selector, [root])
* `selector` - CSS selector to query element.
* `root` - Optional. An instance of `NodeList`, or `Array`

Same as `query.all(selector, [root])`

#Element.q()

###Element.q(selector)
* `selector` - CSS selector to query element.

Same as `Element.query(selector)`

#Element.qq()

###Element.qq(selector)
* `selector` - CSS selector to query element.

Same as `Element.query.all(selector)`