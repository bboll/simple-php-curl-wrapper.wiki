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

Some more options can be found [here](https://curl.haxx.se/libcurl/c/curl_easy_setopt.html).

