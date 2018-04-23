### CurlMultiHandler :: addHandle(handle)
```php
$mch = new CurlMultiHandler();
$ch = new CurlHandler('http://example.com');

$mch->addHandle($ch);

$mch->execute();

$mch->close();
```
### Parameters [1]:
<sup>[1]</sup> **handle:** A CurlHandler object to be added to the multi handler

### Returns:
The numerical constant CURLM_OK (0) will be returned if successful. A number corresponding to an error will be returned otherwise. Those errors are detailed [here](https://curl.haxx.se/libcurl/c/libcurl-errors.html#CURLMcode)