### CurlMultiHandler :: setMultiOption(constant, value)
In addition to [setting options for each individual handle](https://github.com/bboll/simple-php-curl-wrapper/wiki/CurlHandler-::-setOption(constant,-value)) or [setting those same options for multiple handles](https://github.com/bboll/simple-php-curl-wrapper/wiki/CurlMultiHandler-::-setOption(constant,-value)), more options exist for how these requests are handled in parallel.

```php
$mch = new CurlMultiHandler();
$ch = new CurlHandler('http://example.com');

$mch->addHandle($ch);

//Limit caching of connections to 10 at a time, closes oldest first when limit is reached
$mch->setMultiOption(CURLMOPT_MAXCONNECTS, 10);

$mch->execute();

```

### Parameters [2]:
  <sup>[1]</sup> **constant:** A constant representing one of the libcurl options for multi handles detailed more [here](https://curl.haxx.se/libcurl/c/curl_multi_setopt.html)

  <sup>[2]</sup> **value:** The expected value for the corresponding option passed by the first parameter

### Returns:
  No return value