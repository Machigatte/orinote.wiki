## OAuth2 API

### OAuth2 登入/绑定新用户
`GET` `/oauth2/authorization/{provider}`

没有登入且系统中没有注册 => 注册新账户

没有登入且系统已注册 => 登入

已经登入且该用户名下未绑定该provider的oauth2账号 => 绑定新账户

已经登入且该用户名下已绑定该provider的oauth2账号 => 什么都不做/返回错误

注意单Provider多账户登入的情况，避免重复绑定。

### OAuth2 解绑
`DELETE` `/oauth2/unbind/{provider}`

### 查询 OAuth2 绑定情况
`GET` `/oauth2/accounts`

#### 返回示例
```json
[
  { "provider": "github", "linked": true, "username": "string", "avatar_url": "https://github.com/avatar.png" },
  { "provider": "google", "linked": false, "username": "string", "avatar_url": "https://google.com/avatar.png" }
]
```
