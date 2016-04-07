# 知识竞赛API接口说明

---

## 目录
1. [接口调用方式说明](api-call-method)

2. [REST基础概念](api_rest_)
3. 接口列表

  1. 系统认证资源
      * [创建认证码资源 url: exams/authorize/](api-detail-user_login_status)
      * [查询认证码资源 url: exams/authorize/{authid}](api-detail-user_profile_show)
  2. 令牌资源管理
      * [创建token  url：exams/token/  POST](api-detail-user_login_status)
      * [读取token url：exams/token/{token}  GET](api-detail-user_profile_show)
  3. 用户资源管理
      * [注册用户 url : exams/users/ post](api-detail-user_login_status)
      * [更新用户url : exams/users/{userName} put](api-detail-user_profile_show)