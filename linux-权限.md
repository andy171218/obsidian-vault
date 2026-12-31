
## 基础概念

Linux 权限分为三类身份：

- `u`：user，所有者，属主就是这个文件的拥有者
- `g`：group，所属组，属组就是这个文件拥有者所在的组
- `o`：other，其他人
- `a`：all，全部（u+g+o）

三类权限：

- `r`：read 读，数字 4
	- 目录 `r`：可以列出目录里面文件名
- `w`：write 写，数字 2
	- 目录 `w`：可以新增、删除、重命名目录内文件
- `x`：execute 执行（目录是进入权限），数字 1
	- 目录 `x`：可以 cd 进入这个目录，访问里面文件

> 数字规则：同一身份的权限数值相加。

## 用户

```shell
# who：查看已经登录到系统的用户（只统计登录会话，容器里经常为空）
who

# w：增强版 who，除了登录用户，还显示系统时间、开机时长、负载、用户正在做什么
w

# whoami：查看当前这条命令运行对应的用户身份，和是否是登录会话无关
whoami

# id：查看当前用户的 uid、gid、所属全部附属组
id

# su 用户名：切换到目标用户，环境变量不一定完整切换
su 用户名
# su - 用户名：完整切换，模拟重新登录，加载该用户全部环境
su - 用户名

# sudo：借用其他用户（默认 root）权限执行单条命令
sudo 命令
# sudo -i：进入 root 的交互式 shell，相当于登录 root
sudo -i

# exit：退出当前 shell，从 sudo -i 或者 su 切出来回到上一个用户
exit

# passwd：不加参数，修改自己的密码
passwd
# passwd 用户名：root 执行，可以修改指定用户密码
passwd 用户名

# cat /etc/passwd：查看系统全部用户清单
cat /etc/passwd

# cat /etc/group：查看系统全部用户组清单
cat /etc/group

# useradd 用户名：新建用户，默认不会自动创建家目录
useradd 用户名
# useradd -m 用户名：新建用户，同时自动创建家目录
useradd -m 用户名

# userdel 用户名：删除用户，默认保留家目录
userdel 用户名
# userdel -r 用户名：删除用户，同时删除家目录和用户邮件
userdel -r 用户名

# usermod -aG 组名 用户名：把用户追加加入一个附属组，-aG 不要写成 -G，否则会覆盖原有组
usermod -aG 组名 用户名
```

## 字母法修改权限

```shell
# 给文件所有者增加执行权限
chmod u+x file.txt

# 给所属组和其他人增加写权限
chmod go+w file.txt

# 给所有人设置读写执行权限
chmod ugo+rwx file.txt
# 等价简写
chmod a+rwx file.txt

# 移除所属组和其他人的写权限
chmod go-w file.txt

# 给所有者设置只读，覆盖原有权限
chmod u=r file.txt
# 取消所有人执行权限
chmod a-x file.txt
```

## 数字法修改权限

```shell
# 所有者读写执行、组读执行、其他读执行 → 4+2+1=7，4+1=5，4+1=5
chmod 755 file.txt

# 所有者读写、组只读、其他只读 → 6 4 4
chmod 644 file.txt

# 所有人拥有所有权限
chmod 777 file.txt

# 仅所有者可读写，其他用户无权限
chmod 600 file.txt

# 所有者读写执行，组无权限，其他人无权限
chmod 700 file.txt
```

## 查看权限

```shell
ls -l file.txt
```

- 输出示例：`-rw-r--r--` 
- 第 1 位：文件类型（`-`普通文件，`d`目录，`l`软链接） 
- 后面 9 位，每 3 位一组：u、g、o 的 r w x。

## 常用默认参考

- 文件默认：`644`（不默认带执行）
- 目录默认：`755`（需要 x 进入）
- 私钥、敏感配置：`600`
- 程序脚本：`755`

## 所有者、所属组修改（chown）

```shell
# 修改文件所有者
chown user1 file.txt
# 同时修改所有者 + 所属组
chown user1:group1 file.txt
# 只修改所属组
chgrp group1 file.txt
# 递归修改目录下所有内容
chown -R user1:group1 /testdir
```

## 补充：umask

umask 用来控制新建文件/目录默认权限掩码

```shell
# 新建文件默认权限 = 666 - umask 
# 新建目录默认权限 = 777 - umask
umask
```


