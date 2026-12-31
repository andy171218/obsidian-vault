
## 路径

### 路径类型

```shell
# 绝对路径：从根目录/开始，完整层级定位到目标文件/目录
cd /home/atstudy/pstf

# 相对路径：以当前目录为起点，定位目标文件/目录
cd ./d1
cd ../test
```

### 特殊目录符号

```shell
# 当前目录
.

# 上一级目录
..

# 根目录
/

# 当前用户家目录
~

# 上一次所在的目录
-
```

## 目录管理

### 查看与切换

```shell
# 查看当前所在目录的绝对路径
pwd

# 切换目录，支持绝对路径和相对路径
cd /home/atstudy
cd ../d2
cd ~
cd -
```

### 列出目录内容

```shell
# 列出当前目录下的文件和目录
ls

# 列出所有内容（包含隐藏文件）
ls -a

# 长格式显示详细信息（权限、大小、修改时间等）
ls -l

# 按修改时间倒序排列
ls -t

# 组合使用：显示所有文件的详细信息并按时间排序
ls -lat
```

### 创建目录

```shell
# 创建单个空目录
mkdir dir1

# 同时创建多个目录
mkdir dir1 dir2 dir3

# 递归创建多级目录
mkdir -p a/b/c
```

### 删除目录

```shell
# 删除空目录
rmdir empty_dir

# 递归删除多级空目录
rmdir -p a/b/c
```

### 查看目录树结构

```shell
# 查看当前目录的树状结构
tree

# 查看指定目录的树状结构
tree /home/atstudy
```

## 文件管理

### 创建文件

```shell
# 创建单个或多个空文件
touch file1.txt
touch file1.txt file2.txt

# 在指定目录下创建空文件
touch dir1/file3.txt

# 在指定目录下创建多个文件
touch dir1/{file1.txt,file2.txt,file3.txt}
```

### 复制文件/目录

```shell
# 复制单个文件/目录到目标文件/目录
cp file1.txt dir1/

# 复制文件/目录并重命名
cp file1.txt file1_bak.txt

# 递归复制目录及所有内容
cp -r dir1 dir_bak
```

### 移动/重命名

```shell
# 移动文件到目标目录
mv file1.txt dir1/

# 重命名文件/目录
mv old_name new_name

# 移动目录（不需要 -r 选项）
mv dir1 dir2/
```

### 删除文件/目录

```shell
# 删除单个文件
rm file1.txt

# 强制删除文件，无确认提示
rm -f file1.txt

# 递归删除目录及所有内容
rm -r dir1

# 强制递归删除目录（高危操作，慎用）
rm -rf dir1
```


## 全文查看

```shell
# 输出文件全部内容到终端
cat file.txt

# 输出内容并显示行号（空行也编号）
cat -n file.txt

# 输出内容并显示行号（空行不编号）
cat -b file.txt

# 倒序输出文件内容
tac file.txt
```

## 首尾查看

```shell
# 查看文件前10行（默认）
head file.txt

# 查看文件前3行
head -3 file.txt

# 查看文件后10[[linux-打包压缩]]行（默认）
tail file.txt

# 查看文件最后5行
tail -5 file.txt

# 实时跟踪文件末尾新增内容（常用于查看日志）
tail -f log.txt
```

## 分页查看

```shell
# more 分页查看长文件，空格下一页、b上一页、q退出
more long_file.txt

# less 分页查看，支持滚动、搜索，功能更丰富
less filename.txt
cat filename.txt | less

# 常用参数
less -N filename.txt      # 显示行号
less -i filename.txt      # 搜索忽略大小写
less -S filename.txt      # 长行不折行，横向滚动
less -M filename.txt      # 底部显示详细进度

# 打开 less 之后的快捷键
# 空格        向下翻一页
# b           向上翻一页
# 回车        向下一行
# y           向上一行
# d           向下翻半页
# u           向上翻半页
# g           跳到文件开头
# G           跳到文件末尾
# 100g        跳到第 100 行
# /关键词      向下搜索，n 下一个，N 上一个
# ?关键词      向上搜索
# &pattern    只展示匹配行
# v           用 vim 编辑
# =           查看当前位置、行号、百分比
# q           退出 less
# :n          多个文件时切换到下一个文件
# :p          多个文件时切换到上一个文件
```

## 字符串输出

```shell
# 在终端打印指定字符串
echo "hello linux"

# 覆盖写入：将内容覆盖写入文件
echo "new content" > file.txt

# 追加写入：将内容追加到文件末尾
echo "add line" >> file.txt
```

## vim

```shell
# 【模式切换】
i        # 进入插入模式（光标前）
a        # 进入插入模式（光标后）
o        # 下方新开一行并插入
O        # 上方新开一行并插入
v        # 字符可视化选中
V        # 行可视化选中
Ctrl+v   # 块可视化选中
Esc      # 返回普通模式

# 【移动】
h        # 左
j        # 下
k        # 上
l        # 右
gg       # 跳到第一行
G        # 跳到最后一行
10G      # 跳到第10行
w        # 下一个单词开头
b        # 上一个单词开头
0        # 行首
$        # 行尾

# 【复制、剪切、粘贴】
yy       # 复制当前行
3yy      # 复制3行
yw       # 复制一个单词
dd       # 删除（剪切）当前行
3dd      # 删除3行
dw       # 删除一个单词
p        # 光标后粘贴
P        # 光标前粘贴

# 【删除】
x        # 删除光标字符
X        # 删除光标前字符
d0       # 删除到行首
d$       # 删除到行尾
ggdG     # 删除全部内容
:%d      # 命令行删除全部
ggVGd    # 可视化全选后删除

# 【撤销、重做】
u        # 撤销
Ctrl+r   # 重做

# 【查找替换】
/key     # 向下搜索 key
?key     # 向上搜索 key
n        # 下一个匹配
N        # 上一个匹配
:s/old/new      # 当前行替换第一个
:s/old/new/g    # 当前行全部替换
:%s/old/new/g   # 全文替换
:%s/old/new/gc  # 全文替换，逐个确认

# 【保存退出】
:w       # 保存
:w test.txt  # 另存为
:q       # 退出
:q!      # 强制退出，不保存
:wq      # 保存并退出
:x       # 保存退出（和wq类似）
ZZ       # 保存退出（普通模式）

# 【其他常用】
:set nu      # 显示行号
:set nonu    # 关闭行号
:set paste   # 粘贴模式，防止缩进乱掉
:set nopaste # 关闭粘贴模式
:set ic      # 搜索忽略大小写
v           # 选中后操作
```

## 查找与过滤

### 文件查找 find

```shell
# 按文件名在当前目录下查找
find ./ -name "file.txt"

# 按文件大小查找（单位：字节，c 表示字节）
find ./ -size 1024c

# 按修改时间查找，1天内修改过的文件
find ./ -mtime -1

# 只查找普通文件
find ./ -type f

# 只查找目录
find ./ -type d
```

### 内容过滤 grep

```shell
# 在文件中查找包含关键字的行
grep "keyword" file.txt

# 忽略大小写查找
grep -i "keyword" file.txt

# 递归查找目录下所有文件中的关键字
grep -r "keyword" ./

# 组合：递归忽略大小写查找
grep -ir "keyword" ./

# 按单词精准匹配
grep -w "abc" file.txt
```

## 管道与重定向

### 管道符 |

```shell
# 将前一个命令的输出作为后一个命令的输入
cat file.txt | grep "error"

# 统计匹配关键字的行数
cat file.txt | grep "keyword" | wc -l
```

### 输出重定向

```shell
# 覆盖写入：将命令输出覆盖写入文件
ls -l > list.txt

# 追加写入：将命令输出追加到文件末尾
ls -l >> list.txt
```
