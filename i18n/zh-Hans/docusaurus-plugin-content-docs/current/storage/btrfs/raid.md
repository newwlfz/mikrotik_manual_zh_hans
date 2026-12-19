---
sidebar_key: "storage/btrfs/raid"
sidebar_position: 2
title: "Btrfs RAID"
description: 'This page provides step-by-step instructions for setting up a Btrfs RAID array in RouterOS, covering disk preparation, formatting, adding devices, balancing data, expanding the array, replacing members, and ensuring consistent RAID profiles.'
tags:
  - 'btrfs'
  - 'storage'
  - 'raid'
source: https://manual.mikrotik.com/docs/storage/btrfs/raid
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:45:35.955Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info
该功能需要 `rose-storage` 软件包；详情请参阅 [Storage](/docs/storage)。
:::

Btrfs 文件系统可以跨多个磁盘，并按数据类型（`data`、`meta`、`system`）使用不同的*存储配置*。将单磁盘文件系统转换为 RAID1 或 RAID10 需要两步：使用 [`add-device`](/docs/cli-reference/disk/btrfs/filesystem/add-device) 添加磁盘，然后使用 [`balance-start`](/docs/cli-reference/disk/btrfs/filesystem/balance-start) 转换配置，全程无需卸载，也不会丢失数据。

## 双磁盘 Btrfs-RAID（RAID1） {#two-disk-btrfs-raid-raid1}

如果想仅用两块磁盘构建可靠的数据存储方案（例如 NAS），可按照以下步骤使用 Btrfs 成功创建 RAID1 阵列：

1. 查找用于设置 Btrfs-RAID 的磁盘名称。  

   ```routeros
   /disk/print
   ```

   :::warning
   本示例中使用的磁盘将被称为 `<disk-name-1>` 和 `<disk-name-2>`，请务必将这些占位符替换为实际的磁盘名称！
   :::
2. 将其中一个磁盘格式化为 Btrfs，此处为 `<disk-name-1>`。新建的 Btrfs 文件系统会自动标记为 `<disk-name-1>-fs`。  

   ```routeros
   /disk/format <disk-name-1> file-system=btrfs
   ```

3. 可通过以下命令查看 Btrfs 磁盘的当前状态。  

   ```routeros
   /disk/btrfs/filesystem/print
   ```

   :::info
   如果磁盘上已有 RAID，且为简化配置希望删除过时配置，可使用 `/disk/format <disk-name-x> file-system=wipe-quick` 擦除磁盘。当 `/disk/btrfs/filesystem/print` 下存在不需要的条目时，此操作很有用。
   :::
4. 为简化操作，请为 Btrfs 磁盘添加标签。  

   ```routeros
   /disk/btrfs/filesystem/set [find where devs=<disk-name-1>] label=BtrfsRAID
   ```

5. 向现有 Btrfs 磁盘添加一块磁盘。这只会将该磁盘添加到文件系统，新磁盘尚不会接收数据。  

   ```routeros
   /disk/btrfs/filesystem/add-device [find where devs=<disk-name-1>] device=<disk-name-2>
   ```

6. 启动 Btrfs 平衡进程，将文件系统转换为 RAID1。平衡操作会在两块磁盘上按新配置重写每个数据块：  

   ```routeros
   /disk/btrfs/filesystem/balance-start [find where label=BtrfsRAID] data-profile=raid1 metadata-profile=raid1 system-profile=raid1
   ```

   进度显示在 `/disk/btrfs/filesystem/print detail` 的 `balance-status` 下；完成状态为 `done`。使用 [`balance-cancel`](/docs/cli-reference/disk/btrfs/filesystem/balance-cancel) 取消正在运行的平衡操作。
7. **重要：** 仔细检查磁盘的所有 Btrfs 配置是否一致。在这种情况下，需要确保 `spaces` 列中的 `data`、`meta` 和 `system` 配置均为 `raid1`。  

   ```routeros
   /disk/btrfs/filesystem/print
   ```

    :::danger
    如果输出中包含 `single` 配置文件，例如 `data,single:436MB`，请再次运行 `/disk/btrfs/filesystem/balance-start` 命令。
    :::

   :::info
期望状态是输出与下方类似，其中 Btrfs 配置文件的 `data` 、`system` 和 `meta set to raid1` 设置如下：

   ```text
   data,raid1:1.31GB pcie5:1.31GB pcie6:1.31GB, used:0%
   system,raid1:33.6MB pcie5:33.6MB pcie6:33.6MB, used:0%
   meta,raid1:268MB pcie5:268MB pcie6:268MB, used:0%
   ```

第一次均衡后，仍可能剩余一个 `data,single` 块，例如：

   ```text
   data,raid1:436MB pcie5:436MB pcie6:436MB, used:0%
   data,single:436MB pcie6:436MB, used:0%
   ```
   :::

   :::tip
   [Braid 检查脚本](/docs/storage/btrfs/raid#monitor-the-array-with-the-braid-scripts)会在 Btrfs 配置文件不一致时发出警告。
   :::
8. 为第二块磁盘设置 `mount-filesystem=no`，以防止文件重复显示。  

   ```routeros
   /disk/set <disk-name-2> mount-filesystem=no
   ```

   :::info
   Btrfs 提供一项功能：可挂载任意 Btrfs-RAID 成员，同时仍能访问整个 Btrfs-RAID 阵列。该功能的缺点是，如果同一阵列被挂载两次，文件也会重复出现。为避免此问题，只需禁用其中一个 Btrfs-RAID 成员的自动挂载。
   :::
9. 为简化起见，也可以更改挂载点的名称。  

   ```routeros
   /disk/set <disk-name-1> mount-point-template=BtrfsRAID
   ```

10. 新建的 Btrfs-RAID 阵列现已可通过 `/BtrfsRAID/` 文件夹访问。

借助 Btrfs-RAID 等可靠的存储解决方案，可参考以下推荐指南为 RouterOS 设备添加实用功能：

- 运行自己的 [Containers](/docs/containers)
- [DLNA 媒体服务器](/docs/storage/dlna)
- [SMB 服务器](/docs/storage/smb)
- [NFS 服务器](/docs/storage/nfs)

:::warning
当常规 [RAID](/docs/storage/btrfs/raid) 与 Btrfs 文件系统配合使用时，RAID 阵列将无法自行修复 Bitrot 造成的损坏，常规 RAID 只能检测 Bitrot。建议尽可能使用 Btrfs-RAID（本节所述的配置）。
:::

## 四磁盘 Btrfs-RAID（RAID10） {#four-disk-btrfs-raid-raid10}

如需使用 Btrfs 创建兼具冗余和高容量的 RAID10 阵列，请执行以下命令：

1. 查找用于设置 Btrfs-RAID 的磁盘名称。  

   ```routeros
   /disk/print
   ```

   :::warning
   In this example, the disks are called `<disk-name-1>`, `<disk-name-2>`, `<disk-name-3>` and `<disk-name-4>`. Replace these placeholders with your actual disk names.
   :::

2. Format one of your disks to Btrfs, in this case `<disk-name-1>` :  

   ```routeros
   /disk/format <disk-name-1> file-system=btrfs
   ```

3. You can check the current status of Btrfs disks using the following command:  

   ```routeros
   /disk/btrfs/filesystem/print
   ```

   :::info
   In case there was an existing RAID on your disks and you want to remove any obsolete configuration for simplicity, then you can wipe the disks with `/disk/format <disk-name-x> file-system=wipe-quick` . This is useful when you have unwanted entries under `/disk/btrfs/filesystem/print`
   :::
4. Add a label for the Btrfs drive for simplicity:  

   ```routeros
   /disk/btrfs/filesystem/set [find where devs=<disk-name-1>] label=BtrfsRAID
   ```

5. Add other disks to an existing Btrfs disk:  

   ```routeros
   /disk/btrfs/filesystem/add-device [find where devs=<disk-name-1>] device=<disk-name-2>
   /disk/btrfs/filesystem/add-device [find where devs=<disk-name-1>] device=<disk-name-3>
   /disk/btrfs/filesystem/add-device [find where devs=<disk-name-1>] device=<disk-name-4>
   ```

6. Start the Btrfs balance process to convert the file system to RAID10:  

   ```routeros
   /disk/btrfs/filesystem/balance-start [find where label=BtrfsRAID] data-profile=raid10 metadata-profile=raid1c4 system-profile=raid1c4
   ```

   :::info
   There are many possible configurations of `data-profile` , `metadata-profile` and `system-profile` . For a RAID10 array, use either `raid1c3` or `raid1c4` for both `system-profile` and `metadata-profile`. The `raid1c4` profile stores 4 copies of the data on different disks. This makes the data more redundant, but uses more disk space.
   :::

   :::danger
   Btrfs RAID5 and RAID6 is not supported. Use [regular RAID](/docs/storage/btrfs/raid) if you need such RAID configurations. Be aware that when using [regular RAID](/docs/storage/btrfs/raid) with Btrfs you will not have bit-rot protection.
   :::

   :::warning
   For most use cases set `metadata-profile` to the same value as `system-profile` . Avoid using different values for both of these profiles.
   :::
7. Set `mount-filesystem=no` for other disks to prevent the files from showing up twice:  

   ```routeros
   /disk/set <disk-name-2> mount-filesystem=no
   /disk/set <disk-name-3> mount-filesystem=no
   /disk/set <disk-name-4> mount-filesystem=no
   ```

8. You can also change the mount point's name for simplicity:  

   ```routeros
   /disk/set <disk-name-1> mount-point-template=BtrfsRAID
   ```

9. Your newly created Btrfs-RAID array is now accessible through the `/BtrfsRAID/` folder.

## Replacing a disk in a Btrfs RAID array

In case of a disk failure or you need to replace a disk in your existing Btrfs RAID array, then follow the procedure below:

1. Make sure you determine the correct disk that needs replacing. Use `/disk/print detail` and `/disk/blink` to determine the correct disk. We will assume that the faulty disk is `disk2` .
2. Eject the faulty disk:  

   ```routeros
   /disk/eject disk2
   ```

3. Physically remove the faulty disk.
4. Print out the current status of your Btrfs RAID array:  

   ```routeros
   /disk/btrfs/filesystem/print
   ```

5. Look for the `DEV-ID` in the command's output for the missing disk:  

   ```routeros
   [admin@MikroTik] /disk> /disk/btrfs/filesystem/print
   Flags: I - MISSING-DEVS
   Columns: LABEL, DEV-IDS, DEVS, DEFAULT-SUBVOLUME, SPACES, BALANCE-STATUS, UUID, WRITE-ERRORS, READ-ERRORS, FLUSH-ERRORS, CORRUPTION-ERRORS, GENERATION-ERRORS
   #   LABEL      DEV-IDS  DEVS     DEFAULT-SUBVOLUME  SPACES                                     BALANCE-STATUS  UUID                                  W  R  F  C  G
   0 I BtrfsRAID        1  disk1    <FS_ROOT>          disk1:480GB, used:0%                       done            9246dfaa-be9f-4e08-a560-53cb8e82023b  0  0  0  0  0
                        2  missing                     data,raid1:1.07GB disk1:1.07GB, used:0%                                                          0  0  0  0  0
                                                        data,single:1.07GB, used:0%                                                                                   
                                                        system,raid1:33.6MB disk1:33.6MB, used:0%                                                                     
                                                        meta,raid1:1.07GB disk1:1.07GB, used:0%                                                                       
                                                        global-reserve:3.41MB, used:0%                                                                                

   ```

   :::info
   In this case the missing disk's `DEV-ID` is "2".
   :::
6. Insert a new disk.
7. Determine the new disk's name:  

   ```routeros
   /disk/print
   ```

   :::info
   In this case the new disk's name is `disk3`
   :::
8. Run the following command to replace the disk in the Btrfs RAID array:  

   ```routeros
   /disk/btrfs/filesystem/replace-device device-to-remove-id=2 device-to-add=disk3 BtrfsRAID
   ```

   :::warning
   Make sure you set the correct `device-to-remove-id` to the `DEV-ID` that you determined previously!
   :::

   :::info
   [`replace-device`](/docs/cli-reference/disk/btrfs/filesystem/replace-device) works on a missing (ejected) or unmounted device. If the source disk is healthy and still mounted, unmount it first (`/disk/set <disk> mount-filesystem=no`), otherwise the command fails with `could not unmount <disk>`. Track it under `replace-status`; stop it with [`replace-cancel`](/docs/cli-reference/disk/btrfs/filesystem/replace-cancel).
   :::
9. Check the replace status and make sure that `REPLACE-STATUS` is marked as `done` .  

   ```routeros
   > /disk/btrfs/filesystem/print
   Columns: LABEL, DEV-IDS, DEVS, DEFAULT-SUBVOLUME, SPACES, BALANCE-STATUS, REPLACE-STATUS, UUID, WRITE-ERRORS, READ-ERRORS, FLUSH-ERRORS, CORRUPTION-ERRORS, GENERATION-ERRORS
   # LABEL   DEV-IDS  DEVS   DEFAULT-SUBVOLUME  SPACES                                                 BALANCE-STATUS  REPLACE-STATUS  UUID                                  WRITE-ERRORS  READ-ERRORS  F  C  G
   0 BtrfsRAID     1  disk1  <FS_ROOT>          disk1:480GB, used:9%                                   done            done            9246dfaa-be9f-4e08-a560-53cb8e82023b             0            0  0  0  0
                   2  disk3                     disk3:480GB, used:9%                                                                                                                    0  0  0  0  0
                                                 data,raid1:40.8GB disk1:40.8GB disk3:40.8GB, used:72%                                                                                                          
                                                 system,raid1:101MB disk1:101MB disk3:101MB, used:0%                                                                                                            
                                                 meta,raid1:3.22GB disk1:3.22GB disk3:3.22GB, used:1%                                                                                                           
                                                 global-reserve:30.7MB, used:0%                                                 
   ```

   :::info
   Ensure that your Btrfs RAID array does not have inconsistent Btrfs profiles for `data` , `system`  or `meta` . The desired profiles will depend on your specific setup. For RAID1 setups you will most likely want these profiles to match, but in a RAID10 setup these values can be different. In any RAID setup there should not be a `single` profile for either `data` , `system`  or `meta` .
   :::

### Replace a disk with add-device and remove-device

You can also replace a disk in two steps: add the new disk to the file system, then remove the old one. Btrfs moves the data from the removed disk to the remaining disks and keeps the profiles. For a missing disk, remove it by its `DEV-ID`:

```routeros
/disk/btrfs/filesystem/add-device [find where label=BtrfsRAID] device=disk3
/disk/btrfs/filesystem/remove-device [find where label=BtrfsRAID] device-id=2
```

For a disk that is still present, use `device=<disk-name>` instead of `device-id`. Check `spaces` in `/disk/btrfs/filesystem/print` afterwards: all chunks have the old profiles, spread over the new set of disks.

## Expanding Btrfs-RAID

Btrfs is a live filesystem which can be expanded easily by adding additional members to the RAID.

### Adding additional members to the RAID

Adding disks increases both capacity and redundancy. For example, you can expand the two-disk RAID1 array from the [first section](/docs/storage/btrfs/raid#two-disk-btrfs-raid-raid1) into a four-disk RAID10 array. Data stays online throughout the process:

1. Add the new disks to the file system. [`add-device`](/docs/cli-reference/disk/btrfs/filesystem/add-device) registers each disk at its full size, but does not move any data to it yet:  

   ```routeros
   /disk/btrfs/filesystem/add-device [find where label=BtrfsRAID] device=<disk-name-3>
   /disk/btrfs/filesystem/add-device [find where label=BtrfsRAID] device=<disk-name-4>
   ```

   ```text
   pcie5:2.15GB, used:54%
   pcie6:2.15GB, used:54%
   pcie1:2.15GB, used:0%
   pcie2:2.15GB, used:0%
   data,raid1:872MB pcie5:872MB pcie6:872MB, used:0%
   system,raid1:33.6MB pcie5:33.6MB pcie6:33.6MB, used:0%
   meta,raid1:268MB pcie5:268MB pcie6:268MB, used:0%
   global-reserve:3.41MB, used:0%
   ```

   All chunks are still on the first two disks.
2. Convert the profiles to RAID10. The balance rewrites every chunk to the new profile and spreads the data over all four disks:  

   ```routeros
   /disk/btrfs/filesystem/balance-start [find where label=BtrfsRAID] data-profile=raid10 metadata-profile=raid1c4 system-profile=raid1c4
   ```

3. **IMPORTANT:** Check the `spaces` output for leftover chunks with the previous profile. A profile conversion can leave behind a chunk in the old profile:  

   ```text
   data,raid10:1.44GB pcie5:1.44GB pcie6:1.44GB pcie1:1.44GB pcie2:1.44GB, used:0%
   data,raid1:872MB pcie1:872MB pcie2:872MB, used:0%
   system,raid1c4:33.6MB pcie5:33.6MB pcie6:33.6MB pcie1:33.6MB pcie2:33.6MB, used:0%
   meta,raid1c4:268MB pcie5:268MB pcie6:268MB pcie1:268MB pcie2:268MB, used:0%
   ```

   :::danger
   If you notice, for example, `data,raid1:872MB` alongside `data,raid10:...` in the output, execute the `/disk/btrfs/filesystem/balance-start` command again until every `data` , `system`  and `meta`  chunk has the target profile. Until then the array does not have RAID10 redundancy for those chunks.
   :::

   The desired state has a single profile per data kind:  

   ```text
   data,raid10:1.94GB pcie5:1.94GB pcie6:1.94GB pcie1:1.94GB pcie2:1.94GB, used:2%
   system,raid1c4:33.6MB pcie5:33.6MB pcie6:33.6MB pcie1:33.6MB pcie2:33.6MB, used:0%
   meta,raid1c4:268MB pcie5:268MB pcie6:268MB pcie1:268MB pcie2:268MB, used:0%
   ```

4. Set `mount-filesystem=no` for the newly added disks to prevent the files from showing up twice:  

   ```routeros
   /disk/set <disk-name-3> mount-filesystem=no
   /disk/set <disk-name-4> mount-filesystem=no
   ```

The usable capacity grows with the new profile as soon as the balance finishes: a RAID10 array of four equal disks holds twice the data of the previous two-disk RAID1 array. Your files remain accessible the whole time.

## Monitor the array with the Braid scripts

The following scripts start a balance and a scrub once a week, report their progress in the log, and check the array every 30 seconds for missing members, errors and `single` profiles (`BraidHealthCheck`), with an e-mail when it finds a problem:

```routeros
/system/scheduler
add interval=1w30s name=BraidBalanceStartCall on-event=BraidBalanceStart policy=ftp,read,write,policy,test,sniff start-date=1970-01-01 start-time=01:00:00
add interval=1w30s name=BraidScrubStartCall on-event=BraidScrubStart policy=ftp,read,write,policy,test,sniff start-date=1970-01-01 start-time=02:00:00
add interval=2m name=BraidBalanceStatusCheckCall on-event=BraidBalanceStatus policy=ftp,read,write,policy,test,sniff start-time=startup
add interval=2m name=BraidScrubStatusCheckCall on-event=BraidScrubStatus policy=ftp,read,write,policy,test,sniff start-time=startup
add interval=30s name=BraidHealthCheckCall on-event=BraidHealthCheck policy=ftp,read,write,policy,test,sniff start-time=startup
add interval=2m name=BraidReplaceStatusCheckCall on-event=BraidReplaceStatus policy=ftp,read,write,policy,test,sniff start-time=startup

/system/script
add dont-require-permissions=no name=BraidScrubStart owner=admin policy=ftp,read,write,policy,test,sniff source=":global btrfsscrubstatuscheck;\
    \nif (\$btrfsscrubstatuscheck != \"started\") do={\
    \n  :set \$btrfsscrubstatuscheck (\$btrfsscrubstatuscheck \"started\");\
    \n  foreach i in=[/disk/btrfs/filesystem/find] do={ /disk/btrfs/filesystem/scrub-start \$i;\
    \n    :local temp [ /disk/btrfs/filesystem/get value-name=label \$i;]\
    \n    /log/info message=\"INFO: Btrfs scrub process started on  \$temp\";\
    \n    :delay 3; \
    \n  }\
    \n}\
    \n"
add dont-require-permissions=no name=BraidBalanceStart owner=admin policy=ftp,read,write,policy,test,sniff source=":global btrfsbalancestatuscheck;\
    \nif (\$btrfsbalancestatuscheck != \"started\") do={\
    \n:set \$btrfsbalancestatuscheck (\$btrfsbalancestatuscheck \"started\");\
    \n:local percentage;\
    \n:set \$percentage (\$percentage 50);\
    \n  foreach i in=[/disk/btrfs/filesystem/find] do={ /disk/btrfs/filesystem/balance-start data-usage=\$percentage \$i;\
    \n    :local temp [ /disk/btrfs/filesystem/get value-name=label \$i;]\
    \n    /log/info message=\"INFO: Btrfs balance process started on  \$temp\";\
    \n    :delay 3; \
    \n  }\
    \n}"
add dont-require-permissions=no name=BraidBalanceStatus owner=admin policy=ftp,read,write,policy,test,sniff source=":global btrfsbalancestatuscheck;\
    \nif (\$btrfsbalancestatuscheck = \"started\") do={\
    \n:local arraycnt [/disk/btrfs/filesystem/print count-only as-value];\
    \n:local counter [:set \$counter (\$counter 0)];\
    \n:local counterdiff [:set \$counterdiff (\$counterdiff 0)];\
    \n  foreach i in=[/disk/btrfs/filesystem/find] do={ \
    \n    :local barray [ /disk/btrfs/filesystem/get value-name=balance-status  \$i;]\
    \n    :local temp [ /disk/btrfs/filesystem/get value-name=label \$i;]\
    \n    if ( \$barray != \"done\" and \$btrfsbalancestatuscheck = \"started\") do={\
    \n        /log/info message=\"INFO: Btrfs current balance status on  \$temp is \$barray\";\
    \n    }\
    \n    if ( \$barray = \"done\" and \$btrfsbalancestatuscheck = \"started\") do={\
    \n      :set \$counter (\$counter +1);\
    \n      :set \$counterdiff (\$arraycnt - \$counter);\
    \n      if (\$counterdiff =1) do={\
    \n        /log/info message=\"INFO: Btrfs balancing already done on \$counter arrays\";\
    \n      }\
    \n    }\
    \n    if ( \$counter = \$arraycnt) do={\
    \n      /log/info message=\"INFO: Btrfs array balance status on  \$temp is \$barray \";\
    \n      :set \$btrfsbalancestatuscheck (\$btrfsbalancestatuscheck \"done\");\
    \n    }\
    \n  } \
    \n}"
add dont-require-permissions=no name=BraidScrubStatus owner=admin policy=ftp,read,write,policy,test,sniff source=":global btrfsscrubstatuscheck;\
    \nif (\$btrfsscrubstatuscheck = \"started\") do={\
    \n:local arraycnt [/disk/btrfs/filesystem/print count-only as-value];\
    \n:local counter [:set \$counter (\$counter 0)];\
    \n:local counterdiff [:set \$counterdiff (\$counterdiff 0)];\
    \n  foreach i in=[/disk/btrfs/filesystem/find] do={ \
    \n    :local barray [ /disk/btrfs/filesystem/get value-name=scrub-status  \$i;]\
    \n    :local temp [ /disk/btrfs/filesystem/get value-name=label \$i;]\
    \n    if ( \$barray != \"done\" and \$btrfsscrubstatuscheck = \"started\") do={\
    \n      /log/info message=\"INFO: Btrfs current scrub status on  \$temp is \$barray\";\
    \n    }\
    \n    if ( \$barray = \"done\" and \$btrfsscrubstatuscheck = \"started\") do={\
    \n      :set \$counter (\$counter +1);\
    \n      :set \$counterdiff (\$arraycnt - \$counter);\
    \n      if (\$counterdiff =1) do={\
    \n        /log/info message=\"INFO: Btrfs scrubbing already done on \$counter arrays\";\
    \n      }\
    \n    }\
    \n    if ( \$counter = \$arraycnt ) do={\
    \n      /log/info message=\"INFO: Btrfs array scrub status on  \$temp is \$barray \";\
    \n      :set \$btrfsscrubstatuscheck (\$btrfsscrubstatuscheck \"done\");\
    \n    }\
    \n  } \
    \n}"
add dont-require-permissions=no name=BraidReplaceStatus owner=admin policy=ftp,read,write,policy,test,sniff source=":global btrfsreplacestatuscheck;\
    \nif (\$btrfsreplacestatuscheck = \"started\") do={\
    \n:local arraycnt [/disk/btrfs/filesystem/print count-only as-value];\
    \n:local counter [:set \$counter (\$counter 0)];\
    \n:local counterdiff [:set \$counterdiff (\$counterdiff 0)];\
    \n  foreach i in=[/disk/btrfs/filesystem/find] do={ \
    \n    :local barray [ /disk/btrfs/filesystem/get value-name=replace-status  \$i;]\
    \n    :local temp [ /disk/btrfs/filesystem/get value-name=label \$i;]\
    \n    :local multipleprofiles [ /disk/btrfs/filesystem/get value-name=spaces \$i; ]\
    \n    if ( \$barray ~ \"working\" and \$btrfsreplacestatuscheck = \"started\") do={\
    \n      /log/info message=\"INFO: Btrfs current replace status on  \$temp is \$barray\";\
    \n    }\
    \n    if ( \$barray ~ \"done\" and \$btrfsreplacestatuscheck = \"started\" and \$multipleprofiles~\"single\" ) do={\
    \n      /log/info message=\"INFO: Braid balance after replace-device  started on  \$temp\";\
    \n         if (\$btrfsbalancestatuscheck!=\"started\") do={\
    \n             /disk/btrfs/filesystem/balance-start \$temp;\
    \n             :set \$btrfsbalancestatuscheck (\$btrfsbalancestatuscheck \"started\");\
    \n         }\
    \n    }\
    \n    if ( \$barray = \"done\" and \$btrfsreplacestatuscheck = \"started\") do={\
    \n      :set \$counter (\$counter +1);\
    \n      :set \$counterdiff (\$arraycnt - \$counter);\
    \n      if (\$counterdiff =1) do={\
    \n        /log/info message=\"INFO: Btrfs replace already done on \$counter arrays\";\
    \n      }\
    \n    }\
    \n    if ( \$counter = \$arraycnt ) do={\
    \n      /log/info message=\"INFO: Btrfs array replace status on  \$temp is \$barray \";\
    \n      :set \$btrfsreplacestatuscheck (\$btrfsreplacestatuscheck \"done\");\
    \n    }\
    \n  } \
    \n}\
    \n:set \$btrfsreplacestatuscheck (\$btrfsreplacestatuscheck \"started\");"
add dont-require-permissions=no name=BraidHealthCheck owner=admin policy=ftp,read,write,policy,test,sniff source="foreach i in=[/disk/btrfs/filesystem/find] do={ \
    \n:local sysadmin; \
    \n\
    \n:set  \$sysadmin \"<servername@domain.tld>\";\
    \n\
    \n:local temp [ /disk/btrfs/filesystem/get value-name=label \$i;]\
    \n:local haserror [/disk/btrfs/filesystem/get value-name=about \$i; ]\
    \n:local hasmissing [ /disk/btrfs/filesystem/get value-name=devs \$i; ]\
    \n:local hasmultiprofile [ /disk/btrfs/filesystem/get value-name=spaces \$i; ]\
    \n:local replacestatus [ /disk/btrfs/filesystem/get value-name=replace-status \$i; ]\
    \n:local multiplediskarray [:len [/disk/btrfs/filesystem/find where label=\$temp and dev-ids~\"2\"];]\
    \n\
    \n  if ( \$hasmissing~\"missing\" and ([:len \$replacestatus]=0)) do= {\
    \n    /log/info message=\"ERROR: BtrfsHealthCheck found missing array member on \$temp\";\
    \n    /tool/e-mail/send to= \$sysadmin  subject=([/system/identity/get name].\" BtrfsHealthCheck found missing array member\") body=(\"Btrfs array where found missing array member on \" .\$temp . \"   \");\
    \n   :delay 19; \
    \n  }\
    \n\
    \n  if ( \$multiplediskarray > 0 and \$hasmultiprofile~\"single\") do= {\
    \n    /log/info message=\"ERROR: BtrfsHealthCheck found multiprofile on \$temp array. To start balance process, run  /disk/btrfs/filesystem/balance-start \$temp command \";\
    \n    /tool/e-mail/send to= \$sysadmin  subject=([/system/identity/get name].\" BtrfsHealthCheck found multiprofile on \" .\$temp. \" array.\") body=(\"Btrfs array where found with multiprofile status on \" .\$temp . \"To start balance process, run once\
    \_ /disk/btrfs/filesystem/balance-start \" .\$temp. \" command \");\
    \n   :delay 19; \
    \n  }  \
    \n\
    \n  if (([:len \$haserror]) > 0 ) do= {\
    \n    /log/info message=\"ERROR: BtrfsHealthCheck found errors on \$temp\";\
    \n    /tool/e-mail/send to= \$sysadmin  subject=([/system/identity/get name].\" BtrfsHealthCheck found errors\") body=(\"Btrfs array where found errors on \" .\$temp . \"   \");\
    \n    :delay 20; \
    \n  }\
    \n}\
    \n"
```

You also need to adjust e-mail server settings on your RouterOS device:

```routeros
/tool/e-mail
set from=<raidcheck@domain.tld> port=587 server=smtp.domain.com tls=starttls
```

:::warning
Make sure you adjust the e-mail settings with the required settings on your e-mail server. Remember to adjust the e-mail address in the script above.

:::
