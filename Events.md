#EventTarget.on()

###EventTarget.on(event, callback, [capture])
* `event` - Name of listened event.
* `callback` - Event callback function
  * `event` - An instance of `Event`
* `capture` - Optional. Boolean that determinates if use capture

Adds listener on event to an event target. Acts like `Element.addEventListener()`.
```js
q('.logo').on('click', function(e){
  console.log('Logo clicked!', 'event:', e);
})
```

#EventTarget.once()

###EventTarget.once(event, callback, [capture])
* `event` - Name of listened event.
* `callback` - Event callback function
  * `event` - An instance of `Event`
* `capture` - Optional. Boolean that determinates if use capture

Same as `EventTarget.on()` but works only once.
```js
q('.logo').once('click', function(e){
  console.log('This message won\'t appear again!');
})
```

#EventTarget.off()

###EventTarget.off(event, [callback], [capture])
* `event` - Name of listened event.
* `callback` - Optional. Event callback function to remove.
* `capture` - Optional. Boolean that determinates if use capture

Removes listener from an event target. If `callback` is not provided - every listener of event is removed.
```js
q('.logo').off('click')
q('.logo').off('mouseover', callback)
```

#EventTarget.event()

###EventTarget.event(event)
* `event` - Name of triggered event or instance of `Event`.

Triggers event on target.
```js
q('.logo').event('my-event')
q('.logo').event(new MouseEvent('click'))
```

#Element.observe()

###Element.observe()
Observes element changes and creates custom event `mutation`
```js
q('.logo').observe();
q('.logo').on('mutation', function(m){
  console.log('mutation:', m)
})
```