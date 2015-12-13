# List of messages
You can use the SMS Gateway API to get a list of your messages programmatically. These are messages both send and received using SMS Gateway API.

### Parameters

Parameter | Required | Description | Default Value
------------ | ------------- | ------------- | -------------
Page | NO | The page number (500 results per page) | 1

## Example
```php
// Getting a list of messages
$messages =  SMSGateway::getMessages();

// Getting a list of messages per page
$page = 2;
$messages =  SMSGateway::getMessages($page);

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
                "id":"308",
                "device_id":"4",
                "message":"hello world!",
                "status":"pending",
                "send_at":"1414624856",
                "queued_at":"0",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1414634856",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1414624856",
                "contact":{  
                    "id":"14",
                    "name":"Phyllis Turner",
                    "number":"+447791064713"
                }
            },
            {  
                "id":"176",
                "device_id":"4",
                "message":"hello world!",
                "status":"queued",
                "send_at":"1410780396",
                "queued_at":"1410796253",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1410806253",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1410780396",
                "contact":{  
                    "id":"17",
                    "name":"Ruben James",
                    "number":"+447791064716"
                }
            }
        ]
    }
}
```
---

# Fetch Single Message
You can use the SMS Gateway API to get a get details on a specific message. This will provide you with information regarding a message sent to or from your Android phone using the SMS Gateway API.

### Parameters

Parameter | Required | Description
------------ | ------------- | ------------- 
ID | YES | The ID of your message 

## Example
```php
// Getting a single message by ID
$message_id = 123456;
$message =  SMSGateway::getMessage($message_id);

```
The result will contain a associative multidimensional array. The first item being status which is the response code returned from the SMS Gateway API. The second item being response which will be the array version of the response examples of which can be found below.

### Success Example
```json
{  
    "success":true,
    "result":{  
        "id":"308",
        "device_id":"4",
        "message":"hello world!",
        "status":"pending",
        "send_at":"1414624856",
        "queued_at":"0",
        "sent_at":"0",
        "delivered_at":"0",
        "expires_at":"1414634856",
        "canceled_at":"0",
        "failed_at":"0",
        "received_at":"0",
        "error":"None",
        "created_at":"1414624856",
        "contact":{  
            "id":"14",
            "name":"Phyllis Turner",
            "number":"+447791064713"
        }
    }
}
```

### Error Example
```json
{  
   "success":false,
   "errors":{  
      "id":[  
         "No message found with that ID"
      ]
   }
}
```
---

# Send message to number
The most popular use of SMS Gateway API is sending messages. You can use our service to programmatically send a message through your Android phone.

### Parameters

Parameter | Required | Description
------------ | ------------- | ------------- 
device | YES | The ID of device you wish to send the message from
number | YES | The number to send the message to
message | YES | The content of the message to be sent
send_at | NO | Time to send the message in Unix Time format
expires_at | NO | Time to give up trying to send the message at in Unix Time format

## Example
```php
// Sendind a message with options
$deviceID = 1;
$number = '+44771232343';
$message = 'Hello World from Laravel!';

$options = [
'send_at' => strtotime('+10 minutes'), // Send the message in 10 minutes
'expires_at' => strtotime('+1 hour') // Cancel the message in 1 hour if the message is not yet sent
];

$message =  SMSGateway::sendMessageToNumber($number, $message, $deviceID, $options);


// Sendind a message instantly (without options)
$deviceID = 1;
$number = '+44771232343';
$message = 'Hello World from Laravel!';

$message =  SMSGateway::sendMessageToNumber($number, $message, $deviceID);

```

### Success Example
```json
{
    "success":true,
    "result":{
        "success":[
            {
                "id":"308",
                "device_id":"4",
                "message":"hello world from Laravel!",
                "status":"pending",
                "send_at":"1414624856",
                "queued_at":"0",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1414634856",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1414624856",
                "contact":{
                    "id":"14",
                    "name":"Phyllis Turner",
                    "number":"+447791064713"
                }
            }
        ],
        "fails":[

        ]
    }
}
```

### Error Example
```json
{
    "success": true,
    "result": {
    "success": [
    ],
    "fails": [
    "number": "+44771232343",
    "message": "hello world from Laravel!",
    "device": 1,
    "errors": {
        "device": ["The selected device is invalid"],
        }
    ]
    }
}
```
---
# Send message to many numbers
The most popular use of SMS Gateway API is sending messages. You can use our service to programmatically send a message through your Android phone.

### Parameters

Parameter | Required | Description
------------ | ------------- | ------------- 
device | YES | The ID of device you wish to send the message from
number | YES | 	An array containing the numbers the message is to be sent to
message | YES | The content of the message to be sent
send_at | NO | Time to send the message in Unix Time format
expires_at | NO | Time to give up trying to send the message at in Unix Time format

## Example
```php
// Sendind a message with options
$deviceID = 1;
$numbers = ['+44771232343', '+44771232344'];
$message = 'Hello World from Laravel!';

$options = [
'send_at' => strtotime('+10 minutes'), // Send the message in 10 minutes
'expires_at' => strtotime('+1 hour') // Cancel the message in 1 hour if the message is not yet sent
];

$message =  SMSGateway::sendMessageToManyNumbers($numbers, $message, $deviceID, $options);


// // Sendind a message instantly (without options)
$deviceID = 1;
$numbers = ['+44771232343', '+44771232344'];
$message = 'Hello World from Laravel!';


$message =  SMSGateway::sendMessageToManyNumbers($numbers, $message, $deviceID);

```

### Success Example
```json
{  
    "success":true,
    "result":{  
        "success":[  
            {  
                "id":"308",
                "device_id":"4",
                "message":"hello world from Laravel!",
                "status":"pending",
                "send_at":"1414624856",
                "queued_at":"0",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1414634856",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1414624856",
                "contact":{  
                    "id":"14",
                    "name":"+44771232343",
                    "number":"+44771232343"
                }
            },
            {  
                "id":"309",
                "device_id":"4",
                "message":"hello world from Laravel!",
                "status":"pending",
                "send_at":"1414624856",
                "queued_at":"0",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1414634856",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1414624856",
                "contact":{  
                    "id":"15",
                    "name":"+44771232344",
                    "number":"+44771232344"
                }
            }
        ],
        "fails":[  

        ]
    }
}
```

### Error Example
```json
{  
    "success":false,
    "errors":{  
        "id":[  
            "The selected contact is invalid."
        ]
    }
}
```
---

# Send message to contact
The most popular use of SMS Gateway API is sending messages. You can use our service to programmatically send a message through your Android phone.

### Parameters

Parameter | Required | Description
------------ | ------------- | ------------- 
device | YES | The ID of device you wish to send the message from
contact | YES | The contact to send the message to
message | YES | The content of the message to be sent
send_at | NO | Time to send the message in Unix Time format
expires_at | NO | Time to give up trying to send the message at in Unix Time format

## Example
```php
// Sendind a message with options
$deviceID = 1;
$contact = 14;
$message = 'Hello World from Laravel!';

$options = [
'send_at' => strtotime('+10 minutes'), // Send the message in 10 minutes
'expires_at' => strtotime('+1 hour') // Cancel the message in 1 hour if the message is not yet sent
];

$message =  SMSGateway::sendMessageToContact($contact, $message, $deviceID, $options);


// Sendind a message instantly (without options)
$deviceID = 1;
$contact = 14;
$message = 'Hello World from Laravel!';

$message =  SMSGateway::sendMessageToContact($contact, $message, $deviceID);

```

### Success Example
```json
{
    "success":true,
    "result":{
        "success":[
            {
                "id":"308",
                "device_id":"4",
                "message":"hello world from Laravel!",
                "status":"pending",
                "send_at":"1414624856",
                "queued_at":"0",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1414634856",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1414624856",
                "contact":{
                    "id":"14",
                    "name":"Phyllis Turner",
                    "number":"+447791064713"
                }
            }
        ],
        "fails":[

        ]
    }
}
```

### Error Example
```json
{  
    "success":false,
    "errors":{  
        "id":[  
            "The selected contact is invalid."
        ]
    }
}
```
---

# Send message to many contacts
The most popular use of SMS Gateway API is sending messages. You can use our service to programmatically send a message through your Android phone.

### Parameters

Parameter | Required | Description
------------ | ------------- | ------------- 
device | YES | The ID of device you wish to send the message from
contact | YES | An array containing the contacts the message is to be sent to
message | YES | The content of the message to be sent
send_at | NO | Time to send the message in Unix Time format
expires_at | NO | Time to give up trying to send the message at in Unix Time format

## Example
```php
// Sendind a message with options
$deviceID = 1;
$contacts = [14, 15];
$message = 'Hello World from Laravel!';

$options = [
'send_at' => strtotime('+10 minutes'), // Send the message in 10 minutes
'expires_at' => strtotime('+1 hour') // Cancel the message in 1 hour if the message is not yet sent
];

$message =  SMSGateway::sendMessageToManyContacts($contacts, $message, $deviceID, $options);


// Sendind a message instantly (without options)
$deviceID = 1;
$contacts = [14, 15];
$message = 'Hello World from Laravel!';


$message =  SMSGateway::sendMessageToManyContacts($contacts, $message, $deviceID);

```

### Success Example
```json
{
    "success":true,
    "result":{
        "success":[
            {
                "id":"308",
                "device_id":"4",
                "message":"hello world from Laravel!",
                "status":"pending",
                "send_at":"1414624856",
                "queued_at":"0",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1414634856",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1414624856",
                "contact":{
                    "id":"14",
                    "name":"+44771232343",
                    "number":"+44771232343"
                }
            },
            {
                "id":"309",
                "device_id":"4",
                "message":"hello world from Laravel!",
                "status":"pending",
                "send_at":"1414624856",
                "queued_at":"0",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1414634856",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1414624856",
                "contact":{
                    "id":"15",
                    "name":"+44771232344",
                    "number":"+44771232344"
                }
            }
        ],
        "fails":[

        ]
    }
}
```

### Error Example
```json
{  
    "success":false,
    "errors":{  
        "id":[  
            "The selected contact is invalid."
        ]
    }
}
```
---
## Send many messages to many recipients
The most popular use of SMS Gateway API is sending messages. You can use our service to programmatically send a message through your Android phone. The many to many API call allows you to send custom bulk messages.

### Parameters

Parameter | Required | Description
------------ | ------------- | ------------- 
data | YES | An array in the following format: 

#### Array format

key | Required | Description
------------ | ------------- | ------------- 
device | YES | The ID of device you wish to send the message from
number / contact| YES | Either number / contact id of recipient
message| YES | The content of message to be sent
send_at| NO | Time to send the message in Unix Time format
expires_at| NO | Time to give up trying to send the message at in Unix Time format


## Example
```php
// Sendind many messages
$data[] = [
'device' => 1,
'number' => '+4412345678',
'message' => 'Hello World 1',
'send_at' => strtotime('+10 minutes'),
'expire_at' => strtotime('+1 hour'){  
    "success":true,
    "result":{  
        "success":[  
            {  
                "id":"308",
                "device_id":"4",
                "message"{
    "success":true,
    "result":{
        "success":[
            {
                "id":"308",
                "device_id":"4",
                "message":"hello world from Laravel!",
                "status":"pending",
                "send_at":"1414624856",
                "queued_at":"0",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1414634856",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1414624856",
                "contact":{
                    "id":"14",
                    "name":"+44771232343",
                    "number":"+44771232343"
                }
            },
            {
                "id":"309",
                "device_id":"4",
                "message":"hello world from Laravel!",
                "status":"pending",
                "send_at":"1414624856",
                "queued_at":"0",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1414634856",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1414624856",
                "contact":{
                    "id":"15",
                    "name":"+44771232344",
                    "number":"+44771232344"
                }
            }
        ],
        "fails":[

        ]
    }
}:"hello world from Laravel!",
                "status":"pending",
                "send_at":"1414624856",
                "queued_at":"0",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1414634856",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1414624856",
                "contact":{  
                    "id":"14",
                    "name":"Phyllis Turner",
                    "number":"+447791064713"
                }
            }
        ],
        "fails":[  

        ]
    }
}
];

$data[] = [
'device' => 2,
'contact' => 1,
'message' => 'Hello World 2'
];

$message =  SMSGateway::sendManyMessages($data);
```

### Success Example
```json
{  
    "success":true,
    "result":{  
        "success":[  
            {  
                "id":"308",
                "device_id":"4",
                "message":"hello world from Laravel!",
                "status":"pending",
                "send_at":"1414624856",
                "queued_at":"0",
                "sent_at":"0",
                "delivered_at":"0",
                "expires_at":"1414634856",
                "canceled_at":"0",
                "failed_at":"0",
                "received_at":"0",
                "error":"None",
                "created_at":"1414624856",
                "contact":{  
                    "id":"14",
                    "name":"Phyllis Turner",
                    "number":"+447791064713"
                }
            }
        ],
        "fails":[  

        ]
    }
}
```

### Error Example
```json
{  
    "success":false,
    "errors":{  
        "id":[  
            "The selected contact is invalid."
        ]
    }
}
```