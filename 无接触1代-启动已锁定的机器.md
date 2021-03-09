#### 简要描述：

- 建议调取本接口前检查设备状态是否为**锁定中**
- 锁定成功后调取本接口启动清洁程序


#### 请求URL:

- https://SERVER_URL/api/open/v1/nt1/start

#### 请求参数:

|参数名|是否必须|类型|说明|
|:----    |:---|:----- |-----   |
|openId |是  |String |OpenID   |
|time|是  |long |时间戳   |
|iotId |是  |long | 设备ID    |
|orderId |是  |String | 您系统中的订单号,确保唯一性,和锁定时相同    |
#### 请求示例:

**请求JSON:**

```
{
	"openId": "rSZWWixs2CUbf0ih",
	"time": 1613693307796,
	"iotId": 10024,
	"orderId": "ORDER12345"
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
  "msg" : "车辆停放错误"
}
```

#### 返回参数说明:

|参数名|类型|说明|
|:-----  |:-----|-----                           |
|code |int   |错误ID 该值为0时表示没有错误  |
|msg |String   |错误消息 当code不为0时此字段提示具体错误原因|
|iotStatus |String   |如果启动成功,则返回READY 如果返回其他状态说明设备未<br/>就绪或启动失败 具体状态参见下表|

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
|NOT_LOCKING|洗车机未锁定|
|ERROR    |错误|