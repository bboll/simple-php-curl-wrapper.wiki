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

