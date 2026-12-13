---
title: "Btrfs maintenance"
description: 'This page covers Btrfs maintenance tasks including periodic scrubbing to detect and correct data corruption in RAID arrays, balancing to optimize storage space usage, and creating snapshots for data recovery. It provides recommended intervals, example commands, and warnings about storage device health.'
tags:
  - 'btrfs'
  - 'raid'
  - 'maintenance'
source: https://manual.mikrotik.com/docs/7.24/storage/btrfs/maintenance
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T21:08:49.953Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs/storage) 软件包。
:::

与其他功能丰富的文件系统类似，Btrfs 需要定期维护。本页介绍与 Btrfs 相关的常规任务。

## 定期执行 scrub {#periodic-scrubbing}

在 RAID 阵列中，数据存储在多个磁盘上，或者由多个磁盘保存用于重组数据的信息。在没有 RAID 的情况下，磁盘在极少数情况下可能会损坏数据中的几个字节，而你甚至可能不会察觉数据已经损坏。使用 RAID 阵列时，读取文件会将数据与其他副本进行比较（或在组装时校验），并在数据损坏时发出提醒。使用[常规 RAID](/docs/storage/raid) 时，例如在 RAID1 配置中，RAID 阵列无法判断文件的哪个副本是正确的，只会告知你已检测到数据损坏。使用 Btrfs RAID 时，你不仅能检测到数据损坏，还能通过校验和判断文件的哪个副本是正确的，并自动恢复。

scrub 是一种重新读取整个 RAID 阵列的过程，在 Btrfs RAID 中还会纠正数据损坏。尽管 Btrfs RAID 会在文件读取操作中纠正数据（例如，当你从 RouterOS 设备下载文件时），仍强烈**不**建议跳过 scrub。在极少数情况下，例如在 RAID1 配置中，两块磁盘的数据都可能已损坏，而 Btrfs RAID 可能无法恢复数据。为避免此类情况并保护重要数据，请考虑定期执行 scrub。

:::warning

检测到过多数据损坏通常表明存储设备发生故障。当发现大量数据损坏警告时，建议检查存储设备。
:::

运行 scrub 的间隔取决于具体使用场景。scrub 是一项对存储设备的高强度操作。它会重新读取整个 RAID 阵列并执行额外检查。在 scrub 期间，磁盘性能可能会明显下降，直到 scrub 完成。如果担心 scrub 期间的性能，可考虑降低 scrub 频率。如果更关注数据完整性，可考虑提高 scrub 频率。

- 摘要：用于检测并纠正数据损坏
- 建议间隔：1 周
- [完整示例](/docs/storage/btrfs/raid#creating-btrfs-raid-check)

示例命令：

```routeros
/disk/btrfs/filesystem/print
/disk/btrfs/filesystem/scrub-start 0
```

还可以使用以下命令取消 scrub：

```routeros
/disk/btrfs/filesystem/scrub-cancel
```

## 定期 balance {#periodic-balance}

在 Btrfs 中，数据存储在已分配的 chunk 中，这些 chunk 进而允许以块为单位存储数据。随着时间推移，由于各种数据操作，chunk 可能被部分填满，并以次优的方式分散在众多 chunk 之间。对 Btrfs 文件系统执行 balance，意味着重新排列这些 chunk 中的数据并回收未分配空间。由此可恢复 Btrfs 文件系统丢失的可用空间和性能。这与其他文件系统上的碎片整理操作有些相似。

balance 的一个重要参数是 `data-usage`。该过滤器会阻止 balance 处理使用率高于特定百分比的 chunk。例如，`data-usage=50` 只处理已使用 50% 或更少的 chunk。可以用不同的值多次运行 balance 命令，从而缩短每次 balance 操作所需的时间。根据可用空间的多寡以及上次 balance 之后数据的写入方式，balance 可能是高负载任务，因此，分别使用不同的 `data-usage` 值运行 balance 命令，可缩短因密集磁盘读写而导致性能下降的时间窗口，从而让你从中受益。

如果需要单独运行 balance 命令，应使用 `data-usage` 值 25、50、75 和 90。不建议超过 90%。对大多数用户而言，无需单独运行 balance 命令，每个间隔运行一次且 `data-usage` 为 50% 即可。

- 摘要：用于恢复可用空间并提升性能。
- 建议间隔：每月两次。
- 建议 `data-usage`：50。
- [工作示例](/docs/storage/btrfs/raid#creating-btrfs-raid-check)。

示例命令：

```routeros
/disk/btrfs/filesystem/print
/disk/btrfs/filesystem/balance-start data-usage=50 0
```

也可以使用以下命令取消 balance：

```routeros
/disk/btrfs/filesystem/balance-cancel
```

## 定期快照 {#periodic-snapshots}

快照可用于按固定间隔保存文件的更改。当数据以可靠的间隔复制时，快照最为有用，这样你随时都能把数据恢复到之前的状态。下面是一个可直接使用的脚本，用于创建定期快照：

```routeros
/system/scheduler
add interval=1d name=BraidSnapshotStartCall on-event=BraidSnapshotStart policy=ftp,read,write,policy,test,sniff start-date=1970-01-01 start-time=23:15:00
add interval=1d name=BraidSnapshotCleanUpStartCall on-event=BraidSnapshotCleanUpStart policy=ftp,read,write,policy,test,sniff start-date=1970-01-01 start-time=23:00:00
add interval=3m name=SystemBackupStartCall on-event=SystemBackupStart policy=ftp,read,write,policy,test,sniff start-time=startup

/system/script
add dont-require-permissions=no name=SystemBackupStart owner=admin policy=ftp,read,write,policy,test,sniff source=":global systembackupstatuscheck;\
    \n:global systembackupdirectoryname; \
    \n:local sysadmin;\
    \n\
    \n:set \$sysadmin ( \$sysadmin \"servername@domain.tld\" );\
    \n:set \$systembackupdirectoryname (\$systembackupdirectoryname \"Braid17-20/@system-backup/\");\
    \n\
    \n if (\$systembackupstatuscheck != \"started\") do={\
    \n         :set \$systembackupstatuscheck (\$systembackupstatuscheck \"started\");\
    \n               :local datentime ([/system/clock/get date].\"-\".[/system/clock/get time]);\
    \n               :local servername ([/system/identity/get name]);\
    \n               /system/backup/save name=\"\$systembackupdirectoryname\$servername-\$datentime\";\
    \n\
    \n        :set \$systembackupstatuscheck (\$systembackupstatuscheck \"done\");\
    \n} else={\
    \n         /log/info message=\"ERROR: Cannot create  \$systembackupdirectoryname\$servername-\$datentime. Set manually :set systembackupstatuscheck (systembackupstatuscheck \\\"done\\\");\";\
    \n}\
    \n"
add dont-require-permissions=no name=BraidSnapshotStart owner=admin policy=ftp,read,write,policy,test,sniff source=":global btrfssnapshotstatuscheck;\
    \n:global snapshotdirectoryname; \
    \n:local maxusedspace;\
    \n:local sysadmin;\
    \n\
    \n:set \$maxusedspace ( \$maxusedspace 80 );\
    \n:set \$sysadmin ( \$sysadmin \"<servername@domain.tld>\" );\
    \n:set \$snapshotdirectoryname (\$snapshotdirectoryname \"@snapshots\");\
    \n\
    \n if (\$btrfssnapshotstatuscheck != \"started\") do={\
    \n         :set \$btrfssnapshotstatuscheck (\$btrfssnapshotstatuscheck \"started\");\
    \n         foreach i in=[/disk/btrfs/filesystem/find] do={ \
    \n           :local temp [ /disk/btrfs/filesystem/get value-name=label \$i;]\
    \n           :local valueofusedspace [/disk/print count-only where use>=\$maxusedspace and fs-label=\$temp];\
    \n           if ( \$valueofusedspace=0) do={\
    \n            foreach j in=[/disk/btrfs/subvolume/find  where fs=\$temp and top-level!=\$snapshotdirectoryname and fullname!=\$snapshotdirectoryname ] do={\
    \n               :local parentvar [ /disk/btrfs/subvolume/get value-name=name \$j; ];\
    \n               :local datentime ([/system/clock/get date].\"-\".[/system/clock/get time]);\
    \n                  /disk/btrfs/subvolume/add read-only=yes fs=\"\$temp\" parent=\"\$parentvar\" name=\"\$snapshotdirectoryname/\$temp-\$parentvar-\$datentime\";\
    \n                   /log/info message=\"INFO: Braid snapshot created for  \$temp subvolume \$parentvar snapshotname  \$snapshotdirectoryname/\$temp-\$parentvar-\$datentime\";\
    \n                :delay 1;\
    \n            }\
    \n          } else={\
    \n                   /log/info message=\"ERROR: Snapshot was not created for safety reason.  Braid array \$temp used space exceeded \$maxusedspace %. Add more disks or cleanup storage.\"; \
    \n                   /tool/e-mail/send to= \$sysadmin  subject=([/system/identity/get name].\" ERROR: Braid snapshot was not created \") body=(\"Snapshot was not created for safety reason.  Braid array \" .\$temp. \" used space exceeded \" .\$max\
    usedspace. \" % Add more disks or cleanup storage. \" );\
    \n          }\
    \n\
    \n          :delay 3; \
    \n         }\
    \n        :set \$btrfssnapshotstatuscheck (\$btrfssnapshotstatuscheck \"done\");\
    \n}\
    \n"
add dont-require-permissions=no name=BraidSnapshotCleanUpStart owner=admin policy=ftp,read,write,policy,test,sniff source=":global btrfssnapshotcleanupstatuscheck;\
    \n:global snapshotdirectoryname; \
    \n:local maxsnapshotstokeep;\
    \n:local maxdaysoldsnapshotstokeep;\
    \n:local sysadmin;\
    \n\
    \n:set \$maxsnapshotstokeep ( \$maxsnapshotstokeep 10);\
    \n:set \$maxdaysoldsnapshotstokeep (\$maxdaysoldsnapshotstokeep \"10d\");\
    \n:set \$sysadmin ( \$sysadmin \"<servername@domain.tld>\" );\
    \n:set \$snapshotdirectoryname (\$snapshotdirectoryname \"@snapshots\");\
    \n\
    \n if (\$btrfssnapshotcleanupstatuscheck != \"started\") do={\
    \n         :set \$btrfssnapshotcleanupstatuscheck (\$btrfssnapshotcleanupstatuscheck \"started\");\
    \n         foreach i in=[/disk/btrfs/filesystem/find] do={ \
    \n           :local temp [ /disk/btrfs/filesystem/get value-name=label \$i;]\
    \n           :local currenttimestamp; :set  \$currenttimestamp ( \$currenttimestamp [/system/clock/get date ] );\
    \n          :set  \$currenttimestamp ( \$currenttimestamp  -\$maxdaysoldsnapshotstokeep);\
    \n            foreach j in=[/disk/btrfs/subvolume/find  where fs=\$temp and top-level=\$snapshotdirectoryname ] do={\
    \n               :local parentname [ /disk/btrfs/subvolume/get value-name=name \$j;];\
    \n               :local parentsubvol [ /disk/btrfs/subvolume/get value-name=parent \$j; ];\
    \n               :local creationtimeofsnapshot; :set \$creationtimeofsnapshot (\$creationtimeofsnapshot [/disk/btrfs/subvolume/get value-name=creation-time \$j; ]);\
    \n               :local countparentsnapshots;  :set \$countparentsnapshots (\$countparentsnapshots [/disk/btrfs/subvolume/print count-only  where fs=\$temp and top-level=\$snapshotdirectoryname and parent=\$parentsubvol]);\
    \n               if ([:len \$parentsubvol]=0) do={\
    \n                   :local parentfullname [ /disk/btrfs/subvolume/get value-name=fullname \$j;];\
    \n                    /log/info message=\"INFO: SnapshotCleanup found snapshot of completely deleted subvolume. Location of snapshot \$temp/\$snapshotdirectoryname/\$parentname. This can only be removed manually.\";\
    \n               } else={\
    \n                if (\$currenttimestamp>=\$creationtimeofsnapshot or  \$countparentsnapshots>\$maxsnapshotstokeep ) do={\
    \n                   /log/info message=\"INFO: Braid snapshot  \$snapshotdirectoryname/\$parentname deleted. SnapshotCleanUp keeps  \$maxsnapshotstokeep snapshots or snapshots not older than \$maxdaysoldsnapshotstokeep days.\";\
    \n                  /disk/btrfs/subvolume/remove \$parentname;\
    \n                :delay 1;\
    \n               }\
    \n             }\
    \n            }\
    \n          :delay 3; \
    \n         }\
    \n        :set \$btrfssnapshotcleanupstatuscheck (\$btrfssnapshotcleanupstatuscheck \"done\");\
    \n}\
    \n"
```

## 可用空间 {#free-space}

在 Btrfs 中，由于数据以数据块（chunk）的形式存储，确保有足够的可用空间非常重要：这不仅关系到常规维护任务能否正常执行，也关系到文件系统能否保持最佳性能。为确保 Btrfs 文件系统正常工作，请检查 Btrfs 文件系统上是否有足够的可用空间。可用空间的理想值为 10%，但不应让 Btrfs 文件系统的可用空间降到 5%。

- Summary: Do not allow the Btrfs file system to be full.
- Recommended free space: 5-10%.

## Example command

```routeros
/disk/btrfs/filesystem/print
```

:::tip

In case you require more space, consider adding the disk to a Btrfs RAID array with one or more disks.

:::
