`encodeDataForURI(data)` encodes an object such as {user: 'bob', password: 'secret'} to a string 'user=bob&password=secret'.
data (optional) object containing the data to encode

```javascript
// Encodes an action for a url
var cmd = 'newuser';
var u = 'example.com/?';
u += $$().encodeDataForURI({
  todo: action
});
// Prints 'example.com/?todo=newuser'
console.log(u);
```