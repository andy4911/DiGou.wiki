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
| userID | 用户id | int | 用户唯一标识 |
| cookie |  | string | 暂无过期 |
| nickName | 昵称 | string | 长度限制？ |

```
{
  code: 101,
  data: {
    nickname: "小猪佩奇"
  }
}
```


## 查询商品
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| productName | 商品名（部分） | string | 必填 |
| pageSize | 页长度 | int | 默认20 |
| pageIndex | 请求页号 | int | 默认0 |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-错误 |
| pageIndex | 页号 | 当前返回页号 |
| productArray | 商品集合 | array\<Product\> | Product集合 |

* Product

| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| productID | 商品id | int |  |
| productName | 商品名 | string |  |
| bID | 商家ID | int |  |
| count | 商品库存 | int |  |
| price | 价格 | string |  |
| portraitURL | 商品图片url | string |  |

```
{
  code: 101
  data: {
    pageindex: 0,
    productarray: [
                    {
                       productid: 123,
                       productname: "棒棒糖",
                       price: "2.4",
                       bid: 13232,
                       count: 100,
                       portraitURL: "http://www.sds/p"
                    }, 
                    {
                       productid: 13,
                       productname: "甜甜圈",
                       price: "5.5",
                       bid: 1232,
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
| code | 状态码 | int | 101-成功、102-错误 |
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
| code | 状态码 | int | 101-成功、102-错误 |
| pageIndex | 页号 | 当前返回页号 |
| bName | 商家名 | string |   |
| portraitURL | 商家图片url | string |  |
| productArray | 商家商品集合 | array\<Product\> | Product集合 |

```
{
  code: 101
  data: {
    pageindex: 0,
    bname: "Apple", 
    portraitURL: "https://www.adsa.com/picture",
    productArray: [
              {
                productID: 12433,
                productName: "macBook pro"
                price: 13000, 
                bid: 1232,
                count: 90,
                portraitURL: "https://www.asda.com/picture"
              }, 
              {
                productID: 3433,
                productName: "macBook air"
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
| userID | 账户ID | int | 必填 |
| productID | 商品id | int | 必填 |
### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-已加入购物车、103-购物车已满、104-网络错误|

```
{
  code: 101,
}
```


## 查看购物车
### Param
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| userID | 用户id | 必填 |
| pageSize | 页长度 | int | 默认20 |
| pageIndex | 请求页号 | int | 默认0 |

### Response
| 参数 | 说明 | 类型 | 注 |
| :-----: | :-----: | :----: | :----: | 
| code | 状态码 | int | 101-成功、102-错误 |
| pageIndex | 页号 | 当前返回页号 |
| productArray | 购物车内商品集合 | array\<Product\> | Product集合 |

```
{
  code: 101
  data: {
    pageindex: 0,
    bname: "Apple", 
    portraitURL: "https://www.adsa.com/picture",
    productArray: [
              {
                productID: 12433,
                productName: "macBook pro"
                price: 13000, 
                bid: 1232,
                count: 90,
                portraitURL: "https://www.asda.com/picture"
              }, 
              {
                productID: 3433,
                productName: "macBook air"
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