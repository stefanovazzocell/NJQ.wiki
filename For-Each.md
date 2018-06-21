`each(fn)` calls a function on every selected element.
The function should have two parameters:
1. element - is the current selected element
2. index - is the index of the current element

```javascript
// Log a message for every 'p' element
$$('p').each(function(element, index){
  console.log(index + ' - A paragraph element!');
});
```