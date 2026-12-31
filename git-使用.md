
## 测试连接

```shell
ssh -T git@github.com

# 若没有ssh
sudo pacman -S openssh
# 启动服务
sudo systemctl enable sshd
sudo systemctl start sshd
```

看到 You've successfully authenticated 即表示成功。

## 创造一个新的仓库

```shell
echo "# my-note" >> README.md
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:xxx/my-note.git
git push -u origin main
```

## 将一个已有的仓库推送到远程仓库

```shell
git remote add origin git@github.com:xxx/my-note.git
git branch -M main
git push -u origin main
```