# List of devices
You can use the SMS Gateway API to get a list of your devices programmatically. Devices refer to your Android phones that you currently have connected to your SMS Gateway API account.

### Parameters

Parameter | Required | Description | Default Value
------------ | ------------- | ------------- | -------------
Page | NO | The page number (500 results per page) | 1


## Example
```php
// Getting a list of devices
$devices =  SMSGateway::getDevices();

// Getting a list of devices per page
$page = 2;
$devices =  SMSGateway::getDevices($page);

```
The result will contain a associative multidimensional array. The first item being status which is the response code returned from the SMS Gateway API. The second item being response which will be the array version of the response examples of which can be found below.

### Success Example
```json
{  
   "success":true,
   "result":{  
      "total":2,
      "per_page":500,
      "current_page":1,
      "last_page":1,
      "from":1,
      "to":2,
      "data":[  
         {  
            "id":"9",
            "name":"U5D1",
            "make":"Samsung",
            "model":"Galaxy S4",
            "number":"+4435723458",
            "provider":"Lyca",
            "country":"Poland",
            "connection_type":"GSM",
            "battery":"80",
            "signal":"16",
            "wifi":"0",
            "lat":"52.268157",
            "lng":"21.049805",
            "last_seen":1404415159,
            "created_at":100661493881
         },
         {  
            "id":"10",
            "name":"U5D1",
            "make":"Samsung",
            "model":"Galaxy S4",
            "number":"+4435723459",
            "provider":"3",
            "country":"Poland",
            "connection_type":"GSM",
            "battery":"95",
            "signal":"2",
            "wifi":"0",
            "lat":"52.52.268157",
            "lng":"21.049805",
            "last_seen":1391990399,
            "created_at":false
         }
      ]
   }
}

```

---

# Fetch Single Device
You can use the SMS Gateway API to get a get details on a specific device. This will provide you with information regarding the status of your Android phone.

### Parameters

Parameter | Required | Description
------------ | ------------- | -------------
ID | Yes |  The ID of your device


## Example
```php
// Fetching a especific device
$device_id = '1'
$device = SMSGateway::getDevice($device_id);
```

The result will contain a associative multidimensional array. The first item being status which is the response code returned from the SMS Gateway API. The second item being response which will be the array version of the response examples of which can be found below.

### Success Example
```json
{  
   "success":true,
   "result":{  
      "id":"9",
      "name":"U5D1",
      "make":"Samsung",
      "model":"Galaxy S4",
      "number":"+4435723458",
      "provider":"Lyca",
      "country":"Poland",
      "connection_type":"GSM",
      "battery":"80",
      "signal":"16",
      "wifi":"0",
      "lat":"52.268157",
      "lng":"21.049805",
      "last_seen":1404415159,
      "created_at":100661493881
   }
}
```

### Error Example
```json
{  
   "success":false,
   "errors":{  
      "id":[  
         "No device found with that ID."
      ]
   }
}
```
