
## 路径

### 路径类型

```shell
# 绝对路径：从盘符根开始，完整层级定位到目标文件/目录
cd C:\aaa

# 相对路径：以当前目录为起点，定位目标文件/目录
cd ..\bbb
```

### 盘符切换

```shell
# 直接输入盘符+冒号，切换到对应盘符
d:
```

## 目录管理

### 查看与切换

```shell
# 切换目录，支持绝对路径、相对路径
cd C:\aaa
cd ..\bbb
```

### 列出目录内容

```shell
# 如果要查看隐藏文件和文件夹
dir /ah
# 如果要查看只读文件和文件夹
dir /ar
# 如果要查看所有文件和文件夹（包括隐藏文件和只读文件）
dir /a
# 也可以使用通配符*查看所有符合条件的文件，比如要查看所有以'.txt'结尾的文件
dir *.txt
```

### 创建目录

```shell
# 创建单个目录
md abc
# 带盘符路径创建目录
md c:\abc\cdf
```

### 删除目录

```shell
# 删除空目录
rd aaa
# 强制删除目录和目录下所有文件
rd /s aaa
```

### 重命名目录

```shell
# 修改目录名称
ren aaa bbb
```

## 文件管理

### 创建文件

```shell
# 新建文件，同时写入内容
echo hello>a.txt
```

### 查看文件内容

```shell
# 输出文件全部内容到终端
type a.txt
```

### 修改文件内容

```shell
# 覆盖原文件所有内容
echo hello jacky>a.txt
# 在后面追加内容
echo hello jacky>>a.txt
```

### 删除文件

```shell
# 删除单个文件
del a.txt
# 删除所有txt文件
del *.txt
```

### 修改文件属性

```shell
# 将 a.txt 修改成只读属性
attrib +r a.txt
# 将 a.txt 修改成隐藏属性
attrib +h a.txt
# 去掉 a.txt 文件的只读和隐藏属性
attrib -r -h a.txt
```

### 重命名文件

```shell
# 修改文件名称
ren a.txt b.txt
```

### 复制文件

```shell
# 复制文件
copy d:111\a.txt d:\222
```

### 移动文件

```shell
# 移动文件
move d:111\a.txt d:\222
```

## 查找与过滤

### 内容过滤 find

```shell
# 在文件中查找内容
find "hello" a.txt
```

## 管道与重定向

### 管道符 |

```shell
# 管道符（多个命令联合使用）
# 可以通过"|"符号将多个命令联合执行
# 比如要列出所有文件名中包含"1.tx"的文件
dir | find "1.tx"
# 相同效果
dir *1.tx*
```

## 批处理

```shell
# 创建a.bat
echo hello
echo world

# 执行
a.bat
```