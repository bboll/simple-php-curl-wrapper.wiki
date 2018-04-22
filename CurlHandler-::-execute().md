### CurlHandler :: execute()
```php
$ch = new CurlHandler('http://example.com');

$ch->setOption(CURLOPT_URL, 'http://google.com');
$ch->setOption(CURLOPT_USERAGENT, 'EXAMPLE_USERAGENT');

//Returns the result on success
$ch->setOption(CURLOPT_RETURNTRANSFER, true);

$ch->execute();
```
### Parameters [0]:
No parameters

### Returns:
Returns ```TRUE``` on success or ```FALSE``` on failure. If ```CURLOPT_RETURNTRANSFER``` is set, it will return the result on success instead.