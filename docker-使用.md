
### **启动docker服务**

```Bash
sudo systemctl enable --now docker
```

### **将当前用户加入docker组\(避免每次都使用sudo\)**

```Bash
sudo usermod -aG docker $USER
newgrp docker  # 立即生效
```

## **常用命令**

```Bash
# ======================
# Docker 镜像管理
# ======================

# 拉取镜像
docker pull ubuntu:22.04

# 列出本地镜像
docker images

# 删除镜像
docker rmi ubuntu:22.04
# 强制删除（即使有容器使用）
docker rmi -f ubuntu:22.04

# 构建镜像（需在 Dockerfile 所在目录执行）
docker build -t my-image:1.0 .

# 导出镜像到文件(指定名称和版本号)
docker save -o ubuntu_image.tar ubuntu:22.04

# 从文件导入镜像
docker load -i ubuntu_image.tar


# ======================
# Docker 容器管理
# ======================

# 创建并启动容器（-d 后台运行） --name:起名
docker run -d --name my-container ubuntu:22.04
# --restart=always 重启自动启动该容器
docker run -d --restart=always --name my-container ubuntu:22.04

# 带端口映射和卷挂载
# -p:8080:80  主机端口:容器端口  访问主机端口及能访问到容器应用 -v 主机目录:容器目录 将主机的目录挂载到容器内
docker run -d -p 8080:80 -v /host/path:/container/path --name web nginx:latest

# -e 设置容器内的环境变量，这里是配置 MySQL 的 root 用户密码。 不指定端口:在容器群内使用,外部主机无法访问
docker run --name mysql -e MYSQL_ROOT_PASSWORD=123456 -d mysql:5.7

# --link 目标容器名称（之前运行的 MySQL 容器名）:在 WordPress 容器内的别名（用于配置文件中）
# 作用：将当前 WordPress 容器连接到名为 mysql的容器，并设置别名 mysql

docker run -d --link mysql:mysql -p 86:80 wordpress:5.6

# 列出运行中的容器
docker ps
# 列出所有容器（包括停止的）
docker ps -a

# 启动/停止/重启容器
docker start my-container
docker stop my-container
docker restart my-container

# 进入运行中的容器（交互模式）
docker exec -it my-container /bin/bash

# 删除容器
docker rm my-container
# 强制删除运行中的容器
docker rm -f my-container
# 强制删除所有容器 -q:只显示id号
docker rm -f `docker ps -a -q`

# 查看容器进程
docker top ID

# 查看容器资源占用情况
docker stats ID

# 查看容器日志
docker logs my-container
# 实时查看日志
docker logs -f my-container

# 查看容器端口映射
docker port ID

# 查看容器IP地址
docker inspect -f '{{.Name}} => {{.NetworkSettings.IPAddress}}' $(docker ps -aq)


# ======================
# 数据管理与备份
# ======================

# 从容器复制文件到主机
docker cp my-container:/path/in/container /host/path

# 从主机复制文件到容器
docker cp /host/path my-container:/path/in/container

# 将容器保存为新镜像
docker commit my-container my-snapshot:1.0


# ======================
# 备份与恢复
# ======================

# 导出容器文件系统（不包含历史记录）
docker export -o my-container.tar my-container

# 从导出文件创建新镜像
docker import my-container.tar my-imported:1.0

# 完整备份容器（包含元数据）
docker commit my-container my-backup:1.0  # 先保存为镜像
docker save -o my-backup.tar my-backup:1.0  # 再导出镜像

# 查看磁盘使用情况
docker system df
```