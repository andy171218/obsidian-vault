
```Bash
# Windows
scoop install nvm
# Archlinux
yay -S nvm
echo 'source /usr/share/nvm/init-nvm.sh' >> ~/.bashrc
source ~/.bashrc

# nvm的使用
# 安装最新版本
nvm install node
# 安装某个版本
nvm install <version>
# 卸载某个版本
nvm uninstall <version>

# 列出本地已安装版本
nvm ls

# 使用特定版本
nvm use 18.12.1

# 查看当前使用的 Node.js 版本
nvm current

# 查看node版本
node --version

# 查看npm版本
npm --version

# 推荐pnpm，比 npm 快
npm install -g pnpm     
```