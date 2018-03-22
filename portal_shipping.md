## 前台_收货地址模块

---

### 1.列出当前用户的所有收货地址 : list.do
> desc
```
列出当前用户的所有收获地址
```
> url
```
http://www.duruonanni.site/shipping/list.do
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
        "size": 1,
        "orderBy": null,
        "startRow": 1,
        "endRow": 1,
        "total": 1,
        "pages": 1,
        "list":[
        {
            "id": 30,
            "userId": 22,
            "receiverName": "duruo",
            "receiverPhone": "010",
            "receiverMobile": "1868888888",
            "receiverProvince": "北京",
            "receiverCity": "北京市",
            "receiverDistrict": null,
            "receiverAddress": "桂花坊",
            "receiverZip": "100000",
            "createTime": null,
            "updateTime": 1521646885000
        }
    ],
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

### 2.查看某个收货地址详情 : select.do
> desc
```
根据收货地址id查看某个收货地址详情
```
> url
```
http://www.duruonanni.site/shipping/select.do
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
        "id": 30,
        "userId": 22,
        "receiverName": "duruo",
        "receiverPhone": "010",
        "receiverMobile": "1868888888",
        "receiverProvince": "北京",
        "receiverCity": "北京市",
        "receiverDistrict": null,
        "receiverAddress": "桂花坊",
        "receiverZip": "100000",
        "createTime": null,
        "updateTime": 1521646885000
    }
}
```
>> failed
```
{
    "status": 1,
    "msg": "无法查询到该地址"
}
```

---

### 3.修改某个地址信息 : update.do
> desc
```
修改某个地址信息
需要修改什么信息就添加什么信息
注意必须要添加正确的shippingId才能进行修改
```
> url
```
http://www.duruonanni.site/shipping/update.do
```
>  request(post)
```
receiverProvince=
receiverMobile=
receiverProvince=
...
```
> response
>> success 
```
{
    "status": 0,
    "data": "更新地址成功"
}
```
>> failed
```
{
    "status": 1,
    "msg": "更新地址失败"
}
```

---

### 4.为当前用户添加地址信息 : add.do
> desc
```
为当前用户添加地址信息
需要添加什么信息就添加什么信息
ShippingId是自动分配的
```
> url
```
http://www.duruonanni.site/shipping/add.do
```
>  request(post)
```
receiverProvince=
receiverMobile=
receiverProvince=
```
> response
>> success 
```
{
    "status": 0,
    "msg": "新建地址成功",
    "data":{
      "shippingId": 31
    }
}
```
>> failed
```
null
```

---

### 5.删除当前用户的某个地址信息 : del.do
> desc
```
删除当前用户的某个地址信息
注意必须要添加正确的shippingId才能进行删除
```
> url
```
http://www.duruonanni.site/shipping/del.do
```
>  request(post)
```
shippingId=31
```
> response
>> success 
```
{
    "status": 0,
    "msg": "删除地址成功"
}
```
>> failed
```
{
    "status": 1,
    "msg": "删除地址失败"
}
```