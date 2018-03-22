## 后台_订单与支付模块


---

### 1.查询所有订单 : list.do
> desc
```
查询所有存在的订单
不只是当前用户的订单
```
> url
```
http://www.duruonanni.site/manage/order/list.do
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
        "size": 10,
        "orderBy": null,
        "startRow": 1,
        "endRow": 10,
        "total": 21,
        "pages": 3,
        "list":[
            {"orderNo": 1521710732180, "payment": 13998, "paymentType": 1, "paymentTypeDesc": "在线支付",…
            ],
        "firstPage": 1,
        "prePage": 0,
        "nextPage": 2,
        "lastPage": 3,
        "isFirstPage": true,
        "isLastPage": false,
        "hasPreviousPage": false,
        "hasNextPage": true,
        "navigatePages": 8,
        "navigatepageNums":[
            1,
            2,
            3
        ]
    }
}
```
>> failed
```
null
```

---

### 2.查询订单明细 : detail.do
> desc
```
通过订单编号,可以查询任意数据的订单明细
传入订单编号错误时返回失败信息
```
> url
```
http://www.duruonanni.site/manage/order/detail.do
```
>  request(post)
```
orderNo=1521258935914
```
> response
>> success 
```
{
    "status": 0,
    "data":{
        "orderNo": 1521710732180,
        "payment": 13998,
        "paymentType": 1,
        "paymentTypeDesc": "在线支付",
        "postage": 0,
        "status": 20,
        "statusDesc": "已付款",
        "paymentTime": "2018-03-22 17:26:53",
        "sendTime": "",
        "endTime": "",
        "closeTime": "",
        "createTime": "2018-03-22 17:25:32",
        "orderItemVoList":[
            {"orderNo": 1521710732180, "productId": 26, "productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机", "productImage": "241997c4-9e62-4824-b7f0-7425c3c28917.jpeg",…}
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
    "msg": "订单不存在"
}
```

---

### 3.发货 : send_goods.do
> desc
```
发货
对状态为已付款的订单执行此接口,将订单状态转为已发货
订单状态不是已付款的商品,强制发货报错,并返回具体失败信息
```
> url
```
http://www.duruonanni.site/manage/order/send_goods.do
```
>  request(post)
```

```
> response
>> success 
```
{
    "status": 0,
    "data": "发货成功"
}
```
>> failed 1
```
{
    "status": 1,
    "msg": "订单已发货,请勿重复提交"
}
```
>> failed 2
```
{
    "status": 1,
    "msg": "订单未付款,无法发货"
}
```
>> failed 3
```
{
    "status": 1,
    "msg": "订单已取消,请重新提交订单"
}
```