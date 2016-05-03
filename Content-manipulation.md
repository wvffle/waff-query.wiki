#Element.text()

###Element.text([text])
* `text` - Text to use instead of whole element's html.

If `text` is provided removes whole html and creates new `TextNode` inside element.
Else returns current element textContext.

#Element.html()

###Element.html([html])
* `html` - Html to use.

If `html` is provided removes current html and creates new from string.
Else returns current element innerHTML.

#TextNode.set()

###TextNode.set(text)
* `text` - String to be set.

Sets text of target.
```js
  var okay = text('okay')
  okay.set('not '+okay.get())
```

#TextNode.get()

###TextNode.get()
Returns current text of target
```js
  var okay = text('okay')
  okay.set('not '+okay.get())
```