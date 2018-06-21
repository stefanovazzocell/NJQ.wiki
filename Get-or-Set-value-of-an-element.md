`val(newValue)` gets or sets the value of an element(s)
Has an optional newValue parameter. This parameter should be a string containing the new value to set to each selected element.
If no parameter is passed, it returns a string with the value of the first element.

```javascript
// Returns the value of #username
$$('#username').val();
// Sets the username as 'Bob'
$$('#username').val('Bob');
```