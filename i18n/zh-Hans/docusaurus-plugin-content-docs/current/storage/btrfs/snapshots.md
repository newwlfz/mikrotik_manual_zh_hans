---
sidebar_key: "storage/btrfs/snapshots"
sidebar_position: 3
title: "Btrfs 子卷和快照"
description: "本页指导用户如何在 RouterOS 中创建 Btrfs 子卷和快照，并说明如何组织数据、格式化磁盘、设置 Documents 和 Photos 等子卷，以及如何创建快照，以便无需复制数据即可高效备份。"
tags:
  - 'storage'
  - 'btrfs'
  - 'snapshots'
source: https://manual.mikrotik.com/docs/storage/btrfs/snapshots
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "Btrfs 子卷和快照"
---

:::info
该功能需要 `rose-storage` 软件包；详情请参阅 [Storage](/docs/storage)。
:::

## 创建子卷 {#create-subvolumes}

创建子卷的主要好处是组织 Btrfs 主（根）子卷上的数据。可以将子卷视为具有分区功能的文件夹，同时所有子卷仍共享总磁盘空间。后续可将这些子卷用于更高级的任务；当存在大量不同类型的数据时，建议创建子卷，尤其是需要频繁备份的数据。按照以下指南设置几个示例子卷：

:::tip
子卷与快照结合使用时最为有用。也请务必了解快照功能。
:::

1. 找到要用作 Btrfs 磁盘的磁盘名称：  

   ```routeros
   /disk/print
   ```

   :::warning
   在本示例中，所使用的磁盘将称为 `<disk-name-1>`，请确保将占位符替换为实际的磁盘名称！
   :::
2. 将磁盘格式化为 Btrfs，本例中为 `<disk-name-1>`：  

   ```routeros
   /disk/format <disk-name-1> file-system=btrfs
   ```

3. 为简便起见，为 Btrfs 磁盘添加一个标签（默认情况下，格式化后会自动标记为 `<disk-name-1>-fs`）：  

   ```routeros
   /disk/btrfs/filesystem/set [find where devs=<disk-name-1>] label=BtrfsDisk
   ```

4. 为简化操作，也可以更改 Btrfs 磁盘的挂载点：  

   ```routeros
   /disk/set <disk-name-1> mount-point-template=BtrfsDisk
   ```

5. 在 `BtrfsDisk` 上创建名为 `Documents` 的新子卷：  

   ```routeros
   /disk/btrfs/subvolume/add name=Documents fs=BtrfsDisk
   ```

   :::info
   子卷同时也是快照。在各种菜单中可能会同时见到这两个名称。简单来说，快照是在特定时间点创建的子卷，包含该时间点的数据。
   :::
6. 在 `BtrfsDisk` 上创建另一个名为 `Photos` 的子卷：  

   ```routeros
   /disk/btrfs/subvolume/add name=Photos fs=BtrfsDisk
   ```

7. 查看当前可用的子卷：  

   ```routeros
   /disk/btrfs/subvolume/print
   ```

8. 现在可通过 `/BtrfsDisk/Documents` 和 `/BtrfsDisk/Photos` 访问这些子卷。

## 创建快照 {#create-snapshots}

快照是一种节省空间的数据备份方式。创建快照即可保存数据的当前状态，之后可随时访问。

:::warning

快照不会复制数据，而是保存数据的当前状态，同时允许你继续修改当前数据。快照包含将当前数据还原为创建快照时状态的相关信息。快照不会像完整备份那样生成多份数据副本。
:::

:::note

虽然可以为根子卷创建快照，但建议为数据新建子卷，然后使用快照功能。这只是在管理大量快照时的一种偏好。
:::

1. 创建子卷（或使用根子卷，见上文），并将数据放入其中，例如 `BtrfsDisk/Documents/document1.txt` 和 `BtrfsDisk/Photos/photo1.jpg`。

2. 为使快照保持条理，创建一个名为 `Snapshots` 的子卷：  

   ```routeros
   /disk/btrfs/subvolume/add name=Snapshots fs=BtrfsDisk
   ```

3. 为 `Documents` 和 `Photos` 创建只读快照：  

   ```routeros
   /disk/btrfs/subvolume/add read-only=yes parent=Documents fs=BtrfsDisk \
       name=Snapshots/Documents-22012025
   /disk/btrfs/subvolume/add read-only=yes parent=Photos fs=BtrfsDisk \
       name=Snapshots/Photos-22012025
   ```

   快照包含这些子卷在当时已有的文件。之后添加的文件（例如 `document2.txt` 和 `photo2.jpg`）仅出现在子卷中。

4. 创建新快照：  

   ```routeros
   /disk/btrfs/subvolume/add read-only=yes parent=Documents fs=BtrfsDisk \
       name=Snapshots/Documents-23012025
   /disk/btrfs/subvolume/add read-only=yes parent=Photos fs=BtrfsDisk \
       name=Snapshots/Photos-23012025
   ```

   每个子卷现在都有两个快照：一个包含较早的文件，另一个包含较早和较新的文件（`/file/print where name~"^BtrfsDisk"`）：  

   ```text
    # NAME                                                
    2 BtrfsDisk                                           
    3 BtrfsDisk/Documents                                 
    4 BtrfsDisk/Photos                                    
    5 BtrfsDisk/Snapshots                                 
    6 BtrfsDisk/Documents/document1.txt                   
    7 BtrfsDisk/Documents/document2.txt                   
    8 BtrfsDisk/Photos/photo1.jpg                         
    9 BtrfsDisk/Photos/photo2.jpg                         
   10 BtrfsDisk/Snapshots/Documents-22012025              
   11 BtrfsDisk/Snapshots/Photos-22012025                 
   12 BtrfsDisk/Snapshots/Documents-23012025              
   13 BtrfsDisk/Snapshots/Photos-23012025                 
   14 BtrfsDisk/Snapshots/Documents-22012025/document1.txt
   15 BtrfsDisk/Snapshots/Documents-23012025/document1.txt
   16 BtrfsDisk/Snapshots/Documents-23012025/document2.txt
   17 BtrfsDisk/Snapshots/Photos-22012025/photo1.jpg      
   18 BtrfsDisk/Snapshots/Photos-23012025/photo1.jpg      
   19 BtrfsDisk/Snapshots/Photos-23012025/photo2.jpg
   ```

   :::note

   多个快照不会为每个文件创建多份副本，但如果某个文件已被删除且仍存在于快照中，那么该已删除文件仍会占用空间。如果同一个文件存在于多个快照中，则它只占用 1 个文件的空间。
   :::

5. 删除不再需要的快照。`name` 是完整名称的最后一部分，不含 `Snapshots/`：  

   ```routeros
   /disk/btrfs/subvolume/remove [find where name=Documents-22012025]
   /disk/btrfs/subvolume/remove [find where name=Photos-22012025]
   ```

## 传输快照 {#transfer-your-snapshots}

[`/disk/btrfs/transfer`](/docs/cli-reference/disk/btrfs/transfer) 将只读快照以流的形式发送，并可在另一个 Btrfs 文件系统上接收。在本示例中，`RouterA`（10.99.0.1）存有快照，`RouterB`（10.99.0.2）将备份保存在标记为 `BackupBtrfsDisk` 的 Btrfs 文件系统上。

### 在 RouterOS 设备之间 {#between-routeros-devices}

将快照发送到文件，把该文件复制到另一台路由器，然后在该路由器上接收。

1. 在 `RouterA` 上，将快照 `Documents-23012025` 发送到文件。`send-subvolumes` 接受快照名称，而不是其路径：  

   ```routeros
   /disk/btrfs/transfer/add type=send fs=BtrfsDisk \
       send-subvolumes=Documents-23012025 file=BtrfsDisk/doc.send
   ```

   写入完成后，`/disk/btrfs/transfer/print detail` 中的条目为 `status="done"`，大小以 `bytes` 表示。

2. 将文件复制到 `RouterB`，例如使用 [`/file/sync`](/docs/storage/rsync)，然后删除该同步条目：  

   ```routeros
   /file/sync/add local-path=BtrfsDisk/doc.send remote-address=10.99.0.2 \
       remote-path=BackupBtrfsDisk/doc.send user=admin mode=upload
   ```

3. 在 `RouterB` 上从文件接收快照：  

   ```routeros
   /disk/btrfs/transfer/add fs=BackupBtrfsDisk type=receive \
       file=BackupBtrfsDisk/doc.send
   ```

   快照会作为只读子卷出现在文件系统顶层，路径为 `BackupBtrfsDisk/Documents-23012025`，并包含其中的文件。

### 通过 SSH 发送到 Linux 主机 {#send-over-ssh-to-a-linux-host}

使用 `ssh-address`、`ssh-user` 和 `ssh-receive-mount` 代替 `file` 时，路由器会通过 SSH 连接到远程主机，并在该主机上运行 `btrfs` 命令来接收数据流。因此，接收端必须是安装了 Btrfs 工具的主机，例如 Linux 服务器；RouterOS 路由器无法通过 SSH 接收数据。路由器使用为其用户在 [`/user/ssh-keys/private`](/docs/cli-reference/user/ssh-keys/private) 中导入的私钥进行身份验证，并且远程主机密钥必须在 [`/ip/ssh/known-hosts`](/docs/management-tools/ssh#verify-remote-host-keys) 中受信任；请在接收主机上检查结果。
