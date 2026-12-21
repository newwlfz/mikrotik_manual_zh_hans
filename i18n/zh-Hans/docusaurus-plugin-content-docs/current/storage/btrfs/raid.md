---
sidebar_key: "storage/btrfs/raid"
sidebar_position: 2
title: "Btrfs RAID"
description: "本页提供在 RouterOS 中设置 Btrfs RAID 阵列的分步操作说明，涵盖磁盘准备、格式化、添加设备、平衡数据、扩展阵列、更换成员以及确保 RAID 配置文件一致。"
tags:
  - 'btrfs'
  - 'storage'
  - 'raid'
source: https://manual.mikrotik.com/docs/storage/btrfs/raid
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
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
   在此示例中，磁盘称为 `<disk-name-1>`、`<disk-name-2>`、`<disk-name-3>` 和 `<disk-name-4>`。请将这些占位符替换为实际的磁盘名称。
   :::

2. 将其中一个磁盘（本示例中为 `<disk-name-1>`）格式化为 Btrfs：  

   ```routeros
   /disk/format <disk-name-1> file-system=btrfs
   ```

3. 使用以下命令查看 Btrfs 磁盘的当前状态：  

   ```routeros
   /disk/btrfs/filesystem/print
   ```

   :::info
   如果磁盘上已有 RAID，且为简化配置希望删除过时配置，可使用 `/disk/format <disk-name-x> file-system=wipe-quick` 擦除磁盘。当 `/disk/btrfs/filesystem/print` 下存在不需要的条目时，此操作很有用。
   :::
4. 为方便起见，为 Btrfs 磁盘添加标签：  

   ```routeros
   /disk/btrfs/filesystem/set [find where devs=<disk-name-1>] label=BtrfsRAID
   ```

5. 将其他磁盘添加到现有 Btrfs 磁盘：  

   ```routeros
   /disk/btrfs/filesystem/add-device [find where devs=<disk-name-1>] device=<disk-name-2>
   /disk/btrfs/filesystem/add-device [find where devs=<disk-name-1>] device=<disk-name-3>
   /disk/btrfs/filesystem/add-device [find where devs=<disk-name-1>] device=<disk-name-4>
   ```

6. 启动 Btrfs balance 进程，将文件系统转换为 RAID10：  

   ```routeros
   /disk/btrfs/filesystem/balance-start [find where label=BtrfsRAID] data-profile=raid10 metadata-profile=raid1c4 system-profile=raid1c4
   ```

   :::info
   `data-profile`、`metadata-profile` 和 `system-profile` 有多种可能的配置。对于 RAID10 阵列，`system-profile` 和 `metadata-profile` 均应使用 `raid1c3` 或 `raid1c4`。`raid1c4` 配置文件会在不同磁盘上存储 4 份数据副本。这样可提高数据冗余度，但会占用更多磁盘空间。
   :::

   :::danger
   不支持 Btrfs RAID5 和 RAID6。如需此类 RAID 配置，请使用[常规 RAID](/docs/storage/btrfs/raid)。请注意，将[常规 RAID](/docs/storage/btrfs/raid) 与 Btrfs 一起使用时，将无法防止位衰减。
   :::

   :::warning
   对于大多数使用场景，将 `metadata-profile` 设置为与 `system-profile` 相同的值。避免为这两个配置文件使用不同的值。
   :::
7. 对其他磁盘设置 `mount-filesystem=no`，防止文件重复显示：  

   ```routeros
   /disk/set <disk-name-2> mount-filesystem=no
   /disk/set <disk-name-3> mount-filesystem=no
   /disk/set <disk-name-4> mount-filesystem=no
   ```

8. 为简化操作，也可以更改挂载点的名称：  

   ```routeros
   /disk/set <disk-name-1> mount-point-template=BtrfsRAID
   ```

9. 新建的 Btrfs-RAID 阵列现在可以通过 `/BtrfsRAID/` 文件夹访问。

## 在 Btrfs RAID 阵列中更换磁盘 {#replacing-a-disk-in-a-btrfs-raid-array}

如果磁盘发生故障，或需要更换现有 Btrfs RAID 阵列中的磁盘，请按以下步骤操作：

1. 请务必确认需要更换的正确磁盘。使用 `/disk/print detail` 和 `/disk/blink` 确定正确的磁盘。假设故障磁盘为 `disk2`。
2. 取出故障磁盘：  

   ```routeros
   /disk/eject disk2
   ```

3. 物理移除故障磁盘。
4. 打印当前 Btrfs RAID 阵列的状态：  

   ```routeros
   /disk/btrfs/filesystem/print
   ```

5. 在命令输出中查找缺失磁盘的 `DEV-ID`：  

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
   本例中，缺失磁盘的 `DEV-ID` 为“2”。
   :::
6. 插入新磁盘。
7. 确定新磁盘的名称：  

   ```routeros
   /disk/print
   ```

   :::info
   在这种情况下，新磁盘的名称为 `disk3`
   :::
8. 运行以下命令以替换 Btrfs RAID 阵列中的磁盘：  

   ```routeros
   /disk/btrfs/filesystem/replace-device device-to-remove-id=2 device-to-add=disk3 BtrfsRAID
   ```

   :::warning
   请务必将正确的 `device-to-remove-id` 设置为之前确定的 `DEV-ID`！
   :::

   :::info
   [`replace-device`](/docs/cli-reference/disk/btrfs/filesystem/replace-device) 适用于缺失（已弹出）或未挂载的设备。如果源磁盘状态正常且仍处于挂载状态，请先卸载它（`/disk/set <disk> mount-filesystem=no`），否则该命令会失败并提示 `could not unmount <disk>`。可在 `replace-status` 中跟踪进度；使用 [`replace-cancel`](/docs/cli-reference/disk/btrfs/filesystem/replace-cancel) 停止操作。
   :::
9. 检查替换状态，并确保 `REPLACE-STATUS` 已标记为 `done`。  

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
   确保 Btrfs RAID 阵列中 `data`、`system` 或 `meta` 的 Btrfs 配置文件不存在不一致。所需的配置文件取决于你的具体设置。对于 RAID1 设置，通常希望这些配置文件保持一致；但在 RAID10 设置中，这些值可能不同。在任何 RAID 设置中，`data`、`system` 或 `meta` 都不应使用 `single` 配置文件。
   :::

### 使用 add-device 和 remove-device 更换磁盘 {#replace-a-disk-with-add-device-and-remove-device}

还可以通过两个步骤更换磁盘：先将新磁盘添加到文件系统，然后移除旧磁盘。Btrfs 会将已移除磁盘上的数据迁移到其余磁盘，并保留原有配置文件。对于缺失的磁盘，通过其 `DEV-ID` 将其移除：

```routeros
/disk/btrfs/filesystem/add-device [find where label=BtrfsRAID] device=disk3
/disk/btrfs/filesystem/remove-device [find where label=BtrfsRAID] device-id=2
```

对于仍然存在的磁盘，使用 `device=<disk-name>` 代替 `device-id`。之后在 `/disk/btrfs/filesystem/print` 中检查 `spaces`：所有 chunk 均具有原有的配置文件，并分布在新的一组磁盘上。

## 扩展 Btrfs-RAID {#expanding-btrfs-raid}

Btrfs 是一种在线文件系统，可通过向 RAID 添加更多成员轻松扩展。

### 向 RAID 添加额外成员 {#adding-additional-members-to-the-raid}

添加磁盘可同时提升容量和冗余能力。例如，可以将 [第一节](/docs/storage/btrfs/raid#two-disk-btrfs-raid-raid1) 中的双盘 RAID1 阵列扩展为四盘 RAID10 阵列。整个过程中数据始终保持在线：

1. 将新磁盘添加到文件系统。[`add-device`](/docs/cli-reference/disk/btrfs/filesystem/add-device) 会按磁盘的完整容量将其注册，但此时尚不会向其中迁移任何数据：  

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

   所有 chunk 仍位于前两块磁盘上。
2. 将 profile 转换为 RAID10。balance 会按新的 profile 重写每个 chunk，并将数据分散到全部四块磁盘上：  

   ```routeros
   /disk/btrfs/filesystem/balance-start [find where label=BtrfsRAID] data-profile=raid10 metadata-profile=raid1c4 system-profile=raid1c4
   ```

3. **重要：**检查 `spaces` 的输出中是否有使用先前配置文件的残留块。配置文件转换可能会在旧配置文件中遗留块：  

   ```text
   data,raid10:1.44GB pcie5:1.44GB pcie6:1.44GB pcie1:1.44GB pcie2:1.44GB, used:0%
   data,raid1:872MB pcie1:872MB pcie2:872MB, used:0%
   system,raid1c4:33.6MB pcie5:33.6MB pcie6:33.6MB pcie1:33.6MB pcie2:33.6MB, used:0%
   meta,raid1c4:268MB pcie5:268MB pcie6:268MB pcie1:268MB pcie2:268MB, used:0%
   ```

   :::danger
   例如，如果在输出中发现 `data,raid1:872MB` 与 `data,raid10:...` 同时出现，请再次执行 `/disk/btrfs/filesystem/balance-start` 命令，直到每个 `data`、`system` 和 `meta` 块都具有目标配置文件。在此之前，该阵列对这些块不具备 RAID10 冗余。
   :::

   期望状态为每种数据类型仅使用一个配置文件：  

   ```text
   data,raid10:1.94GB pcie5:1.94GB pcie6:1.94GB pcie1:1.94GB pcie2:1.94GB, used:2%
   system,raid1c4:33.6MB pcie5:33.6MB pcie6:33.6MB pcie1:33.6MB pcie2:33.6MB, used:0%
   meta,raid1c4:268MB pcie5:268MB pcie6:268MB pcie1:268MB pcie2:268MB, used:0%
   ```

4. 为新添加的磁盘设置 `mount-filesystem=no`，以防止文件重复显示：  

   ```routeros
   /disk/set <disk-name-3> mount-filesystem=no
   /disk/set <disk-name-4> mount-filesystem=no
   ```

新的配置文件一旦完成平衡，可用容量就会随之增加：由四块相同磁盘组成的 RAID10 阵列可容纳的数据量是之前两块磁盘 RAID1 阵列的两倍。在此期间，文件始终可以访问。

## 使用 Braid 脚本监控阵列 {#monitor-the-array-with-the-braid-scripts}

以下脚本每周启动一次平衡和擦洗（scrub），在日志中报告进度，并每 30 秒检查一次阵列是否存在成员缺失、错误以及 `single` 配置文件（`BraidHealthCheck`）；发现问题时会发送电子邮件：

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

你还需要调整 RouterOS 设备上的电子邮件服务器设置：

```routeros
/tool/e-mail
set from=<raidcheck@domain.tld> port=587 server=smtp.domain.com tls=starttls
```

:::warning
请确保按照电子邮件服务器上的要求调整电子邮件设置。记得调整上方脚本中的电子邮件地址。
:::
