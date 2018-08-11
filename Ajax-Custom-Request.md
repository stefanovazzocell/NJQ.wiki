`ajax(url,method,data,onSuccess,onFail,contentType)` makes an asynchronous ajax request to a given url.
url string the url that is being called
method(optional) string specifies the methodof the request
data (optional) object containing the parameters of the get request to be passed with the url
onSuccess(response,xhr) (optional) function called if success. Optional response is the string with the body of the returned data, and xhr is to access the original XMLHttpRequest
onFail(xhr) (optional) function function called in case of failure. Optionally access xhr, the original XMLHttpRequest
contentType (optional) string specifies the content type header
isJson (optional) bool true if there is the need to encode data as json, false otherwise

```javascript
// Make a request to a sample site to get an user's ip
$$().ajax('https://example.com/getip/',
          'POST',
          { format: 'json' },
          function (response) {
          var ipdata = JSON.parse(reponse);
          alert("Your ip is " + ipdata['ip']);
          },
          function (xhr) {
          alert("An error occurred. Response code: " + xhr.status);
});
```