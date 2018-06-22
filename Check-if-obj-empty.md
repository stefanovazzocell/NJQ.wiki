`isEmptyObject(obj)` checks if a javascript objecct is empty.
obj object containing the data to check

```javascript
// This first example will not do anything
var obj = {};
if (! $$().isEmptyObject(obj)) {
  // Do something
}
// This first example will do anything
obj = { user: 'alice' };
if (! $$().isEmptyObject(obj)) {
  // Do something
}
```