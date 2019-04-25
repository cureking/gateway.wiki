## Interface_sensorRegister


#### 1.通过传感器昵称获取其id

**/sensor/register/get_id_nickname.do**

http://localhost:8050/sensor/register/get_id_nickname.do?nickname=testNickname_5

> request

```
nickname
```

> response

success

```
{
    "status": 0,
    "data": {
        id": 5,
        "nick_name": "testNickname_5",
        "port": "COM1",
        "address": "05",
        "type": 105,
        "model": null,
        "zero": null,
        "baudrate": null,
        "remake": "TEST",
        "createTime": 1552532614000,
        "updateTime": 1552532615000
    }
}
```

fail
```
{
    "status": 1,
    "msg": "参数错误"
}
```
or
```
{
    status": 1,
    "msg": "该昵称不存在对应id，请验证昵称！"
}
```

------

#### 2.获取具体传感器1

**/sensor/register/get_sensor.do**

http://localhost:8050/sensor/register/get_sensor.do?port=COM2&address=02

> request

```
port,
address
```

> response

success

```
{
  "status": 0,
  "data": {
    "id": 8,
    "nick_name": "倾斜传感器-1",
    "port": "COM2",
    "address": "02",
    "type": 104,
    "model": null,
    "zero": null,
    "baudrate": null,
    "remake": "TEST",
    "createTime": 1552532620000,
    "updateTime": 1552532620000
  }
}

```

fail
```
{
    "status": 1,
    "msg": "can't find the sensor on this position:{ port:COM2 address:029 }"
}
```


------

#### 模板

**/product/.do**

> request

```
k
```

> response

success

```
k
```

fail
```
k
```


------