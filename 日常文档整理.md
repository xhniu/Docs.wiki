# ubuntu问题汇总

标签（空格分隔）： 系统配置

---
[TOC]
#nvidia相关软件下载安装
[cuDNN Archive下载](https://developer.nvidia.com/rdp/cudnn-archive)
[nvidia驱动下载](https://www.nvidia.cn/geforce/drivers/)
[cuda 下载](https://developer.nvidia.com/cuda-toolkit-archive)
[TensorFlow、PyTorch各版本对应的CUDA、cuDNN关系](https://blog.csdn.net/caiguanhong/article/details/112184290)
[不同版本cuda对应的NVIDIA驱动版本](https://blog.csdn.net/mouse1598189/article/details/86695400)
#Ubuntu16.04升级Python3
[ubuntu 安装python3.7 以及安装pip3 出现Command '('lsb_release', '-a')' returned non-zero exit status 1问题解决](https://www.cnblogs.com/longbigbeard/p/10028746.html)
[升级python3.6](https://www.cnblogs.com/yjlch1016/p/8641910.html)
[手动编译升级python3](https://blog.csdn.net/xietansheng/article/details/84791703)
[控制ubuntu python版本](https://blog.csdn.net/White_Idiot/article/details/78240298)
#UBuntu16.04软件中心更新后只有桌面，只显示鼠标
确定问题
    命令行界面登录成功后，运行
    sudo apt-get upgrade
    提示 dpkg 出现问题，需要运行下面这条命令来修复
    sudo dpkg --configure -a 
至此，我们知道，是软件中心异常导致dpkg出现问题，最终导致重启后桌面显示空白。
    重启试试
    　　直接输入
    　　reboot
#beyond compare install
[Linux Installation Instructions](http://www.scootersoftware.com/download.php?zz=kb_linux_install)
```
Terminal Install

wget http://www.scootersoftware.com/bcompare-4.3.2.24472_amd64.deb
sudo apt-get update
sudo apt-get install gdebi-core
sudo gdebi bcompare-4.3.2.24472_amd64.deb
Terminal Uninstall

sudo apt-get remove bcompare
```
#字体安装
[ubuntu 16.04monaco字体安装](https://blog.csdn.net/qq_26990831/article/details/51847416)

#ubuntu开机报错
sudo gedit /etc/default/apport 
在打开的文件中将enabled=1改为enabled=0，然后重启试试。

#ubuntu系统备份
 tar cvpzf backup.tgz --exclude=/proc --exclude=/lost+found --exclude=/backup.tgz --exclude=/mnt --exclude=/sys  /
#ubuntu boot空间不足
[ubuntu boot空间不足的解决办法](https://github.com/lartpang/LinuxNote/issues/13)
#卸载其他的内核版本
```
sudo apt-get autoremove --purge linux-modules-extra-5.4.0-42-generic
```

#ubuntu需要修改sudoers文件报错导致无法切换root用户
重启按‘esc’进入grub引导界面，之后进入恢复模式
[ubuntu把/etc/sudoers改坏了之后sudo不能用](https://blog.csdn.net/youyudexiaowangzi/article/details/48729897)
#ubuntu 延长重复输入root密码时间
[如何为Sudo会话指定时间限制](https://ubuntuqa.com/article/7924.html)
##sudo 不用切换密码
正常情况下，使用sudo命令是需要输入密码的，连续输入多条sudo只用输一次密码就行，不过若干分钟后又需要输入密码了。对于自己使用的本地桌面环境来说，其实是可以配置成sudo免输入密码的，这样可以减少一些麻烦。
以Ubuntu 18.04为例说明设置方法，其他发行版可能会有区别。Ubuntu Desktop默认已经将安装系统时配置的用户加入了admin用户组，且admin用户组中的用户都是有sudo权限的，因此无需修改sudo用户组。若需要将某用户添加到sudo用户组中，可参考文末链接。
输入su -命令切换到root下，修改/etc/sudoers文件，找到：
```
# Allow members of group sudo to execute any command
%sudo	ALL=(ALL:ALL) ALL
修改为：
# Allow members of group sudo to execute any command
%sudo	ALL=(ALL:ALL) NOPASSWD:ALL
即可。
```
这样就可以允许sudo用户组中的用户免密码执行sudo命令了。
[sudo不需要输入密码的方法](https://gaomf.cn/2018/11/17/Sudo_No_Passwd/)
#nomachine 报错，出现无法启动原有的桌面的情况
```
/usr/NX/bin
./nxserver --status
这个时候查看到是nxnode的问题，查看log error之后确认是log目录文件夹的问题,将对应文件夹切换成777权限就可以了
./nxserver --restart
这个时候就可以了
```
#nomachine远端没有接显示器的问题
[Ubuntu中vnc,nomachine或Teamviwer等远程终端无显示器卡顿问题](https://blog.csdn.net/u010284636/article/details/80915659)
[修改了无显示器版本之后想改回来](https://www.xiaoledeng.cn/2020/09/19/ubuntu-screen-remote-control/)
```
直接将/etc/X11/xorg.conf移到其他的目录就可以了
#解决鼠标键盘失灵的问题
sudo apt install xserver-xorg-input-all 
```