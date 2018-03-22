## 前台_购物车接口

### 1.查看当前用户的所有购物车 : list.do
> desc
```
查看当前用户的所有购物车
购物车查询为空说明没有商品,不是异常现象,不需要警报
```
> url
```
http://www.duruonanni.site/cart/list.do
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
    "cartProductVoList":[
      {"id": 130, "userId": 22, "productId": 26, "quantity": 1, "productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机",…}
    ],
    "cartTotalPrice": 6999,
    "allChecked": true,
    "imageHost": "http://img.duruonanni.site/"
    }
}
```
>> failed
```
null
```

---

### 2.为购物车添加商品 : add.do
> desc
```
为购物车添加商品
需要
商品的productId
商品的数量count
```
> url
```
http://www.duruonanni.site/cart/add.do
```
>  request(post)
```
productId=26
count=1
```
> response
>> success 
```
{
    "status": 0,
    "data":{
    "cartProductVoList":[
       {"id": 130, "userId": 22, "productId": 26, "quantity": 1, "productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机",…}
    ],
    "cartTotalPrice": 6999,
    "allChecked": true,
    "imageHost": "http://img.duruonanni.site/"
    }
}
```
>> failed
```
null
```

---

### 3.查看当前购物车中的商品总量 : get_cart_product_count.do
> desc
```
查看当前购物车中的商品总量
```
> url
```
http://www.duruonanni.site/cart/get_cart_product_count.do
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
    "data": 1
}
```
>> failed
```
null
```

---

### 4.修改购物车中商品数量 : update.do
> desc
```
修改购物车中商品数量
```
> url
```
http://www.duruonanni.site/cart/update.do
```
>  request(post)
```
productId=26
count=2
```
> response
>> success 
```
{
    "status": 0,
    "data":{
    "cartProductVoList":[
       {"id": 130, "userId": 22, "productId": 26, "quantity": 2, "productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机",…}
    ],
    "cartTotalPrice": 13998,
    "allChecked": true,
    "imageHost": "http://img.duruonanni.site/"
    }
}
```
>> failed
```
null
```

---

### 5.选中某个商品 : select.do
> desc
```
选中某个商品
后台会将商品的productChecked参数设置为1(选中)
```
> url
```
http://www.duruonanni.site/cart/select.do
```
>  request(post)
```
productId=26
```
> response
>> success 
```
{
    "status": 0,
    "data":{
    "cartProductVoList":[
       {"id": 130, "userId": 22, "productId": 26, "quantity": 2, "productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机",…}
    ],
    "cartTotalPrice": 13998,
    "allChecked": true,
    "imageHost": "http://img.duruonanni.site/"
    }
}
```
>> failed
```
null
```

---

### 6.取消选中某个商品 : un_select.do
> desc
```
取消选中某个商品
后台会将商品的productChecked参数设置为0(未选中)
```
> url
```
http://www.duruonanni.site/cart/select.do
```
>  request(post)
```
productId=26
```
> response
>> success 
```
{
    "status": 0,
    "data":{
    "cartProductVoList":[
        {"id": 127, "userId": 22, "productId": 26, "quantity": 1, "productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机",…}
    ],
    "cartTotalPrice": 0,
    "allChecked": false,
    "imageHost": "http://img.duruonanni.site/"
    }
}
```
>> failed
```
null
```

---

### 7.选中全部商品 : select_all.do
> desc
```
选中购物车中的所有商品
后台会将商品的productChecked参数设置为1(选中)
```
> url
```
http://www.duruonanni.site/cart/select_all.do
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
    "cartProductVoList":[
       {"id": 130, "userId": 22, "productId": 26, "quantity": 2, "productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机",…}
    ],
    "cartTotalPrice": 13998,
    "allChecked": true,
    "imageHost": "http://img.duruonanni.site/"
    }
}
```
>> failed
```
null
```

---

### 8.取消选中所有商品 : un_select_all.do
> desc
```
取消选中购物车中的所有商品
后台会将商品的productChecked参数设置为0(未选中)
```
> url
```
http://www.duruonanni.site/cart/un_select_all.do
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
    "cartProductVoList":[
        {"id": 127, "userId": 22, "productId": 26, "quantity": 1, "productName": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机",…}
    ],
    "cartTotalPrice": 0,
    "allChecked": false,
    "imageHost": "http://img.duruonanni.site/"
    }
}
```
>> failed
```
null
```

---

### 9.选中某个商品 : delete.do
> desc
```
根据商品id删除购物车中的某个商品
```
> url
```
http://www.duruonanni.site/cart/delete.do
```
>  request(post)
```
productId=26
```
> response
>> success 
```
{
    "status": 0,
    "data":{
        "cartProductVoList": null,
        "cartTotalPrice": null,
        "allChecked": null,
        "imageHost": null
    }
}
```
>> failed
```
null
```