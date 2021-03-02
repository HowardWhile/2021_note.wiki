# v2ray

[TOC]

## Server

### synology + Docker 

https://www.hkepc.com/forum/viewthread.php?fid=219&tid=2422590&page=1

### windows

https://github.com/v2fly/v2ray-core/releases/

配置檔 config.json

```json
{
  "inbounds": [
    {
      "port": 54321,
      "protocol": "vmess",
      "settings": {
        "clients": [
          {
            "id": "0b3e8801-8190-4bde-b008-4816efe6a685",
            "alterId": 64
          }
        ]
      }
    }
  ],
  "outbounds": [
    {
      "protocol": "freedom",
      "settings": {}
    }
  ]
}
```

![image-20210225150351458](pic/v2ray/image-20210225150351458.png)

### 反向代理

我用ngrok達成 https://ngrok.com/

```bash
.\ngrok.exe tcp 54321 
.\ngrok.exe tcp -region ap 54321 # 使用新加坡的伺服器
```

![image-20210225150429306](pic/v2ray/image-20210225150429306.png)

## client

**Windows v2rayN** 

https://github.com/2dust/v2rayN/releases



**Android v2rayNG** 

https://github.com/2dust/v2rayNG/releases

https://play.google.com/store/apps/details?id=com.v2ray.ang



**Linux Qv2ray**

https://github.com/Qv2ray/Qv2ray/releases/ 



### 要如何讓git透過v2ray連線

https://ingingx.xyz/git%20clone%20%E4%BB%A3%E7%90%86%E4%B8%8E%E5%8A%A0%E9%80%9F/

用這個指令可以設定git使用v2ray client的代理

```bash
git config --global http.proxy http://127.0.0.1:1080
```

其他指令

```bash
# 顯示全預設定
git config --global --list
# 移除代理設定
git config --global --unset http.proxy
```





# [Home](./Home)

