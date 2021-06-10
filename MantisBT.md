# MantisBT

[TOC]

## 安裝

看教學吧

https://www.tutorialspoint.com/mantis/mantis_installation.htm



## 傳1MB的附件就傳不上去了怎麼辦

![image-20210609011217404](pic/MantisBT/image-20210609011217404.png)

看起來問題是出在這個數值`max_allowed_packet`設定太小了

但不論我翻遍Mantis的說明文件就是找不到這個東西參數在哪裡

後來發現這其實是MySQL的坑....

![image-20210609011721186](pic/MantisBT/image-20210609011721186.png)

這個配置檔的位置在

`xampp\mysql\bin\my.ini`

裡面有兩個`max_allowed_packet` 要修改的是 `[mysqld]`裡面的 

![image-20210609011926254](pic/MantisBT/image-20210609011926254.png)

我先改成50M記得重啟 MySQL

---

## Mantis 預設附件的大小是5MB要如何修改

![image-20210609013223375](pic/MantisBT/image-20210609013223375.png)

https://www.mantisbt.org/docs/master/en-US/Admin_Guide/html/admin.config.uploads.html

可以調整這個數值

![image-20210609013319602](pic/MantisBT/image-20210609013319602.png)

他位在

`xampp\htdocs\mantis\config\config_inc.php`

![image-20210609013856388](pic/MantisBT/image-20210609013856388.png)

例如我修改成 10MB

![image-20210609013937632](pic/MantisBT/image-20210609013937632.png)

# [Home](./Home)

