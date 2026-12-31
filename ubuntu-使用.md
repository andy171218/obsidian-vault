
## 软件管理

```Bash
# 安装软件
sudo apt install 软件名

# 搜索
apt search 软件名

# 卸载
sudo apt remove 软件名
# 或彻底卸载
sudo apt remove --purge 软件名
sudo apt autoremove

# 查看已安装软件
dpkg -l

# 查看用户安装的软件
apt-mark showmanual
```