# API文档
## login
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| username | 账户名 | string | 必填 |
| password | 账户密码 | string | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-账户名错误、103-密码错误、104-账户已登录 |
| userid | 用户id | int | 用户唯一标识 |
| cookie |  | string | 暂无过期 |
| nickname | 昵称 | string | 长度限制？ |

```
{
  code: 101
  data: {
    nickname: "小猪佩奇"
  }
}
```