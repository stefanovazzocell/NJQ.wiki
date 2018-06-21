`prop(property,newValue)` gets or sets the property of an element(s)
Has an optional newValue parameter. This parameter should be a string containing the new property to set to each selected element.
If no parameter is passed, it returns a string with the value of the first element.

```javascript
// Returns the name property of the first input
$$('input').prop('name');
// Sets the username's name as 'user'
$$('#username').prop('name','user');
```