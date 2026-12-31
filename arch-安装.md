
### 电脑安装

用ventoy，镜像，archinstall在线安装

```Bash
iwctl
station wlan0 connect xxx
输入密码
ping www.baidu.com

# 更新免的出奇怪bug
pacman -Sy archlinux-keyring
pacman -Sy archinstall

# 开始安装
archinstall
```

具体选项在网上搜一下，这篇的重点不是这个


### wsl2安装

打开 windows-terminal

```PowerShell
# 安装archlinux 
wsl --install archlinux --web-download
# 切换默认系统为archlinux 
wsl --set-default archlinux 
# 启动
wsl -d archlinux 
# 退出
exit
```
