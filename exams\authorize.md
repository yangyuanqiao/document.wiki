### 1、系统认证资源
-------------
#### 1.1 创建认证码资源 url: exams/authorize/
由服务器生成的一个6位随机数、服务器时间、在客户端第一次请求页面时将其发回客户端，作为用户登录的临时验证资源。
* **url: exams/authorize/**
* **请求字段参数说明：**

| 字段名称  |    类型   | 是否必填（Y/N）| 说明
| -------- | -------- |--------   |--------|
| method   | string   |   Y       | 请求方式 POST| 
|client_id |	string |	Y  |	分配的客户id，用于识别客户 |
|sign	|string|	Y |MD5(method+client_id+key); key为双方约定好的密钥串。|

说明：veri_code的有效时间控制在三分钟内。
* 3, 返回json示例
```javascript
{
	"code": 0,
	"message":"获取认证码成功",
    "rst": {
		"auth_id":"1111",
        "veri_code":"100111",
		"create_time"：“2015/11/11 10:11:11”
    }
}
```
#### 1.2 查询认证码资源 url: exams/authorize/{authid}
-----------------
在客户端请求发送提供验证码信息，通过服务端校验之后再进行登录token创建。
* 1、url: exams/authorize/{autoid}
* 2、请求字段参数说明：
* 3, 返回json示例

```JavaScript
{
	"code": 0,
	"message":"验证码校验成功",
    "rst": {
		" veri_code":"100111"，
		"client_id":"1111111",
		"create_time":"2015/11/11 10:11:11"
    }
}
```