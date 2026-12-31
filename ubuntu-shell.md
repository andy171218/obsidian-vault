
### 安装Zsh

```Bash
sudo apt install zsh

echo $SHELL
chsh -s $(which zsh)
```

需要重启Shell

### 安装Oh\-My\-Zsh

```Bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### 安装插件

```Bash
git clone https://gitee.com/mirrors/zsh-autosuggestions.git ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions

git clone https://gitee.com/mirrors/zsh-syntax-highlighting.git ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
```

**配置\.zshrc**

```Bash
sudo vim ~/.zshrc
# 配置
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)
# 运行
source ~/.zshrc
```