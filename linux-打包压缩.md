
## tar

```shell
# tar 参数
-c    create，创建新包
-v    verbose，输出执行详情（可省略）
-f    file，指定包文件名，放在参数最后
-z    gzip 压缩/解压，对应 tar.gz
-x    extract，解包、提取文件
-C    directory，解压到指定目录
-t    list，查看包内文件列表，不解压

# tar 示例
# 仅打包不压缩
tar -cvf pack.tar file1 dir1
# 打包并使用 gzip 压缩
tar -zcvf pack.tar.gz file1 dir1
# 解包到当前目录
tar -xvf pack.tar
# 解包到指定目录（目录需提前存在）
tar -xvf pack.tar -C target_dir
# 解压 tar.gz
tar -zxvf pack.tar.gz
# 查看包内文件列表
tar -tf pack.tar
```

## gzip

```shell
# 压缩，原文件消失，生成 test.txt.gz
gzip test.txt

# 解压，-d = decompress，test.txt.gz 变回 test.txt
gzip -d test.txt.gz

# -k  --keep 压缩时保留原文件
gzip -k test.txt

# 解压同时保留原 .gz 文件
gzip -dk test.txt.gz

# 递归：目录下每个文件各自单独压缩，不是打包
gzip -r testdir/
```

## zip / unzip

```shell
# zip / unzip 参数
zip
-r    递归压缩目录及子内容

unzip
-d    指定解压目标目录
-l    输出压缩包中内容
-v    输出更详细内容

# zip / unzip 示例
# 压缩多个文件
zip pack.zip file1.txt file2.txt
# 递归压缩目录
zip -r dir_pack.zip dir1
# 解压到当前目录
unzip pack.zip
# 解压到指定目录
unzip pack.zip -d target_dir
```