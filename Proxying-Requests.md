Often third-party scripts are added to the page by appending a script tag, such as:

```javascript
var script = document.createElement('script');
script.url = 'http://some-third-party-script.com/tracking.js';
document.head.appendChild(script);
```

When added using this traditional script append approach, the script's response *do not* require [Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) headers.

However, because Partytown requests the scripts using [fetch()](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API), then the script's response do require the correct CORS headers.

Many third-party scripts already provide the correct CORS headers, but not all do. For services that do not add the correct headers, then a proxy must be used in order to provide the CORS headers. 

## CORS Response Header

```
Access-Control-Allow-Origin: *
```
