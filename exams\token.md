### 1.2令牌资源管理
#### 1、创建token  url：exams/token/  POST
---------
令牌是1个比较特殊的资源，用户每次登录请求，可认为是向认证服务请求建立token资源，故按Ｒestful原则，采用POST创建token资源，POST请求表单中包含用户登录名和登录密码等认证信息，如果认证通过，则按规则生成创建新令牌（Token）返回,其中token包含了用户的部分信息，使用加密方式。在后面的所有请求中都把这个token放在Authentication头中。
* url: exams/token/  
* 请求字段说明：

| 字段名称  |    类型   | 是否必填（Y/N）| 说明
| -------- | -------- |--------   |--------|
|method	|string|	Y|	post|
|userName |	string|	Y|	用户登录名称|
|password|	string|	Y|	用户密码|
|veri_code|	string|	Y|	填写第一步获取的ver_code参数|
|sign|	string|	Y|	签名摘要MD5(method+password+veri_code +key)|

* 返回json示例

```JavaScript
{
	"code": 0,
	"message":"创建成功",
    "rst": {
        "token ":"*****************",
		"create_time":"2014/11/11 22:00:21"
    }
   
}
```

#### 2、读取token url：exams/token/{token}  GET
---------
  “获取令牌中用户信息”服务，该服务是提供Token解析、有效性验证，并将登录用户的信息返回给请求的客户端。
* url: exams/token/{token} 
* 请求字段说明：

| 字段名称  |    类型   | 是否必填（Y/N）| 说明
| -------- | -------- |--------   |--------|
|method	|string|	Y|	get|

* 返回json示例
```javascript
{
	"code": 0,
	"message":"创建成功",
    "rst": {
        "username ":"XXXXX",
		"userid ":"XXXXX",
		"login_ip"："192.6.24.4"，
		"login_time":"2014/11/11 22:00:2"
    }
   
}
```
