
## 安装网络命令

```shell
# 更新下载源地址
sudo apt update
# 安装网络命令
sudo apt install iputils-ping
```

## 网卡信息查看

```shell
# 查看网卡IP、掩码等网络信息
ifconfig

# 更通用的网卡详细信息查看
ip a
```

## 端口占用查看

```shell
# 查看所有TCP监听端口和对应进程
netstat -tlnpu

# 高效查看端口占用
ss -tlnpu

# 过滤查看指定端口是否被占用
netstat -tlnpu | grep 3306
```

## 连通性测试

```shell
# 测试与目标地址的网络连通性
ping www.baidu.com

# 指定发送4个数据包后自动停止
ping -c 4 www.baidu.com
```