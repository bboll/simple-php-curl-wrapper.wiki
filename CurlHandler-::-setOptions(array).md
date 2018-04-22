### CurlHandler :: setOptions(array)

```php
$options = array(
    CURLOPT_USERAGENT => "EXAMPLE_USERAGENT",
    CURLOPT_POST => false,
    CURLOPT_RETURNTRANSFER => true
);

$ch = new CurlHandler('http://example.com');
$ch->setOptions($options);
```

### Parameters [1]:
  <sup>[1]</sup> **array:** An array containing constants as keys each representing one of the libcurl options detailed more [here](https://curl.haxx.se/libcurl/c/curl_easy_setopt.html) and their corresponding expected values

### Returns:
No return value
