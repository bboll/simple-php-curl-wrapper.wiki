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
No return value