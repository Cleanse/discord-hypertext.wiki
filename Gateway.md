### Gateway
[Back to main Docs](Home)

#### Show Discord Gateway

```php
$discord = new Discord($email_address, $password);
$gateway = $discord->api('gateway')->show();
print_r($gateway);
```

Returns an array with your designated gateway.