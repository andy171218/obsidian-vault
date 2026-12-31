
## 安装 MySQL 

```PowerShell
scoop install mysql
```

### 初始化 MySQL

如果首次运行，需要初始化 data 目录：

```PowerShell
# 先删除已有的 data 目录（如果是首次安装可跳过）
Remove-Item -Recurse -Force "~\scoop\persist\mysql\data"

# 初始化
mysqld --initialize --console
```

初始化成功后，会显示临时密码，格式如：

```Bash
A temporary password is generated for root@localhost: TvbI-bdMb9dV
```

---

### 启动 MySQL

#### 方式一：以后台进程运行（推荐开发环境）

```PowerShell
mysqld
```

#### 方式二：安装为 Windows 服务

```PowerShell
# 安装服务
mysqld --install MySQL

# 启动服务
net start MySQL

# 停止服务
net stop MySQL

# 卸载服务
mysqld --remove
```

---

### 登录并修改密码

```PowerShell
mysql -u root -p
# 输入临时密码

# 在 MySQL 命令行中修改密码
ALTER USER 'root'@'localhost' IDENTIFIED BY '你的新密码';
```

---

### 配置文件位置

- 配置文件: `~\scoop\persist\mysql\my.ini`
    
- 数据目录: `~\scoop\persist\mysql\data`
    
