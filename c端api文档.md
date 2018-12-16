# c端API文档

## 注册
### api
api/c/logup
### 开发进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| username | 账户名 | string | 必填 |
| password | 账户密码 | string | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-用户名已存在、105-用户名密码格式错误、106-数据库错误 |
| userID | 用户id | int | 用户唯一标识 |
| cookie |  | string | 暂无过期 |

```
{
  code: 101,
  data: {
    userID: 1,
  }
}
```

## 登录
### api
api/c/login
### 开发进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| username | 账户名 | string | 必填 |
| password | 账户密码 | string | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-账户名错误、103-密码错误、104-账户已登录、105-用户名密码格式错误 |
| userID | 用户id | int | 用户唯一标识 |
| cookie |  | string | 暂无过期 |
| nickName | 昵称 | string |  |
| portraitURL | 头像url | string |  |

```
{
  code: 101,
  data: {
    userID: 1,
    nickname: "lalala"
    portraitURL: "http://ssss.com"
  }
}
```

## 完善个人信息
### api
api/c/completeUserInfo
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| userID | 用户ID | int | 必填 |
| nickname | 昵称 | string | 选填 |
| portraitURL | 用户头像url | string | 选填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-用户不存在 |

```
{
  code: 101
}
```

## 查询商品
### api
api/c/searchproducts
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| pName | 商品名（部分） | string | 空值为搜索全部商家 |
| pageSize | 页长度 | int | 默认20 |
| pageIndex | 请求页号 | int | 从0开始，默认0 |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-错误、103-cookie验证失败 |
| pageIndex | 页号 | 当前返回页号 |
| pArray | 商品集合 | array\<Product\> | Product集合 |

* Product

| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| pID | 商品id | int |  |
| pName | 商品名 | string |  |
| sID | 商铺ID | int |  |
| sName | 商铺名 | string |  |
| description | 商品描述 | string |  |
| count | 商品库存 | int |  |
| price | 价格 | float | 两位小数 |
| portraitURL | 商品图片url | string |  |

```
{
  code: 101
  data: {
    pageindex: 0,
    parray: [
                    {
                       pid: 123,
                       pname: "棒棒糖",
                       price: 2.42,
                       sID: 13232,
                       sName: "一号店",
                       description: "这是一个棒棒糖".
                       count: 100,
                       portraitURL: "http://www.sds/p"
                    }, 
                    {
                       pid: 13,
                       pname: "甜甜圈",
                       price: 5.50,
                       sID: 1232,
                       sName: "二号店"
                       description: "ajdhsajkdhsa".
                       count: 90,
                       portraitURL: "http://www.sds/p"
                    }, 
                    ...
                  ]
  }
}
```

## 查询商家
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| bName | 商家名(部分) | 必填 |
| pageSize | 页长度 | int | 默认20 |
| pageIndex | 请求页号 | int | 默认0 |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-错误、103-cookie验证失败 |
| pageIndex | 页号 | 当前返回页号 |
| bArray | 商品集合 | array\<Business\> | Business集合 |

* Business

| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| bID | 商家id | int |  |
| bName | 商家名 | string |  |
| portraitURL | 商家图片url | string |  |

```
{
  code: 101
  data: {
    pageindex: 0,
    barray: [
              {
                bid: 12433,
                bName: "老四川",
                portraitURL: "http://www.sds/p"
              }, 
              {
                bid: 3455,
                bName: "小四川",
                portraitURL: "http://www.sds/p"
              }, 
              ...
            ]
  }
}
```


## 商家详情
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| bID | 商家id | 必填 |
| pageSize | 页长度 | int | 默认20 |
| pageIndex | 请求页号 | int | 默认0 |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-错误、103-cookie验证失败 |
| pageIndex | 页号 | 当前返回页号 |
| bName | 商家名 | string |   |
| portraitURL | 商家图片url | string |  |
| pArray | 商家商品集合 | array\<Product\> | Product集合 |

```
{
  code: 101
  data: {
    pageindex: 0,
    bname: "Apple", 
    portraitURL: "https://www.adsa.com/picture",
    pArray: [
              {
                pID: 12433,
                pName: "macBook pro"
                price: 13000, 
                bid: 1232,
                count: 90,
                portraitURL: "https://www.asda.com/picture"
              }, 
              {
                pID: 3433,
                pName: "macBook air"
                price: 12000,    
                bid: 1232,
                count: 90,
                portraitURL: "https://www.asda.com/picture"
              }, 
              ...
            ]
  }
}
```


## 加入购物车
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | 账户ID | int | 必填 |
| pID | 商品id | int | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-已加入购物车、103-cookie验证失败、104-购物车已满、105-网络错误|

```
{
  code: 101,
}
```


## 查看购物车
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | 用户id | 必填 |
| pageSize | 页长度 | int | 默认20 |
| pageIndex | 请求页号 | int | 默认0 |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-错误、103-cookie验证失败 |
| pageIndex | 页号 | 当前返回页号 |
| pArray | 购物车内商品集合 | array\<Product\> | Product集合 |

```
{
  code: 101
  data: {
    pageindex: 0,
    bname: "Apple", 
    portraitURL: "https://www.adsa.com/picture",
    pArray: [
              {
                pID: 12433,
                pName: "macBook pro"
                price: 13000, 
                bid: 1232,
                count: 90,
                portraitURL: "https://www.asda.com/picture"
              }, 
              {
                pID: 3433,
                pName: "macBook air"
                price: 12000, 
                bid: 1232,
                count: 90,
                portraitURL: "https://www.asda.com/picture"
              }, 
              ...
            ]
  }
}
```


## 下单
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | 用户id | int | 必填 |
| pID | 购买商品id | int | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-无库存、103-cookie验证失败 |
| orderID | 订单id | int |  |

```
{
  code: 101,
  data: {
    orderid: 123213
  }
}
```



## 查询我的订单
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | 用户id | 必填 |
| pageSize | 页长度 | int | 默认20 |
| pageIndex | 请求页号 | int | 默认0 |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-错误 |
| pageIndex | 页号 | 当前返回页号 |
| orderArray | 商家商品集合 | array\<Order\> | Order集合 |

* Order

| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| orderID | 订单ID | int | |
| bID | 商家ID | int | |
| timeStamp | 下单时间时间戳 | int | 10位、精确到秒 |
| status | 订单状态 | int | 201-未支付、201-服务中、203-已完成、103-cookie验证失败 |

```
{
  code: 101
  data: {
    pageindex: 0,
    cid: 23233211, 
    orderarray: [
              {
                orderID: 124390903,
                pName: "微软"
                timestamp: 1300037372, 
                status: 201,
              }, 
              {
                orderID: 237328378,
                pName: "谷歌"
                timestamp: 134337372, 
                status: 201,
              },
              ...
            ]
  }
}
```