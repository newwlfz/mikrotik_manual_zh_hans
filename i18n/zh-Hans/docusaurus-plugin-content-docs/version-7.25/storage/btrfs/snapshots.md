---
title: "Btrfs 子卷和快照"
description: "本页指导用户如何在 RouterOS 中创建 Btrfs 子卷和快照，并说明如何组织数据、格式化磁盘、设置 Documents 和 Photos 等子卷，以及如何创建快照，以便无需复制数据即可高效备份。"
tags:
  - 'storage'
  - 'btrfs'
  - 'snapshots'
source: https://manual.mikrotik.com/docs/7.25/storage/btrfs/snapshots
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "Btrfs 子卷和快照"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

:::info
此功能需要 [Storage](/docs) 软件包。
:::

## 创建子卷 {#creating-subvolumes}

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

## 创建快照 {#creating-snapshots}

快照是一种节省空间的数据备份方式。创建快照即可保存数据的当前状态，之后可随时访问。

:::warning

快照不会复制数据，而是保存数据的当前状态，同时允许你继续修改当前数据。快照包含将当前数据还原为创建快照时状态的相关信息。快照不会像完整备份那样生成多份数据副本。
:::

:::note

虽然可以为根子卷创建快照，但建议为数据新建子卷，然后使用快照功能。这只是在管理大量快照时的一种偏好。
:::

1. 创建子卷（或使用根子卷，见上文），并将数据放入这些子卷中，例如：  

   ```routeros
   [admin@MikroTik] > /file/print 
    # NAME   
    0 BtrfsDisk
    1 BtrfsDisk/Documents
    2 BtrfsDisk/Photos 
    3 BtrfsDisk/Documents/document1.txt
    4 BtrfsDisk/Photos/photo1.jpg
   ```

2. 在此示例中，已创建 `/BtrfsDisk/Documents` 和 `/BtrfsDisk/Photos/` 子卷，可通过以下方式查看：  

   ```routeros
   /disk/btrfs/subvolume/print
   ```

3. 为了让快照更有条理，请创建一个名为 `Snapshots` 的新子卷：  

   ```routeros
   /disk/btrfs/subvolume/add name=Snapshots fs=BtrfsDisk
   ```

4. 为 `Documents` 和 `Photos` 创建快照：  

   ```routeros
   /disk/btrfs/subvolume/add read-only=yes parent=Documents fs=BtrfsDisk  name=Snapshots/Documents-22012025
   /disk/btrfs/subvolume/add read-only=yes parent=Photos fs=BtrfsDisk  name=Snapshots/Photos-22012025
   ```

5. 此时应已生成新的只读子卷，其中包含你的文件：  

   ```routeros
   [admin@MikroTik] > /file/print 
    # NAME      
    0 BtrfsDisk
    1 BtrfsDisk/Documents
    2 BtrfsDisk/Photos
    3 BtrfsDisk/Snapshots
    4 BtrfsDisk/Documents/document1.txt
    5 BtrfsDisk/Photos/photo1.jpg
    6 BtrfsDisk/Snapshots/Documents-22012025
    7 BtrfsDisk/Snapshots/Photos-22012025
    8 BtrfsDisk/Snapshots/Documents-22012025/document1.txt
    9 BtrfsDisk/Snapshots/Photos-22012025/photo1.jpg
   ```

6. 为便于测试，可以向子卷中添加更多数据，此时会注意到新增的文件不会出现在快照中，而只会出现在子卷中：  

   ```routeros
   [admin@infra1.mikrotikls.lv] > /file/print 
    # NAME   
    0 BtrfsDisk
    1 BtrfsDisk/Documents
    2 BtrfsDisk/Photos
    3 BtrfsDisk/Snapshots
    4 BtrfsDisk/Documents/document1.txt
    5 BtrfsDisk/Documents/document2.txt
    6 BtrfsDisk/Photos/photo1.jpg
    7 BtrfsDisk/Photos/photo2.jpg 
    8 BtrfsDisk/Snapshots/Photos-22012025
    9 BtrfsDisk/Snapshots/Documents-22012025
   10 BtrfsDisk/Snapshots/Documents-22012025/document1.txt
   11 BtrfsDisk/Snapshots/Photos-22012025/photo1.jpg
   ```

7. 现在可以创建一个新快照：  

   ```routeros
   /disk/btrfs/subvolume/add read-only=yes parent=Documents fs=BtrfsDisk  name=Snapshots/Documents-23012025 
   /disk/btrfs/subvolume/add read-only=yes parent=Photos fs=BtrfsDisk  name=Snapshots/Photos-23012025 
   ```

8. 创建新快照后，每个子卷会有 2 个快照。一个包含较旧的文件，另一个包含较旧和较新的文件：  

   ```routeros
   [admin@MikroTik] > /file/print 
    # NAME   
    0 BtrfsDisk
    1 BtrfsDisk/Documents
    2 BtrfsDisk/Photos
    3 BtrfsDisk/Snapshots
    4 BtrfsDisk/Documents/document1.txt
    5 BtrfsDisk/Documents/document2.txt
    6 BtrfsDisk/Photos/photo1.jpg
    7 BtrfsDisk/Photos/photo2.jpg
    8 BtrfsDisk/Snapshots/Photos-22012025
    9 BtrfsDisk/Snapshots/Documents-22012025
   10 BtrfsDisk/Snapshots/Documents-23012025
   11 BtrfsDisk/Snapshots/Photos-23012025
   12 BtrfsDisk/Snapshots/Documents-22012025/document1.txt 
   13 BtrfsDisk/Snapshots/Documents-23012025/document1.txt
   14 BtrfsDisk/Snapshots/Documents-23012025/document2.txt
   15 BtrfsDisk/Snapshots/Photos-22012025/photo1.jpg
   16 BtrfsDisk/Snapshots/Photos-23012025/photo1.jpg
   17 BtrfsDisk/Snapshots/Photos-23012025/photo2.jpg
   ```

   :::note

   多个快照不会为每个文件创建多份副本，但如果某个文件已被删除且仍存在于快照中，那么该已删除文件仍会占用空间。如果同一个文件存在于多个快照中，则它只占用 1 个文件的空间。
   :::
9. 如果不再需要较旧的快照，可以将其删除：  

   ```routeros
   /disk/btrfs/subvolume/remove [find where name=Documents-22012025]
   /disk/btrfs/subvolume/remove [find where name=Photos-22012025]
   ```

## 传输快照 {#transfer-your-snapshots}

Btrfs 允许你通过 [`/disk/btrfs/transfer`](../../cli-reference/disk/btrfs/transfer.md) 在两端均使用 Btrfs 的两台设备之间轻松发送快照：发送端使用 `send` 条目，接收端使用 `receive` 条目。本示例使用两台运行 Storage 软件包的 RouterOS 设备。包含需要备份的快照的 RouterOS 设备称为 `RouterA`，接收备份的 RouterOS 设备称为 `RouterB`。

:::info

本指南仅演示如何在 RouterOS 设备之间使用 Btrfs 传输，但也可以在 RouterOS 与 Linux 设备之间传输快照。如需此功能，请务必查阅 Linux 发行版的文档，了解如何在其上使用 Btrfs 传输。
:::

:::tip
本指南将把 SSH 主机密钥用作同一台 RouterOS 设备上的 SSH 用户密钥。如果希望为 SSH 用户使用自己的密钥，可以在 Linux 计算机上执行以下命令，随后在 `/user/ssh-keys` 下导入密钥对：

```routeros
openssl genpkey -outform PEM -out btrfstransfer_key.pem -algorithm ED25519
openssl pkey -in btrfstransfer_key.pem -pubout -out btrfstransfer_key_pub.pem
```
:::

1. 可选：提高 SSH 服务器的安全级别，在 `RouterA` 和 `RouterB` 上运行以下命令：  

   ```routeros
   /ip/ssh/set host-key-type=ed25519 strong-crypto=yes
   /ip/ssh/regenerate-host-key
   ```

   :::warning

   重新生成主机密钥后，下次使用 SSH 连接 RouterOS 设备时将出现错误消息。你需要调整 SSH 客户端配置（通常位于 `~/.ssh/known_hosts`）以信任新的主机密钥。
   :::
2. 在 `RouterA` 上导出 SSH 私钥和公钥：  

   ```routeros
   /ip/ssh/export-host-key key-file-prefix=admin
   ```

3. 在 `RouterA` 上为用户 `admin` 导入 SSH 私钥：  

   ```routeros
   /user/ssh-keys/private/import private-key-file=admin_ed25519.pem user=admin
   ```

4. 将 SSH 公钥从 `RouterA` 上传到 `RouterB`：  

   ```routeros
   /file/sync/add local-path=admin_ed25519_pub.pem remote-address=RouterB user=admin mode=upload
   /file/sync/remove [find where local-path=admin_ed25519_pub.pem]
   ```

5. 在 `RouterB` 上创建一个新用户（例如 `btrfstransfer`），并为其设置安全密码：  

   ```routeros
   /user/add name=btrfstransfer group=write
   ```

   :::warning

   虽然该密码不会用于 Btrfs 传输功能，但仍需使用安全密码，以防止未经授权访问设备。
   :::
6. 在 `RouterB` 上导入已上传的 SSH 公钥，并为用户 `btrfstransfer` 设置该公钥：  

   ```routeros
   /user/ssh-keys/import public-key-file=admin_ed25519_pub.pem user=btrfstransfer
   ```

7. 在 `RouterA` 上设置类型 `send`：  

   ```routeros
   /disk/btrfs/transfer/add type=send fs=BtrfsDisk ssh-address=RouterB send-subvolumes=Documents-23012025 ssh-user=btrfstransfer ssh-receive-mount=BackupBtrfsDisk/Snapshots
   ```

   其中：  
   - `BtrfsDisk` 是在 `RouterA` 上 `/disk/btrfs/filesystem/print` 下找到的 Btrfs 磁盘标签。
   - `Documents-23012025` 是快照名称（不是路径）。
    - `btrfstransfer` 是 `RouterB` 上的 SSH 用户。
   - `BackupBtrfsDisk` 是在 `RouterB` 上 `/disk/btrfs/filesystem/print` 下找到的 Btrfs 磁盘标签。
   - `Snapshots` 是 `BackupBtrfsDisk` 下用于快照的子卷。
8. 在 `RouterB` 上设置类型 `receive`：  

   ```routeros
   /disk/btrfs/transfer/add fs=BackupBtrfsDisk type=receive file=BackupBtrfsDisk/Snapshots
   ```

   其中：  
   - `BackupBtrfsDisk` 是在 `RouterB` 上 `/disk/btrfs/filesystem/print` 下找到的 Btrfs 磁盘标签
   - `BackupBtrfsDisk/Snapshots` 是 `Snapshots` 子卷的挂载路径。
