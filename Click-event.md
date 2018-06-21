`onClick(callback)` set's a click callback for an event on the current set of elements
Callback is the function to callback.

```javascript
// Returns a message on right click on the page
$$('button').onClick(function () {
  alert('Button clicked!');
});
```