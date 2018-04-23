### CurlMultiHandler :: close()
```php
$mch = new CurlMultiHandler();
$ch = new CurlHandler('http://example.com');

$mch->addHandle($ch);

$mch->execute();

$mch->close();
```
### Parameters [0]:
No parameters

### Returns:
No return value