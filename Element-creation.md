#element()

###element([selector])
* `selector` - Optional. CSS selector to create element.

If `selector` is provided then returns new `Element` with tag, classes or id provided in `selector`.
Else returns new `<div>`. Element's tag could be omitted to create div.
```js
var red_div = element('.red')
```

#text()

###element(text)
* `text` - Text to create new `TextNode`

It's easier to use `TextNode`s if you want to change element's text more dynamically
```js
var red_div = element('.red')
red_div.append(text('I\'m red!'))
```

#e()

###e([selector])
* `selector` - Optional. CSS selector to create element.

same as `element()`

#t()

###t(text)
* `text` - Text to create new `TextNode`

same as `text()`
