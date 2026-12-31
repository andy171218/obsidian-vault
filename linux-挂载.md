
## 挂载

挂载，就是把存储来源（磁盘分区、U 盘、NFS、tmpfs、overlay 等）绑定到 Linux 目录树里的一个目录（挂载点）。

- **设备**：提供存储的实体或文件系统来源。
- **挂载点**：用来访问设备的目录入口。
- **挂载后**：读写这个目录，就是在读写对应设备的数据。
- **没挂载**：设备和数据仍在，但普通路径访问不到；此时往该目录写文件，写的是上层文件系统。
- **卸载**：断开目录与设备的对应关系，不会删除设备或数据。
- **挂载位置**：手动挂载一般放 `/mnt`；U 盘等移动设备多在 `/media` 或 `/run/media`。
- **自动挂载**：桌面 Linux 通常由系统自动挂载 U 盘，不用手动操作；服务器或无图形界面环境常需手动挂载。
- **永久挂载**：写入 `/etc/fstab` 后，开机自动挂载。

## 完整手动挂载流程

```shell
# 创建挂载点目录
sudo mkdir -p /mnt/data

# 手动挂载：把 /dev/sdb1 绑定到 /mnt/data
sudo mount /dev/sdb1 /mnt/data

# 查看挂载结果
df -h
mount
lsblk

# 卸载：断开对应关系
sudo umount /mnt/data
```

### mount

```shell
# 基础挂载，设备绑定到挂载点目录
mount /dev/sdb1 /mnt/data
# -t：指定文件系统类型
mount -t ext4 /dev/sdb1 /mnt/data
# -o ro：只读挂载
mount -o ro /dev/sdb1 /mnt/data
```

### umount

```shell
# 卸载，传入挂载点
umount /mnt/data
# 卸载，传入设备名
umount /dev/sdb1
```

### 查看挂载

```shell
# 查看已挂载分区、使用率
df -h
# 查看磁盘与分区
lsblk
```