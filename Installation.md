### 1. Dependency

Using <a href="https://getcomposer.org/" target="_blank">composer</a>, execute the following command to automatically update your `composer.json`:

```shell
composer require limatheus/smsgateway
```

or manually update your `composer.json` file

```json
{
    "require": {
        "limatheus/smsgateway": "^1.0.0"
    }
}
```

### 2. Provider

You need to update your application configuration in order to register the package, so it can be loaded by Laravel. Just update your `config/app.php` file adding the following code at the end of your `'providers'` section:

```php
// file START ommited
    'providers' => [
        // other providers ommited
        Limatheus\SmsGateway\SmsGatewayServiceProvider::class,
    ],
// file END ommited
```

### 3. Facade
In order to use the `SMSGateway` facade, you need to register it on the `config/app.php` file, you can do that the following way:

```php
// config.php file
// file START ommited
    'aliases' => [
        // other Facades ommited
        'SMSGateway' => Limatheus\SmsGateway\Facade::class,
    ],
// file END ommited
```

### 4. Publishing configuration 

To publish the default configuration file, execute the following command:

```shell
php artisan vendor:publish
```

### 5. Set your credentials
In order to use the `SMSGateway`, you need set your crenditals on the `config/smsgateway.php` file, you can do that the following way:

```php
// smsgateway.php  config file
// file START ommited
    return [
        'email' => 'demo@smsgateway.me',
        'password' => 'your.password'
    ];
// file END ommited
```