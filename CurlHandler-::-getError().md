### CurlHandler :: getError()

```php
$ch = new CurlHandler('this_is_not_a_valid_URL');

$ch->execute();

//"Couldn't resolve host name"
echo $ch->getError();
```

### Parameters [0]:
No parameters

### Returns:
One of the human readable errors detailed [here](https://curl.haxx.se/libcurl/c/libcurl-errors.html)