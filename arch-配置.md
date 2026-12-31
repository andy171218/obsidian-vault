
## 换源

```shell
'''
换国内镜像源
'''

# 打开配置文件
sudo vim /etc/pacman.d/mirrorlist

#阿里源
Server = http://mirrors.aliyun.com/archlinux/$repo/os/$arch
#中科大源
Server = https://mirrors.ustc.edu.cn/archlinux/$repo/os/$arch
#清华源
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinux/$repo/os/$arch

# 更新源
sudo pacman -Syyu

'''
添加非官方源
'''

# 打开配置文件
sudo vim /etc/pacman.conf

# 在结尾加上
[archlinuxcn]
SigLevel = Optional TrustedOnly
# 阿里源
Server = https://mirrors.aliyun.com/archlinuxcn/$arch
#中科大源
Server = https://mirrors.ustc.edu.cn/archlinuxcn/$arch
#清华源
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinuxcn/$arch
    
# 导入 archlinuxcn key
sudo pacman -Sy archlinuxcn-keyring

# 安装yay  base-devel
sudo pacman -Sy yay base-devel
```

## 设置中文字体

### 字体安装

```shell
sudo pacman -S noto-fonts-cjk
```

### 系统设置

```shell
sudo vim /etc/locale.gen

# 把以下内容前的#去掉
zh_CN.UTF-8 UTF-8
en_US.UTF-8 UTF-8

sudo locale-gen
```