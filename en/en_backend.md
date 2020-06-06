# Zuul-AC Internas 

## Zuul-AC Websocket Interface

Zuul provides a web socket interface to talk to a smart home system - because in the end some system needs to open the door :-) . 

In the Node-RED folder there's a sample flow for Node-RED

Via the websocket Zuul and the the Smart Home exchanges JSON messages in both directions, so also the Smart Home need to react on incoming messages.

Actual we have two different messages:

### User Allowance Request

The first one comes from Zuul and requests, if a user is just now allowed to get a oneTimePassword to open the door. The smart home can reject this request in case that e.g. nobody is at home and there are no visitors wanted just now.

So the request from Zool is


```json
{
"type":"otprequest",
"config":{
   "first_name":"Steffen",
   "last_name":"Köhler",
   "user_id":"1137173018",
   "language":"de"
   }
}
```

Requestor | Zuul
----------|--

Element          |  Value         |  Comment
-----------------|----------------|---------
 `type`        | `otprequest` | request identifier
 `config` | JSON | user data, in case of interest


Then the Smart Home answers

```json
{
"type":"ac_otprequest",
"config:{
   "first_name":"Steffen",
   "last_name":"Köhler",
   "user_id":"1137173018",
   "language":"de",
   "result":true,
   "msg":"Hinein spaziert! Dein QRCode ist {0} Sekunden gültig",
   "type":"qrcode",
   "keypadchars":"1234567890ABCD",
   "length":10,
   "valid_time":60
   }
}
```
Answerer | Smart Home
----------|--

Element          |  Value         |  Comment
-|-|-
`type` | `ac_otprequest` | request identifier
`config` | .. | reply of the user data plus some extra:
`result` | Boolean | If True, it's ok to give a OTP code to the User. If False, the user gets a decline message| 
| `msg` | String | optional, message to the user| 
| `type` | String | if `qrcode`, then code is sent as QRCode Image to the user, otherways as text| 
| `keypadchars` | String | if type is not `qrcode`. this set of chars is used to generate the OTP out of. Useful if there's a keypad at the door to define which keyboard buttons are available| 
| `length` | Number | number of characters of the generated OTP | 
| `valid_time` | Number | time in seconds how long the OTP is valid | 


## OTP validation Request

When the Smart Home receives a OTP e.g. via Keypad or QRCode reader, it need to validate the code to finally open the door.

So the Smart Home sends

```json
{
"type": "ac_tokenquery",
"config":{
   "token": "DB57B1D1A0"
   }
}
```

Requestor | Smart Home
-|-

Element | Value | Comment
-|-|-
| `type` | `ac_tokenquery` | request identifier|
| `token` | String | the OTP to check| 

and receives a message back from Zuul, where the `valid` value tells if the OTP is valid  to open the door.

The `msg` part contains a copy of the original `ac_tokenquery` request to allow the smart home to carry some more data with the request, e.g. a door identifier in case the home has several doors and qrcode readers

```json
{
"type":"tokenstate",
"config":{
   "valid":false,
   "msg": {
         "token": "DB57B1D1A0"
      }
   }
}
```

Answerer | Smart Home
-|-

Element | Value | Comment
-|-|-
| `type` | `tokenstate` | request identifier|
| `valid` | Boolean | OTP is valid or not| 


## Not implemented Features
What do "not implemented features" mean?

The overall idea, what Zuul should be able to do, exceeds the todays level of implementation. That's simply because, why I should put all such efforts into the software if in the end nobody wants such features or the software is not used at all?

So I just layouted the software design to support more, but I did not implement it so far.

These features are:

### Fine grained time table

Today a user can open the door always at any time. But if we could have a calendar view editor, made up in exactly the same nice way as progressive web app as the [Telegram Web Interface](https://web.telegram.org/) itself, then each user could design his own set of calendar time tables and assign his followers to it

### Adjustable key lend depth

Today its set as global value in the config, how depth a key can be lend from one user to another.

If the maximal depth is reached, then a user can not lend the key anymore to somebody else. But to make this configurable per user and time table, we would need again the web based time table editor

