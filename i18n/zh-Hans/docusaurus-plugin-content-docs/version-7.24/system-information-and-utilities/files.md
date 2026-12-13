---
title: "Files"
description: 'The File menu in MikroTik RouterOS allows managing user space files, including creating/editing/deleting files and directories, viewing package details for .npk files, and storing critical files in the ''flash'' directory to persist after reboot. It supports file size up to 60KB and provides warnings about RAM disk behavior, write-back caching, and compressed file storage.'
tags:
  - 'file-management'
  - 'routeros-features'
  - 'storage'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/files
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T22:07:17.937Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

文件菜单显示路由器上的所有用户空间文件。可以新建文件或目录、编辑文件内容、删除文件或目录。如果上传了 RouterOS ".npk" 包，文件菜单还会显示该包的特定信息，例如架构、构建日期和时间等。

:::warning
可以读取和编辑最大 60KB 的文件内容。如需访问更大文件的内容，请参阅 [获取文件内容](/docs/system-information-and-utilities/files#get-or-read-file-contents) 一节。
:::

```ros
[admin@MikroTik] > /file/print detail 
 0 name=wireless-7.16.1-arm.npk type=package size=1924.1KiB last-modified=2024-11-25 13:14:28 package-name="wireless" package-version="7.16.1" package-build-time=2024-10-10 14:03:32 
   package-architecture="arm" 

 1 name=routeros-7.16.1-arm.npk type=package size=11.1MiB last-modified=2024-11-25 13:14:34 package-name="system" package-version="7.16.1" package-build-time=2024-10-10 14:03:32 
   package-architecture="arm" 

 2 name=flash type=disk last-modified=2024-11-25 13:12:10 

 3 name=flash/skins type=directory last-modified=2024-11-25 13:10:52 

 4 name=flash/skins/newskin.json type=.json file size=0 last-modified=2024-11-25 13:10:52 

 5 name=flash/filename type=file size=0 last-modified=2024-11-25 13:11:58 

 6 name=flash/directory_name type=directory last-modified=2024-11-25 13:12:10 

```

:::danger
如果设备的文件列表中存在名为 **"flash"** 的目录，那么希望在系统重启/断电后保留的文件必须存放在该目录中，因为该目录之外的内容都保存在 RAM 磁盘中，重启后会丢失。这不包括 .npk 升级文件，因为在系统丢弃 RAM 驱动器内容之前，升级过程会先应用这些文件。

**警告：** 对于配备 NAND 闪存的多核设备（例如 CCR 系列路由器、RB4011iGS），RouterOS 采用写回机制，会将文件更改缓存到 RAM 内存中，而不是立即写入闪存介质。文件更改会在确有必要时才存储到闪存中。写入可能延迟多达 40 秒。这有助于减少 CPU 周期，从而获得更好的性能。但是，当设备突然断电时，这可能导致出现空文件或零长度文件，因为文件尚未完全保存到闪存。

**警告：** 请注意，在某些情况下，RouterOS 可能会压缩文件以占用更少的磁盘空间。在这种情况下，**File** 菜单中仍会显示原始文件大小。但是，在 **Resource** 菜单中，您可能会发现可用空间比预期更多。

这是正常现象，因为计算 free-hdd-space 值时使用的是压缩后的文件大小。
:::

## 属性 {#properties}

| Property | Description |
| :-- | :-- |
| **contents** (*string*; Default: ) | The actual content of the file |
| <strong>creation-time</strong> (<em>time</em>) <br/><br/><strong>Warning:</strong> Until RouterOS 7.16 <br/> | A time when the file was created <br/> |
| **last-modified** (*time*) | The time when the file was created or last modified. Introduced instead of <strong>creation-time</strong> in RouterOS 7.16. <br/> |
| **name** (*string*) | Name of the file |
| **package-architecture** (*string*) | Architecture that the package is built for. Applies only to RouterOS ".npk" files |
| **package-built-time** (*string*) | A time when the package was built. Applies only to RouterOS ".npk" files |
| **package-name** (*string*) | Name of the installable package. Applies only to RouterOS ".npk" files |
| **package-version** (*string*) | A version of the installable package. Applies only to RouterOS ".npk" files |
| **size** (*integer*) | File size in bytes |
| **type** (*string*) | Type of the file. For folders, the file type is the *directory* |

## File operations

### Create new file or directory

To create a new file or directory:

```ros
[admin@MikroTik] > /file/add name=/flash/filename type=file           
[admin@MikroTik] > file add name=/flash/directory_name type=directory 
```

### Get or read file contents

Using the *get* command, it is possible to retrieve file contents only from files up to 60KB in size. For accessing contents of larger files, use the command *read*. The result is returned as an array.

For example:

```routeros
[admin@MikroTik] > :put [/file/get text.txt contents]
123456

[admin@MikroTik] > /file/read file=text.txt offset=2 chunk-size=3    
  data: 345
```

#### Menu specific properties

| Property | Description |
| :-- | :-- |
| **chunk-size** (*integer [1..32768]*; Default: ) | Chunk size that will be read from file |
| **offset** (*integer;*Default:) | Specifies offset where to start reading file |

### Head or tail a file

Using head and tail functions you can output the first or the last n lines of file contents.

For example:

```routeros
/file/head test.txt n=3 numbered 
 1: 1
 2: 2
 3: 3
```

#### Menu specific properties

| Property | Description |
| :-- | :-- |
| **n** (*integer [1..1000]*; Default: ) | Number of lines to be printed. |
| **numbered** | The presence of the option in the command will add a line number in front of each line. |

### Copy a file or directory

Using a copy command you can clone a file or directory.

For example:

```routeros
/file/copy test1.txt name=dir1/test1copy.txt
/file/copy dir1 name=dir2
/file/print 
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME                TYPE       SIZE  LAST-MODIFIED      
0 dir1                directory        2026-03-17 09:52:08
1 dir2                directory        2026-03-17 09:52:14
2 test1.txt           .txt file     0  2026-03-17 09:51:43
3 dir1/test1copy.txt  .txt file     0  2026-03-17 09:52:08
4 dir2/test1copy.txt  .txt file     0  2026-03-17 09:52:14
```
