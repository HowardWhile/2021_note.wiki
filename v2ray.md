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

#### Ngrok

我用ngrok達成 https://ngrok.com/

```bash
.\ngrok.exe tcp 54321 
.\ngrok.exe tcp -region ap 54321 # 使用新加坡的伺服器
```

![image-20210225150429306](pic/v2ray/image-20210225150429306.png)

時好時壞所以把所有區域都一次開啟

```
start cmd /k ".\ngrok\ngrok.exe tcp -region us 54321"
start cmd /k ".\ngrok\ngrok.exe tcp -region eu 54321"
start cmd /k ".\ngrok\ngrok.exe tcp -region au 54321"
start cmd /k ".\ngrok\ngrok.exe tcp -region ap 54321"
```

#### SSH Reverse tunnel 

假設要將躲在層層防火牆後面的v2ray Server(Port 54321)與**有實體IP**的NAS(port 7878)建立類似 Ngrok的Tunnel 。

##### SSH Server 

首先要有一個可以訪問到的SSH server，這邊我用 NAS + Docker + ubuntu + openssh-server來達成

**在NAS中佈署ubuntu**

我選擇使用ubuntu-upstart的映像檔，才有能力開機自動運行SSH server

![image-20210326160845892](pic/v2ray/image-20210326160845892.png)

到進階設定啟用自動啟動

![image-20210326162640780](pic/v2ray/image-20210326162640780.png)



將SSH server port 與之後隧道要用到的port 設定好

將Docker中SSH server的port 22 映射到NAS實體的 port 2121

SSH隧道port 7878 映射到NAS實體的 port 7878

![image-20210326163352934](pic/v2ray/image-20210326163352934.png)



啟動終端機

![image-20210326164034585](pic/v2ray/image-20210326164034585.png)

**建立SSH登入帳號**

建立SSH登入要用到的帳號密碼，給帳號sudo權限

```bash
adduser <username>
adduser <username> sudo
```

![image-20210326164822972](pic/v2ray/image-20210326164822972.png)



接下來就可以測試看看用能否用剛剛建立的帳號連上NAS裡面docker的ssh-server

```
ssh <username>@<NAS_IP> -p 2121
```

![image-20210326165108643](pic/v2ray/image-20210326165108643.png)



**配置SSH server參數**

會用到nano編輯SSH server配置檔`etc/ssh/sshd_config`所以先安裝nano

```bash
sudo apt install nano
sudo nano /etc/ssh/sshd_config
```

使用`方向鍵`或`page down`將光標移動到文件的結尾貼上下方參數

```bash
#This is essential
GatewayPorts yes
#The rest is only for good practice
TCPKeepAlive yes
ClientAliveInterval 10
ClientAliveCountMax 30
```

![image-20210326170434886](pic/v2ray/image-20210326170434886.png)



按下 Ctrl + X 離開

按下 Y 存檔

按下 Enter 使用原先的檔案名稱

再檢查一下有沒有存檔到

```bash
sudo nano /etc/ssh/sshd_config
```

重新啟動服務

```bash
sudo service ssh restart
```

有給出process ID代表有重啟成功

![image-20210326191900471](pic/v2ray/image-20210326191900471.png)

到此完成SSH server的配置

---

##### SSH Client

前往運作v2ray server的電腦

輸入以下指令開通SSH隧道

將連往NAS(port 7878)的所有通訊導向127.0.0.1(Port 54321)的v2ray Server

```bash
ssh -NfR 7878:127.0.0.1:54321 <username>@<NAS_URL> -p 2121
```

或者

如不想打指令可以使用方便的工具[MobaXterm](https://mobaxterm.mobatek.net/)

![image-20210326193510410](pic/v2ray/image-20210326193510410.png)

![image-20210326193848056](pic/v2ray/image-20210326193848056.png)

將剪頭處的`自動執行`與`斷線自動重連`圖示啟動後Start tunnel

![image-20210326194211683](pic/v2ray/image-20210326194211683.png)

大功告成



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

