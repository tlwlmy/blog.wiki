### 一、初始化接口
* http://domain/device/init?i={appid}&s=xxxxx

response
```
{
  c: 0,
  d: {
    devcies: 'phSVLULmPgCb8XZoUHU%2BZrhlEftFxFQ98PySWxkL0DfmvgEj1cPUB9t5reqV5hZl',    // tid，AES加密串
  },
  msg: '',
}
```

### 二、包名上报接口
* http://domain/device/pns?i={appid}&s=xxxxx&pns=com.xxx|com.xxx

|参数|类型|说明|
|---|---|---|
|s|string|加密串|
|pns|string|报名列表|


### 三、媒介配置接口
* http://domain/app/config?i={appid}

response
```
{
  c: 0,
  d: {
    stimes: 1,    # 飘插一天展示的次数
    ntimes: 2,    # 通知栏一天展示的次数
    bl: 'com.xxx,com.xxx',    # 不展示应用内飘插的应用包名，用,号分割
  },
  msg: '',
}
```


### 四、动态更新接口
* http://domain/device/dexupdate

response
```
{
  c: 0,
  d: {
    url: 'http',    # dex下载地址
    md5: '',    # dex文件的md5码，用于判断文件是否完整
    vc: 100,    # dex版本号，用于判断是否更新
    name: '',    # 文件名，填sdk.jar
  },
  msg: '',
}
```