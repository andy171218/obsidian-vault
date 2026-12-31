
## 安装 openssh-server

### Ubuntu / Debian

```shell
apt update
apt install openssh-server
```

校验是否装好：

```shell
which sshd
```

## 启动 sshd

```shell
# 查看状态
systemctl status sshd
# ubuntu 有些叫 ssh
systemctl status ssh

# 启动
systemctl start sshd
# 开机自启
systemctl enable sshd
```

## 本地自测（在被连接机器上）

```shell
ssh localhost
# 提示输入密码、登录成功：SSH 服务正常
# Connection refused：sshd 没启动
# Permission denied：账号不对、密码错误、配置禁止密码登录
```


## 客户端连接

### Linux / Mac 终端客户端

```shell
ssh 用户名@目标IP -p 端口
# 示例
ssh atstudy@192.168.1.100 -p 22
```

### MobaXterm（Windows）

1. `Session` → `New session` → 选择 `SSH`
2. Remote host：填目标 IP
3. Specify port：端口（容器映射端口、NodePort 不一定是 22）
4. Username：账号（atstudy / root）
5. OK，输入密码