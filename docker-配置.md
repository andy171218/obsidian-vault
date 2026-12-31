
### **创建配置文件**

```Bash
sudo mkdir -p /etc/docker
sudo nvim /etc/docker/daemon.json
```

### **配置镜像**

```JSON
{
    "registry-mirrors": [
        "https://docker.m.daocloud.io",
        "https://docker.1panel.live",
        "https://hub.rat.dev",
        "https://elastic.m.daocloud.io",
        "https://gcr.m.daocloud.io",
        "https://ghcr.m.daocloud.io",
        "https://k8s-gcr.m.daocloud.io",
        "https://k8s.m.daocloud.io",
        "https://mcr.m.daocloud.io",
        "https://nvcr.m.daocloud.io",
        "https://quay.m.daocloud.io",
        "https://ollama.m.daocloud.io"
    ]
}
```

### **重启服务**

```shell
sudo systemctl restart docker
```
