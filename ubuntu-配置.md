
### 换源

**打开配置文件**

```Bash
sudo vim /etc/apt/sources.list
```

**阿里源**

```Plaintext
deb http://mirrors.aliyun.com/ubuntu/ noble main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ noble-updates main restricted universe multiverse
deb http://mirrors.aliyun.com/ubuntu/ noble-security main restricted universe multiverse
```

**清华源**

```Plaintext
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-updates main restricted universe multiverse
deb https://mirrors.tuna.tsinghua.edu.cn/ubuntu/ noble-security main restricted universe multiverse
```

**中科大源**

```Plaintext
deb https://mirrors.ustc.edu.cn/ubuntu/ noble main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ noble-updates main restricted universe multiverse
deb https://mirrors.ustc.edu.cn/ubuntu/ noble-security main restricted universe multiverse
```

更新源

```Bash
sudo apt update && sudo apt upgrade
```


### 设置中文字体

**字体安装**

```Bash
sudo apt install fonts-noto-cjk
```

**系统设置**

系统设置 → 语言 → 添加语言 → 中文(简体)

```Bash
sudo apt install language-pack-zh-hans
sudo update-locale LANG=zh_CN.UTF-8
```

重启后生效