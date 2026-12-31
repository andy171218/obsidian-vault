
## 符号含义

```shell
# 用户名:atstudy
# 主机名:za90b96uf-web-api-fox-649d948b48-cl2nn  
# 当前目录:/  
# 权限: $普通用户 #管理员
atstudy@za90b96uf-web-api-fox-649d948b48-cl2nn:/$
```

## 终端快捷操作

```shell
# 命令/路径自动补全，按一次补全，按两次列出所有候选
Tab

# 向上翻历史命令
↑

# 向下翻历史命令
↓

# 终止当前正在运行的命令
Ctrl+c

# 解锁终端假死（误按 Ctrl+s 后使用）
Ctrl+q

# 终端字体放大
Ctrl+Shift+加号

# 终端字体缩小
Ctrl+减号
```

## 系统

```shell
# 重启系统
reboot

# 关机
sudo shutdown -h now
# 或
sudo poweroff

# 清空终端屏幕（快捷键 Ctrl+l 等效）
clear
```

## 主机

```shell
# 查看当前主机名
hostname

# 临时修改主机名
hostname new-hostname

# 永久修改主机名
hostnamectl set-hostname new-hostname
```

## 系统资源查看

### 内存查看 free

```shell
# 查看内存使用情况
free

# -h: 以易读单位（G/M）展示内存
free -h

# -m: 以 MB 为单位展示
free -m

# -g: 以 GB 为单位展示
free -g

# -t: 增加一行合计
free -ht
```

### 动态资源监控 top

```shell
# 实时查看 CPU、内存、进程占用情况
top

# -d: 设置刷新间隔（单位秒）
top -d 3

# -p: 只监控指定 PID 的进程
top -p 1234

# -c: 显示完整启动命令
top -c

# -b: 批处理模式，输出后退出，适合保存日志
top -b -n 1
```

## 磁盘管理

### 磁盘分区使用率 df

```shell
# 查看磁盘分区使用情况
df

# -h: 以易读单位展示磁盘
df -h

# -T: 显示文件系统类型
df -hT

# -i: 查看 inode 使用情况
df -hi

# -x: 排除指定文件系统类型
df -h -x tmpfs
```

### 目录文件大小统计 du

```shell
# 查看当前目录下各目录大小
du

# -h: 以易读单位显示大小
du -h

# -s: 只输出汇总大小
du -s

# -sh: 只输出当前目录总大小，友好单位
du -sh

# -h --max-depth=1: 只统计下一级目录大小
du -h --max-depth=1
```

## 进程管理

### 进程快照查看 ps

```shell
# 查看系统所有运行中的进程
ps -ef

# -e: 列出全部进程
# -f: 完整格式，包含父进程、启动命令
ps -ef

# aux: 更详细的进程资源占用
ps aux
```

### 进程信号发送 kill

```shell
# 正常结束指定 PID 的进程（默认信号 15）
kill 1234

# -9: 强制终止指定 PID 的进程
kill -9 1234
```