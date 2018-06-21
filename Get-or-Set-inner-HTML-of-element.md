`html(newHtml)` gets or sets the inner html of an element(s)
Has an optional newHtml parameter. This parameter should be a string containing the new inner html to set to each selected element.
If no parameter is passed, it returns a string with the inner html of the first element.

```javascript
// Returns the inner html of the first .readme
$$('.readme').html();
/* Writes 'Hello World!' to every selected
* paragraph element
*/
$$('p').html('Hello World!');
```