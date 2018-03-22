## 后台_品类接口

---

### 1.获取当前分类的所有子分类 : get_category.do
> desc
```
获取当前分类的所有子分类
不递归查看子分类的子分类
```
> url
```
http://www.duruonanni.site/manage/category/get_category.do
```
>  request
```
categoryId=100001
```
> response
>> success 
```
{
"status": 0,
    "data":[
        {"id": 100001, "parentId": 0, "name": "家用电器", "status": true, "sortOrder": null,…},
        {"id": 100002, "parentId": 0, "name": "数码3C", "status": true, "sortOrder": null,…},
        {"id": 100003, "parentId": 0, "name": "服装箱包", "status": true, "sortOrder": null,…},
        {"id": 100004, "parentId": 0, "name": "食品生鲜", "status": true, "sortOrder": null,…},
        {"id": 100005, "parentId": 0, "name": "酒水饮料", "status": true, "sortOrder": null,…},
        {"id": 100031, "parentId": 0, "name": "新增的家用电器子分类", "status": true, "sortOrder": null,…}
    ]
}
```
>> failed
```
{
    "status": 10,
    "msg": "未找到当前分类的子分类"
}
```

---

### 2.递归调出所有子分类 : get_deep_category.do
> desc
```
递归调出所有子分类
```
> url
```
http://www.duruonanni.site/manage/category/get_deep_category.do
```
>  request(post)
```
null
```
> response
>> success 
```
status": 0,
    "data":[
        100026,
        100025,
        100028,
        100027,
        100030,
        100029,
        ...
        ]
}
```
>> failed
```
null
```

---

### 3.添加新的商品分类 : add_category.do
> desc
```
添加新的商品分类
需要添加分类的parentId(根节点是0)
```
> url
```
http://www.duruonanni.site/manage/category/add_category.do
```
>  request(post)
```
parentId=0
categoryName=新增的家用电器子分类
```
> response
>> success 
```
{
    "status": 0,
    "msg": "添加品类成功"
}
```
>> failed
```
null
```

---

### 4.修改某分类的名字 : set_category_name.do
> desc
```
修改某分类的名字
```
> url
```
http://www.duruonanni.site/manage/category/set_category_name.do
```
>  request(post)
```
categoryId=100032
categoryName=Thinkpad Laptop
```
> response
>> success 
```
{
    "status": 0,
    "msg": "更新品类名称成功"
}
```
>> failed
```
{
    "status": 1,
    "msg": "更新品类名称失败"
}
```