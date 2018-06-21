`style(property,newValue)` gets or sets a given css property
Has an property parameter which indicates the property to look at.
Has an Optional newValue parameter. This parameter should be a string containing the new value to set to the css property
If no parameter is passed, it returns a string with the value of the requested css property of the first element.

```javascript
// Hides all the .loading elements by setting 'display: none'
$$('.loading').style('display', 'none');
// Returns the height property of the #div3
$$('#div3').style('height');
```