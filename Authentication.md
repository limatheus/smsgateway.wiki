Authentication
In order to use the SMS Gateway API you  need set your crenditals on the `config/smsgateway.php` file, you can do that the following way:

### Parameters

Parameter | Required | Description
------------ | ------------- | -------------
email | Yes | Your username for the site
password | Yes | Your password for the site

### Example

```php
// smsgateway.php  config file
// file START ommited
    return [
        'email' => 'demo@smsgateway.me',
        'password' => 'your.password'
    ];
// file END ommited
```