
## 镜像网站

[渡渡鸟镜像同步站](https://docker.aityp.com/)

## 镜像挂了

- 项目地址：[tech-shrimp/docker_image_pusher: 使用Github Action将国外的Docker镜像转存到阿里云私有仓库，供国内服务器使用，免费易用](https://github.com/tech-shrimp/docker_image_pusher)
	- 使用Github Action将国外的Docker镜像转存到阿里云私有仓库，供国内服务器使用，免费易用

### **配置阿里云**

分别记住：命名空间，仓库，密码，用户名

```shell
sudo docker login --username=aliyun1240890816(用户名) crpi-5n15exszkwcopfim.cn-hangzhou.personal.cr.aliyuncs.com(仓库)
```

### **配置github**

将原项目fork到自己的仓库中：

settings -> Secrets and variables -> Actions -> New repository secret -> 添加环境变量

```shell
ALIYUN_NAME_SPACE # 命名空间

ALIYUN_REGISTRY # 仓库

ALIYUN_REGISTRY_PASSWORD  # 密码

ALIYUN_REGISTRY_USER  # 用户名
```

### **Actions**

点击按钮，启动功能

### **添加镜像**

images.txt：在其中添加镜像

### 使用镜像

打开阿里云 -> 镜像仓库 -> 管理 -> 操作指南