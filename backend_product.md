## 后台_产品接口

---

### 1.查询所有商品 : list.do
> desc
```
查询数据库中的所有商品
```
> url
```
http://www.duruonanni.site/manage/product/list.do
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
        "list":[
            {"id": 26, "categoryId": 100002, "name": "Apple iPhone 7 Plus (A1661) 128G 玫瑰金色 移动联通电信4G手机", "price": 6999,…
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

### 2.设置商品状态 : set_sale_status.do
> desc
```
设置商品的上架下架销毁状态
```
> url
```
http://www.duruonanni.site/manage/product/set_sale_status.do
```
>  request(post)
```

```
> response
>> success 
```
{
    "status": 0,
    "msg": "修改产品状态成功"
}
```
>> failed
```
{
"status": 0,
"msg": "修改产品状态失败"
}
```

--- 

### 3.新增商品 : save.do
> desc
```
新增商品
需要添加商品的各种信息
```
> url
```
http://www.duruonanni.site/manage/product/save.do
```
>  request(post)
```
categoryId=100002
name=Thinkad X230T
subTitile= ...
```
> response
>> success 
```
{
    "status": 0,
    "msg": "新增产品成功"
}
```
>> failed
```
{
    "status": 1,
    "msg": "新增或更新产品失败"
}
```

---

### 4.添加商品主图 : upload.do
- 测试接口见测试主页:
    - http://www.duruonanni.site/index.jsp

---

### 5.Simditor富文本插件添加商品图片 : richtext_img_upload.do
- 测试接口见测试主页:
    - http://www.duruonanni.site/index.jsp