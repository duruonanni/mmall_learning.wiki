## 前台_订单与支付模块

---

### 1.创建订单 : create.do
> desc
```
为当前用户创建订单
需要添加shippingId参数,为用户选择收货地址
自动获取购物车中商品创建订单
购物车为空时,无法创建订单
```
> url
```
http://www.duruonanni.site/order/create.do
```
>  request(post)
```
shippingId=30
```
> response
>> success 
```
{
    "status": 0,
    "data":{
    "orderNo": 1521709252589,
    "payment": 6999,
    "paymentType": 1,
    "paymentTypeDesc": "在线支付",
    "postage": 0,
    "status": 10,
    "statusDesc": "未支付",
    "paymentTime": "",
    "sendTime": "",
    "endTime": "",
    "closeTime": "",
    "createTime": "",
    "orderItemVoList":[
       {"orderNo": 1521709252589, "productId": 26, "productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机", "productImage": "241997c4-9e62-4824-b7f0-7425c3c28917.jpeg",…}
    ],
    "imageHost": "http://img.duruonanni.site/",
    "shippingId": 30,
    "receiverName": "duruo",
    "shippingVo":{
        "receiverName": "duruo", "receiverPhone": null, "receiverMobile": "1868888888", "receiverProvince": "010",…
        }
    }
}
```
>> failed
```
{
    "status": 1,
    "msg": "购物车为空"
}
```

---

### 2.查看订单详情 : detail.do
> desc
```
查看订单详情
需要传入订单号orderNo作为参数
```
> url
```
http://www.duruonanni.site/order/detail.do
```
>  request(post)
```
orderNo=1521648521973
```
> response
>> success 
```
{
    "status": 0,
    "data":{
        "orderNo": 1521687700951,
        "payment": 6999,
        "paymentType": 1,
        "paymentTypeDesc": "在线支付",
        "postage": 0,
        "status": 40,
        "statusDesc": "已发货",
        "paymentTime": "2018-03-22 11:03:05",
        "sendTime": "2018-03-22 11:04:36",
        "endTime": "",
        "closeTime": "",
        "createTime": "2018-03-22 11:01:40",
        "orderItemVoList":[
        {"orderNo": 1521687700951, "productId": 26, "productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机", "productImage": "241997c4-9e62-4824-b7f0-7425c3c28917.jpeg",…}
        ],
        "imageHost": "http://img.duruonanni.site/",
        "shippingId": 30,
        "receiverName": "duruo",
        "shippingVo":{"receiverName": "duruo", "receiverPhone": null, "receiverMobile": "1868888888", "receiverProvince": "010",…}
    }
}
```
>> failed
```
{
    "status": 1,
    "msg": "没有找到订单"
}
```

---

### 3.查看当前用户的所有订单 : list.do
> desc
```
查看当前用户的所有订单
```
> url
```
http://www.duruonanni.site/order/list.do
```
>  request(post)
```
null
```
> response
>> success 
```
{
    "status": 0,
    "data":{
        "pageNum": 1,
        "pageSize": 10,
        "size": 4,
        "orderBy": null,
        "startRow": 1,
        "endRow": 4,
        "total": 4,
        "pages": 1,
        "list":[{"orderNo": 1521709252589, "payment": 6999, "paymentType": 1, "paymentTypeDesc": "在线支付",…],
        "firstPage": 1,
        "prePage": 0,
        "nextPage": 0,
        "lastPage": 1,
        "isFirstPage": true,
        "isLastPage": true,
        "hasPreviousPage": false,
        "hasNextPage": false,
        "navigatePages": 8,
        "navigatepageNums":[
            1
        ]
    }
}
```
>> failed
```
null
```

---

### 4.将选中订单设置为取消状态 : cancel.do
> desc
```
将选中订单设置为取消状态
通过detail.do可查询到取消后的订单状态如下
    "status": 0,
    "statusDesc": "已取消"
```
> url
```
http://www.duruonanni.site/order/cancel.do
```
>  request(post)
```
orderNo=1521648521973
```
> response
>> success 
```
{
    "status": 0
}
```
>> failed
```
null
```

---

### 5.支付 : pay.do
> desc
```
支付
接入支付宝当面付接口
需要传递订单信息
点击支付后,接收并生成支付宝提供的支付二维码信息
使用手机扫描二维码完成支付
支付完成后,支付宝自动调用后台的query_order_pay_status接口
确认支付并返回支付信息
```
> url
```
http://www.duruonanni.site/order/pay.do
```
>  request(post)
```
orderNo=1521687700951
```
> response
>> success 
```
{
    "status": 0,
    "data":{
        "orderNo": "1521687700951",
        "qrUrl": "http://img.duruonanni.site/qr-1521687700951.png"
    }
}
```
>> failed
```
{
    "status": 1,
    "msg": "用户没有该订单"
}
```