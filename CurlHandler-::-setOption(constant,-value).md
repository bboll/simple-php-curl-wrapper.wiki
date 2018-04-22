### CurlHandler :: setOption($option, $value)

```php
$ch = new CurlHandler('http://example.com');

//Changes the URL
$ch->setOption(CURLOPT_URL, 'http://google.com');

//Set user agent; valid UA often required for API use
$ch->setOption(CURLOPT_USERAGENT, 'EXAMPLE_USERAGENT');
```

Some more options can be found [here](https://curl.haxx.se/libcurl/c/curl_easy_setopt.html).