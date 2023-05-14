[如何在Android手机上运行C/CPP代码?
=============================
其实很简单,下面我给出两种方法

第一种:下载 Cxxdroid软件
=============================
[应用图标]
![应用图标](https://play-lh.googleusercontent.com/NkdCPuL4B322CoLOwvXlU-yDyIGA0dZ72BcmB0l784us9aoT5wp1kNosmS1FPoOBZK9u=w480-h960-rw)

[下载链接](https://play.google.com/store/apps/details?id=ru.iiec.cxxdroid&pli=1)


第二种:下载Termux并使用 clang编绎器
==================================
[应用图标]
![应用图标](https://play-lh.googleusercontent.com/m3oqSZCwmitiZ-Im-CQu_rqT5eLHilOp5IudBynv3COJUumFzuQaP2dgTDxRL_03f4x2=w480-h960-rw)

[下载链接](https://play.google.com/store/apps/details?id=com.termux)

下载安装好后打开可以看到是个终端页面

先更新一下
使用以下命令
apt update
apt upgrade
然后再输入
apt install clang
也就是安装clang命令
安装完成后可自行安装vim(apt install vim)编辑代码

它是仿linux终端所以操作的命令与linux命令相同
除了clang编绎器还可安装nasm python java等
以及vim nc nmap 等常用工具