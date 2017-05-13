### 一、初始化接口
* http://domain/record/init?s=xxxxx

response
```
{
  c: 0,
  d: {
    tid: 'xxx',    // tid，AES加密串
  },
  msg: '',
}
```

### 二、包名上报接口
* http://domain/record/pk_upload?s=xxxxx&pk=com.xxx|com.xxx

|参数|类型|说明|
|---|---|---|
|s|string|加密串|
|pks|string|报名列表|