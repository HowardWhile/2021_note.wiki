# ubuntu

[TOC]

## 沒有網路怎麼裝apt的東西呀

https://stackoverflow.com/questions/13756800/how-to-download-all-dependencies-and-packages-to-directory

要用有網路的電腦下載pkg與相依的其他pkg

例如想裝的pkg名稱叫做 `git`

```shell
# 先建立下載的資料夾
mkdir -p ~/pkg_ws/git
cd ~/pkg_ws/git

# 下載到當前資料夾
sudo apt download $(apt-rdepends git|grep -v "^ ")
```

所有的pkg就載下來了

![image-20210601160720279](pic/ubuntu/image-20210601160720279.png)



接下來想辦法將整個資料夾copy到沒有網路的電腦

使用下方指令安裝即可

```shell
sudo dpkg -i *.deb
```





# [Home](./Home)

