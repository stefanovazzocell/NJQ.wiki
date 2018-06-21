`event(event,callback)` set's a callback for an event on the current set of elements
Callback is the function to callback and the event is a string name of the callback
A list of callbacks can be found on [w3schools' site](https://www.w3schools.com/jsref/dom_obj_event.asp)

```javascript
// Returns a message on right click on the page
$$('html').event('contextmenu',function () {
  alert('Annoying message');
});
```