#Parsing selector string

### parseSelector(selector)
* `selector` - CSS selector to parse.

Parses selector to object. Example output:
```js
{
  tag: 'div', // tag name. If tag was not provided returns empty string
  id: '#footer', // id. If id was not provided returns `false`
  classList: [ 'red' ] // Array of classes. If classes were not provided returns empty array
}
```


### ps(selector)
* `selector` - CSS selector to parse.

Same as above