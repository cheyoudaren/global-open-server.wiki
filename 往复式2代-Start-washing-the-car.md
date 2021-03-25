#### Brief description:

- Check the parking status before calling this interface. Only when the vehicle is ready to park can the car be washed.


#### Request URL:

- https://SERVER_URL/api/open/v1/rt2/start

#### Request parameters:

|Parameter name|Required|Type|Illustration|
|:----    |:---|:----- |-----   |
|openId |Yes  |String |OpenID   |
|time|Yes  |long |Time stamp   |
|iotId |Yes  |long | Machine ID    |
|mark|Yes  |int| Scheme mark,Currently support 1,2,3    |
|orderId |Yes  |String | The order number in your system must be unique.    |
|obstacleMark |No  |String | 车辆障碍物标记：<br/>三位0或1标识字符串，1代表有障碍物，0代表无障碍物，第一位 前保险杠<br/>第二位 车顶行李架<br/>第三位 车后备胎架<br/>例如："100"代表保险杠有障碍物、"110"代表保险杠和车顶有障碍物、"000"代表无障碍    |

#### 请求示例:

**请求JSON:**

```
{
	"openId": "rSZWWixs2CUbf0ih",
	"time": 1613693307796,
	"iotId": 10024,
	"mark": 1,
	"orderId": "ORDER12345",
        "obstacleMark": "010"
}
```

**返回JSON:**

```
{
  "code" : 0,
  "iotStatus" : "READY"
}
```

**错误示例:**

```
{
  "code" : 20005,
  "msg" : "设备ID不存在"
}
```

#### 返回参数说明:

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|code |int   |错误ID 该值为0时表示没有错误  |
|msg |String   |错误消息 当code不为0时此字段提示具体错误原因|
|iotStatus |String   |如果操作成功,则返回READY 如果返回其他状态说明设备未<br/>就绪或操作失败 具体状态参见下表|

#### 设备状态枚举:

|字段|说明|
|:-----  |:-----      |
|READY    |准备就绪|
|NOT_READY    |未就绪|
|WASHING    |洗车中|
|OFFLINE    |离线|
|CMD_ERROR    |命令不适用|
|CAR_ERROR    |车没有停好|
|NOT_ANSWER    |洗车机无响应|
|LOCKING    |机器已经锁定|
|ERROR    |错误|