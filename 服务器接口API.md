## 请求接口
  * 登录接口
  * 数据接口

暂时的域名前缀是`http://120.25.157.254:8080/alipay`

### 1.登录接口
#### 1.1 用户cookie登录接口
 * url: /login/loginByCookie.do
 * 请求参数：
 
| 参数 | 说明
| ---- |---- |
| username | 登录用户名
| cookies | 授信的cookie值，[ { "domain":".alipay.com", "value":"cookie value" } ]



  * 返回内容:
```
{
    "code": 11,
    "msg": "服务器正在登录中",
    "sessionId": "701cc3035d1c47cd8d683524f69209b8"
}
```
 * 返回参数说明
   
| 参数 | 说明|值说明
| ---- 
| sessionId | 服务器分配，客服端下次登录带入
| code | 登录返回的状态码|1：登录成功；2：采集完成；3：数据解析完成（结束点）；11：服务器正在请求；12：短线验证码下放；13：下放图片验证码；负值：出现异常退出本次登录
| msg | 消息内容

#### 1.2 获取验证码接口
当返回code为13时，客户端去请求验证码
 * url: /login/verifyImg.do
 * 请求参数：
 
| 参数 | 说明
| ---- |---- |
| sessionId | login.do接口服务器返回的sesssionId

  * 返回内容:
  图片字节，客户端进行显示
  
#### 1.3 查询登录结果，轮训接口
当返回code为11时，客户端请求该接口，查询登录结果
 * url: /login/query.do
 * 请求参数：
 
| 参数 | 说明
| ---- |---- |
| sessionId | login.do接口服务器返回的sesssionId

  * 返回内容:
  返回结果和login/login.do`一致`，按相同的方式处理
  

### 2.数据接口
#### 2.1 账户数据接口
   * url: /data/account.do
   * 请求参数：

| 参数 | 说明
| ---- |---- |
| username | username登录用户名

  * 返回内容:（注：data中数据返回都有可能为 null，表示未解析成功）

```
  {
	"code": 1,//1正常，负数表示异常
	"msg": "获取成功"，
	"data": {
		"alipayAccount": "134*@qq.com", //支付宝账户名
		"amount": 138,//支付宝余额
		"authState": 1, //认证状态  1已认证，0未认证
		"email": "13*@qq.com",//邮箱名称
		"fullName": "李四",//真实姓名
		"loginAccount": "****", //登录账户名
		"mobile": "137****0834",//手机号码，支付宝上都会打上星号
		"registerTime": "2009-10-05 00:00:00",//支付宝注册时间
		"yebAmount": 157.89 //余额宝金额
	}
}
```

#### 2.2 记录数据接口
  * url: /data/record.do
  * 请求参数：

| 参数 | 说明
| ---- |---- |
| username | username登录用户名


  * 返回内容:（注：data中数据返回都有可能为 null，表示未解析成功）

```
 {
	"code": 1,//1正常，负数表示异常
	"msg": "获取成功",
	"data": [
		{
			"balance": 0.01,
			"dataAccountId": 6,
			"otherName": "天弘基金管理有限公司",
			"receiptAddress": null,
			"receiptContact": null,
			"receiptName": null,
			"tradeName": "余额宝-2015.12.31-收益发放",
			"tradeNo": "20160101278632584651",
			"tradeStatus": "交易成功",
			"tradeTime": "2016-01-01 03:39:00"
		},
		{
			"balance": -89,
			"dataAccountId": 6,
			"otherName": "小米官方旗舰店",
			"receiptAddress": "广东省 深圳市 南山区 科技园科技南十二路2号金蝶大厦B座9楼随手网",
			"receiptContact": "13728670834",
			"receiptName": "张三",
			"tradeName": "小米官方旗舰店 小米智能运动蓝牙手环防水智能睡眠计步器适配IOS",
			"tradeNo": "2015030821001001650263859641",
			"tradeStatus": "交易成功",
			"tradeTime": "2015-03-08 16:19:00"
		},
		{
			"balance": 10,
			"dataAccountId": 6,
			"otherName": "李四",
			"receiptAddress": null,
			"receiptContact": null,
			"receiptName": null,
			"tradeName": "饭钱",
			"tradeNo": "20150309000040011100510069288038",
			"tradeStatus": "交易成功",
			"tradeTime": "2015-03-09 20:36:00"
		}
	]
}
```

#### 2.3 收货地址接口
   * url: /data/address.do
   * 请求参数：

| 参数 | 说明
| ---- |---- |
| username | username登录用户名

  * 返回内容:（注：data中数据返回都有可能为 null，表示未解析成功）


```
{
	"code": 1,
	"msg": "获取成功"，
	"data": [
		{
			"zipCode": "518101",
			"contact": "137****34",
			"receiptName": "张三",
			"address": "广东省 深圳市 宝安区 宝安西乡***"
		},
		{
			"zipCode": "518052",
			"contact": "137***834",
			"receiptName": "李四",
			"address": "广东省 深圳市 南山区 广东省 深圳市 南山区****"
		}
	]
}
```

