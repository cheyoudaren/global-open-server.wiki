#### Brief description:

- It is recommended to check whether the equipment status is locked before the interface is retrieved.
- After successful lock, retrieve this interface and start cleaning program.


#### Request URL:

- https://SERVER_URL/api/open/v1/rt3/start

#### Request parameters:

|Parameter name|Required|Type|Illustration|
|:----    |:---|:----- |-----   |
|openId |Yes  |String |OpenID   |
|time|Yes  |long |Time stamp   |
|iotId |Yes  |long | Machine ID    |
|orderId |Yes  |String | The order number in your system must be unique and the same as when it is locked.    |
|obstacleMark |No |String   |Vehicle obstacle marking:<br/>三位0或1标识字符串，1代表有障碍物，0代表无障碍物<br/>第一位 车顶行李架<br/>第二位 前保险杠<br/>第三位 车后备胎架<br/>例如："100"代表车顶行李架有障碍物、"110"代表保险杠和车顶有障碍物、"000"代表无障碍    |

#### Request example:

**Request JSON:**

```
{
	"openId": "rSZWWixs2CUbf0ih",
	"time": 1613693307796,
	"iotId": 10024,
	"orderId": "ORDER12345",
        "obstacleMark": "000"
}
```

**Response JSON:**

```
{
  "code" : 0,
  "iotStatus" : "READY"
}
```

**Error example:**

```
{
  "code" : 20005,
  "msg" : "Wrong parking"
}
```

#### Return Parameter Description:

|Parameter name|Type|Illustration|
|:-----  |:-----|-----                           |
|code |int   |Error ID, a value of 0 indicates no error.  |
|msg |String   |Error message. When the code is not 0, this field prompts the specific error reason.|
|iotStatus |String   |If the startup is successful, ready is returned. If you return to another state indicating that the device is not ready or the startup fails, see the following table for specific status.|

#### Device status enumeration:

|Field|Illustration|
|:-----  |:-----      |
|READY    |Ready|
|NOT_READY    |Not ready|
|WASHING    |Washing|
|OFFLINE    |Offline|
|CMD_ERROR    |The instruction does not apply.|
|CAR_ERROR    |The car not stop well.|
|NOT_ANSWER    |No response from car washer.|
|LOCKING    |The machine is locked.|
|NOT_LOCKING|The machine is not locked.|
|ERROR    |Error|