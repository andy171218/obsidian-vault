
## 启动

win+s搜索：启用或关闭windows功能 -> 适用于linux的子系统&虚拟机平台 -> 重启

## 使用

```PowerShell
# 更新一下（很重要！）
wsl --update --web-download
# 将wsl的版本设定为2
wsl --set-default-version 2
# wsl版本
wsl --version
# 查看可安装的linux发行版
wsl --list --online
# 查看已安装的linux发行版
wsl --list -v

# 例子:安装kali-linux
wsl --install kali-linux --web-download
# 切换默认系统为kali-linux
wsl --set-default kali-linux

# 启动
wsl -d kali-linux
# 退出
exit

# 删除系统
wsl --unregister kali-linux

# 导出(备份)
wsl --export kali-linux kali.tar
# 导入(系统名字 保存路径 压缩包)
wsl --import kali D:/wsl kali.tar
```



