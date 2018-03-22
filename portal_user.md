## 门户_用户接口

---

### 1.登录 : login.do
> desc
```
登录用户
```
> url 
```
http://www.duruonanni.site/user/login.do
```
> request(post)
```
username=duruo2
password=duruo
```
> response
>> success 
```
{
    "status": 0,
    "msg": "登陆成功",
    "data": {
        "id": 22,
        "username": "duruo2",
        "password": "",
        "email": "admin888@happymmall.com",
        "phone": "13698997699",
        "question": "那水银的灯光像什么",
        "answer": "大团的蒲公英浮在街道的河流口",
        "role": 1,
        "createTime": 1521511944000,
        "updateTime": 1521647894000
    }
}
```
>> failed
```
{
    "status": 1,
    "msg": "用户名不存在"
}
```

---

### 2.注册 : register.do
> desc
```
注册用户
需要使用username,password,email进行注册
后台对username和email进行查重,已存在的参数值无法进行注册,返回failed
```
> url
```
http://www.duruonanni.site/user/register.do
```
>  request(post)
```
username=duruo12
password=duruo21
email=test@happymmall.com
```
> response
>> success 
```
{
    "status": 0,
    "msg": "注册成功"
}
```
>> failed 1
```
{
    "status": 1,
    "msg": "用户名已存在"
}
```
>> failed 2
```
{
    status": 1,
    "msg": "该邮箱已注册"
}
```

---

### 3.查看session中的当前用户信息 : get_user_info.do
> desc
```
未查询数据库,查看当前用户存储在session中的信息
```
> url
```
http://www.duruonanni.site/user/get_user_info.do
```
>  request
```
null
```
> response
>> success 
```
{
    "status": 0,
    "data":{
        "id": 22,
        "username": "duruo2",
        "password": "",
        "email": "admin888@happymmall.com",
        "phone": "13698997699",
        "question": "那水银的灯光像什么",
        "answer": "大团的蒲公英浮在街道的河流口",
        "role": 1,
        "createTime": 1521511944000,
        "updateTime": 1521647894000
    }
}
```
>> failed
```
{
    "status": 1,
    "msg": "用户未登录,无法获取当前用户的信息"
}
```

---

### 4.获取数据库中的当前用户信息 : get_information.do
> desc
```
查询数据库中的当前用户信息并返回
用于查看更新后的数据
```
> url
```
http://www.duruonanni.site/user/get_information.do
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
        "id": 22,
        "username": "duruo2",
        "password": "",
        "email": "admin888@happymmall.com",
        "phone": "13698997699",
        "question": "那水银的灯光像什么",
        "answer": "大团的蒲公英浮在街道的河流口",
        "role": 1,
        "createTime": 1521511944000,
        "updateTime": 1521647894000
    }
}
```
>> failed
```
{
    "status": 10,
    "msg": "未登录,需要登录后才能获取用户信息"
}
```

### 5.查看注册信息是否已存在 : check_valid.do
> desc
```
注册用户时供后端调用,查看用户信息是否已存在数据库中
查询的参数(str)有: username和email
```
> url
```
http://www.duruonanni.site/user/check_valid.do
```
>  request(post)
```
str=username
value=duruo2
str=email
value=test@happymmall.com
```
> response
>> success 
```
{
    "status": 0,
    "msg": "数据库中未存在此数据,唯一性校验成功"
}
```
>> failed 1
```
{
    "status": 1,
    "msg": "该邮箱已注册"
}
```
>> failed 2
```
{
    "status": 1,
    "msg": "用户名已存在"
}
```

---

### 6.核对密保问题答案 : forget_check_answer.do
> desc
```
核对密保问题答案,用于忘记密码时修改密码
```
> url
```
http://www.duruonanni.site/user/forget_check_answer.do
```
>  request(post)
```
username=(前端通过session获取)
question=(前端通过session获取)
answer=(用户自己填写)
```
> response
>> success 
```
{
"status": 0,
"data": "b3e938be-be14-4f42-97ac-bb73d5cfc108"
}
(返回的token用户重置密码)
```
>> failed
```
{
    "status": 1,
    "msg": "问题答案错误"
}
```

---

### 7.通过密保答案修改密码 : forget_reset_password.do
> desc
```
通过密保答案获取的token修改密码
```
> url
```
http://www.duruonanni.site/user/forget_reset_password.do
```
>  request(post)
```
username=(前端自动获取当前用户)
passwordNew=(更新后的密码)
forgetToken=(通过接口6获取的token)
```
> response
>> success 
```
{
    "status": 0,
    "msg": "密码修改成功"
}
```
>> failed
```
{
    "status": 1,
    "msg": "token无效或token过期"
}
```

---

### 8.修改当前用户密码 : reset_password.do
> desc
```
使用旧密码修改当前用户密码
```
> url
```
http://www.duruonanni.site/user/reset_password.do
```
>  request(post)
```
passwordNew=(新密码)
passwordOld=(旧密码)
```
> response
>> success 
```
{
    "status": 0,
    "msg": "密码更新成功"
}
```
>> failed
```
{
    "status": 1,
    "msg": "用户未登录"
}
```

---

### 9.更新当前用户信息 : update_information.do
> desc
```
更新当前用户信息
```
> url
```
http://www.duruonanni.site/user/update_information.do
```
>  request(post)
```
email=
phone=
question=
answer=
...
```
> response
>> success 
```
{
    "status": 0,
    "msg": "用户信息更新成功",
    "data":{
        "id": 22,
        "username": null,
        "password": null,
        "email": null,
        "phone": null,
        "question": "那水银的灯光像什么",
        "answer": "大团的蒲公英浮在街道的河流口",
        "role": null,
        "createTime": null,
        "updateTime": null
        }
}
```
>> failed
```
{
    "status": 1,
    "msg": "用户未登录"
}
```