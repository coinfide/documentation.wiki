# Requirements

PHP 5.3 + and Curl extension are required. PHPUnit is needed to run the tests.

# Installation

PHP SDK is available as [Composer](https://getcomposer.org) package. To install it, call:

```shell
composer.phar require coinfide/php-sdk dev-master
```

You can also download it from the [GitHub repository](https://github.com/coinfide/php-sdk) directly.

# Implementation details

[Client](https://github.com/coinfide/php-sdk/blob/master/lib/Client.php) is a core object abstracting all integration. [Entities](https://github.com/coinfide/php-sdk/tree/master/lib/Entity) mostly mirror [API Objects](API-objects) with a few additions:

* ```WrappedOrder``` is used to process returned order (see [Create order](API-methods#create-order-ordercreate));
* ```Token``` abstracts authentication token.

All Entites provide built-in validation. [CoinfideException](https://github.com/coinfide/php-sdk/blob/master/lib/CoinfideException.php) is thrown in case of any error.

# Usage

To run the SDK and examples, copy ```.env.example``` to ```.env``` and fill corresponding values. To bootstrap Coinfide client, first you need to create the client object, set mode ("demo" or "production"), and set the credentials:

```php
$client = new Client();
$client->setMode('demo');
$client->setCredentials('user', 'password');
```

After that you can call any of Coinfide methods.

# Examples

The repository contains three examples:

* [example.php](https://github.com/coinfide/php-sdk/blob/master/example.php), which creates new order and redirects user to payment form; update code to match your e-mail for the example to work;
* [refund.php](https://github.com/coinfide/php-sdk/blob/master/refund.php) demonstrates refund call;
* [callback.php](https://github.com/coinfide/php-sdk/blob/master/callback.php) demonstrates callback request verification.