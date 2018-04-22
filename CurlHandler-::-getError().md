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
A human readable error, more of them are detailed [here](https://curl.haxx.se/libcurl/c/libcurl-errors.html)