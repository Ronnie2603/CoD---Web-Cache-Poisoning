# Parameter cloacking : walktrough (with ZAP)

1. Notice that the `utm_content` parameter is supported and excluded from the cache key;
2. Notice that using `;` to append another parameter to `utm_content` is treated as only one parameter (which is also excluded by the cache key);
3. Notice that every page imports `/js/geolocate.js`, executing the `setCountryCookie()` callback function;
4. Send the request `GET /js/geolocate.js/?callback=setCountryCookie`;
5. Notice that the name of the function that is called on the returned data can be edited by editing the `callback` parameter;
6. Send the request `GET /js/geolocate.js?callback=setCountryCookie&utm_content=foo;callback=bar` using a Fuzzer (with payload `Empty/Null` repeated 100 times. Be sure to use 1 Concurred Scanning Thread per Scan);
7. Notice that the callback function has now the name `bar`;
8. Send the request `GET /js/geolocate.js?callback=setCountryCookie&utm_content=foo;callback=alert(1)` using a Fuzzer (with payload `Empty/Null` repeated 100 times. Be sure to use 1 Concurred Scanning Thread per Scan);
9. Reload the page. You should see the alert popup.