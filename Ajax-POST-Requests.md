`post(url,data,onSuccess,onFail)` makes an asynchronous ajax POST request to a given url.
url string the url that is being called
data (optional) object containing the body of the post request
onSuccess(response,xhr) (optional) function called if success. Optional response is the string with the body of the returned data, and xhr is to access the original XMLHttpRequest
onFail(xhr) (optional) function function called in case of failure. Optionally access xhr, the original XMLHttpRequest
isJson (optional) bool true if there is the need to encode data as json, false otherwise

```javascript
// Make a request to a sample site to get an user's ip
$$().post('https://example.com/getip/?format=json',
          {},
          function (response) {
            var ipdata = JSON.parse(reponse);
            alert("Your ip is " + ipdata['ip']);
          },
          function (xhr) {
            alert("An error occurred. Response code: " + xhr.status);
          });
```