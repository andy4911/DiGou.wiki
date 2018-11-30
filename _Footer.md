**卖家注册界面接口**_### ### ## # _
***

注册个人信息：  
    接口传入：卖家姓名、电话、邮箱（seller _usrname、seller _telephone、seller _email）
        （卖家信息类接收）
        （个人信息需要在后台产生唯一识别ID）
    接口返回：卖家信息确认成功、失败、系统异常（successful、fail、error）


注册店铺信息（店铺对管理员）：（店铺注册需要经过管理员同意）
    接口传入：卖家店铺地址、名称（shop_address、shop_name） 
	（店铺信息类接收）
         (店铺需要在后台产生唯一识别ID)
    接口返回：卖家等待审核信号、系统异常（wait、error）

注册店铺信息（管理员对店铺）：
    接口传入：
             卖家ID （seller_ID)
             信息审核通过、不通过（pass、refuse）
    接口返回：系统异常（error）
		

**卖家个人信息界面接口**
个人信息修改接口（店铺对管理员）：（默认不能修改身份证信息、管理员不管理信息修改）
    接口传入：
	     卖家ID （seller_ID)
             卖家电话、邮箱、店铺地址（seller _telephone、seller _email、shop_address）
    接口返回：修改成功、修改异常（successful、error）

卖家订单详情接口：
    接口传入：
             卖家ID （seller_ID)
             查看订单信号（seller_search）
	     （先将数据放入订单缓冲区）
    接口返回：订单类缓冲区


**卖家订单查询界面接口**
订单搜索接口：
     接口传入：
	     卖家ID （seller_ID)
             搜索目标（search_target）
	    （先将数据放入订单缓冲区）
     接口返回：订单类缓冲区


订单收入计算接口：
     接口传入：
             卖家ID （seller_ID)
             计算请求（today_income、week_income、month_income、year_income）
	    （查询指定订单，并放入缓冲区）
     接口返回：double型数据

**卖家店铺界面接口**
店铺货品显示接口：
     接口传入：
             卖家ID （seller_ID)
             货品显示请求、卖家ID（goods_request、seller_ID）
	    （将货品全部装入缓冲区）
     接口返回：货品类缓冲区


**卖家上架、删除、修改物品界面接口**
上架货品接口：
     接口传入：
	     卖家ID （seller_ID)
             货品图片、名称、价格、店铺名称、商品描述（goods_picture、goods_name
                                                   goods_price、shop_name、
                                                   goods_ describe）	
	     （为货品产生唯一识别ID）
     接口返回：上架成功、失败、系统异常（successful & ID、fail、error）

删除货品接口：
     接口传入：
             卖家ID （seller_ID)
             商品ID（goods_ID）
	     接口返回：删除成功、失败、系统异常（successful、fail、error）

修改货品信息接口：
     接口传入：
             卖家ID （seller_ID)
             待修改信息（wait_revise）
     接口返回：修改成功、失败、系统异常（successful、fail、error）
