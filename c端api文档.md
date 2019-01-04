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
| address | 地址 | string | 必填 |
| nickname | 昵称 | string | 必填 |
| portraitURL | 账户头像 | string | nullable |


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
| address | 地址 | string |  |
| portraitURL | 头像url | string |  |

```
{
    "code": 101,
    "data": {
        "address": "",
        "portraitURL": null,
        "nickname": "",
        "userID": 3,
        "username": "qwer"
    }
}
```

## 查看个人信息
### api
api/c/myInfo
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | 用户ID | int | 必填 |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、103-用户名不存在 |
| address | 地址 | int | nullable |
| nickname | 昵称 | string | nullable |
| portraitURL | 用户头像url | string | nullable |
| username | 电话号（用户名） | string |  |

```
{
    "code": 101,
    "data": {
        "address": "XiDian University",
        "portraitURL": null,
        "nickname": "Pony",
        "username": "18482938294"
    }
}
```

## 修改个人信息
### api
api/c/alterUserInfo
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| userID | 用户ID | int | nullable |
| address | 地址 | int | nullable |
| nickname | 昵称 | string | nullable |
| portraitURL | 用户头像url | string | nullable |
| tel | 电话号（用户名） | string | nullable |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-用户不存在、103-用户名重复 |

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


## 加入购物车
### api
api/c/addToCart
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | 账户ID | int | 必填 |
| pID | 商品id | int | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-不能重复加入、103-cookie验证失败、105-数据库错误|

```
{
  code: 101,
}
```


## 查看购物车
### api
api/c/lookupCart
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | 用户id | 必填 |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-错误、103-cookie验证失败 |
| pArray | 购物车内商品集合 | array\<Product\> | Product集合，详情看查询商品接口 |

```
{
  code: 101
  data: {
    pageindex: 0,
    bname: "Apple", 
    portraitURL: "https://www.adsa.com/picture",
    pArray: [
               {...}, 
                ...
            ]
  }
}
```

## 取消购物车
### api
api/c/removeFromCart
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | C端用户ID | int | 必填 |
| pID | 商品ID | int | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功 |

## 下单
### api
api/c/makeOrder
### 开发进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | C端用户ID | int | 必填 |
| pID | 商品ID | int | 必填 |
| amount | 购买数量 | int | 默认1 |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-商品不存在、105-商品库存不足、106-数据库错误 |
| orderID | 订单ID | int | 订单唯一标识 |

```
{
  code: 101,
  data: {
    order: 1
  }
}
```

## 我的订单
### api
api/c/lookupOrders
### 开发进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | c端用户ID | int | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功  |
| orderArr | 订单ID | int | 订单唯一标识 |

* Order

| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| orderID | 订单ID | int | |
|   cID    |  用户ID   |  int   |   |
|   pID   |  商品ID   |   int   |    |
| createTime | 下单时间时间戳 | int | 13位 |
| orderPrice | 成交价格 | float |   |
| amount | 购买数量 | int |   |
| product |  商品  | Product |  详情见查询商品接口  |

```
{
  code: 101
  data: {
    pageindex: 0,
    cid: 23233211, 
    orderarray: [
              {
                orderID: 124390903,
                createTime: 1300037372, 
                status: 101,
                orderPrice: 123, 
                amount: 23,
                product: {
                           pID,
                           pName, 
                           ...
                         } 
              }, 
              ...
            ]
  }
}
```

## 查询近期订单
### api
api/c/ordersWithin
### 开发进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | c端用户ID | int | 必填 |
| type | 查询时间限制 | int | 1-最近一年的订单，2-这个月的，3-今天的，4-这周的 |
### Response
```
{
    "code": 101,
    "data": {
        "orderArr": [
            {
                "amount": 1,
                "product": {
                    "pID": 3,
                    "pName": "iphoneX",
                    "sID": 1,
                    "shopName": "Appleo",
                    "description": "The iPhone is a line of Internet and multimedia-enabled smartphones marketed by Apple. The first iPhone was unveiled by former Apple CEO Steve Jobs on January 9, 2007,[1] and released on June 29, 2007. ",
                    "num": 987,
                    "price": 6700,
                    "portraitURL": "http://5b0988e595225.cdn.sohucs.com/images/20180212/130724c50ac74274a7dd2e8da4b9dc2b.jpeg",
                    "createTime": 0,
                    "isFinish": 0,
                    "number": 1,
                    "orderID": 0
                },
                "orderID": 100,
                "createTime": 1546607563093,
                "pID": 3,
                "orderPrice": 6700,
                "cID": 1
            }
        ]
    }
}
```

## 确认收货
### api
api/c/confirmOrder
### 开发进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| orderID | 订单ID | int | 必填 |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功 |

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

## 收藏
### api
api/c/addFavourite
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | C端用户ID | int | 必填 |
| pID | 商品ID | int | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功  |

## 查看收藏
### api
api/c/myFavourite
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | C端用户ID | int | 必填 |
### Response
```
{
    "code": 101,
    "data": {
        "favourites": [
            {
                "cID": 0,
                "pID": 2,
                "createTime": 0,
                "product": {
                    "pID": 2,
                    "pName": "iphone6",
                    "sID": 1,
                    "shopName": "Apple",
                    "description": "The iPhone is a line of Internet and multimedia-enabled smartphones marketed by Apple. The first iPhone was unveiled by former Apple CEO Steve Jobs on January 9, 2007,[1] and released on June 29, 2007. ",
                    "num": 322,
                    "price": 4320,
                    "portraitURL": "https://gss2.bdstatic.com/9fo3dSag_xI4khGkpoWK1HF6hhy/baike/w%3D268%3Bg%3D0/sign=c55d2bc80d082838680ddb1280a2ce3c/8cb1cb13495409233f76e3a99858d109b2de49ce.jpg"
                }
            }
        ]
    }
}
```

## 取消收藏
### api
api/c/unfavourite
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | C端用户ID | int | 必填 |
| pID | 商品ID | int | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功  |

## 退款
### api
api/c/refund
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| orderID | 订单id | int | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功  |

## 添加评论
### api
api/c/comment
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| orderID | 订单id | int | 必填 |
| message | 评论 | String | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功  |

## 查看某商品评论
### api
api/c/lookupComments
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| pID |  | int | 必填 |
### Response
```
{
    "code": 101,
    "data": {
        "comments": [
            {
                "createTime": 1237373737465,
                "nickname": "hsm",
                "message": "666"
            },
            {
                "createTime": 0,
                "nickname": "hsm",
                "message": "nice nice nice nice nice nice nice nice nice nice nice nice nice nice nice nice nice nice nice nice nice nice"
            }
        ]
    }
}
```


## 收藏商铺
### api
api/c/addFavouriteShop
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | 用户ID | int | 必填 |
| sID | SellerID | int | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功  |

## 取消商铺收藏
### api
api/c/unfavouriteShop
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | 用户ID | int | 必填 |
| sID | SellerID | int | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功  |


## 查看商铺收藏
### api
api/c/myFavouriteShop
### 进度
已完成
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| cID | 用户ID | int | 必填 |
### Response
```
{
    "code": 101,
    "data": {
        "favourites": [
            {
                "id": 1,
                "isPass": 1,
                "isBlack": 0,
                "num": 0,
                "url": "http://5b0988e595225.cdn.sohucs.com/q_70,c_zoom,w_640/images/20180626/846a8ea57d4e45a6a256b89ff8ddba07.jpeg",
                "telephone": "18392128606",
                "shopName": "Appleo",
                "nickname": "Apple",
                "description": "Apple Inc., (NASDAQ: AAPL) formerly Apple Computer Inc., is an American multinational corporation which designs and manufactures consumer electronics and software products. ",
                "major": "electronic product",
                "password": "123456"
            }
        ]
    }
}
```