### CurlHandler :: setOption(constant, value)

```php
$ch = new CurlHandler('http://example.com');

//Changes the URL
$ch->setOption(CURLOPT_URL, 'http://google.com');

//Set user agent; valid UA often required for API use
$ch->setOption(CURLOPT_USERAGENT, 'EXAMPLE_USERAGENT');
```

### Parameters [2]:
  <sup>[1]</sup> **constant:** A constant representing one of the libcurl options detailed more [here](https://curl.haxx.se/libcurl/c/curl_easy_setopt.html)

  <sup>[2]</sup> **value:** The expected value for the corresponding option passed by the first parameter

### Returns:
  No return value