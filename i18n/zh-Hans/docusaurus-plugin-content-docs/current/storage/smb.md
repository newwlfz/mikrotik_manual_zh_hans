---
sidebar_key: "storage/smb"
sidebar_position: 11
title: "SMB"
description: "RouterOS 内置 SMB 服务器，用于通过 SMB/CIFS 协议共享文件，支持 SMB2.1、3.0 和 3.1.1。用户可通过 /ip/smb、/ip/smb/shares 和 /ip/smb/users 配置服务器设置、共享和用户权限。Storage 软件包还提供 SMB 客户端，用于将远程共享挂载为磁盘。"
tags:
  - 'smb'
source: https://manual.mikrotik.com/docs/storage/smb
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

RouterOS 内置 **SMB 服务器**，用于与网络客户端共享路由器上的文件夹；同时提供 **SMB 客户端**，可将远程 SMB 共享挂载为磁盘。两者都属于基础系统，无需 [Storage 软件包](/docs/storage)。

## SMB 服务器 {#smb-server}

**子菜单：** `/ip/smb` **所需软件包：** `system`

SMB 服务器为路由器上已配置的文件夹提供文件共享访问权限，允许网络客户端通过 SMB/CIFS 协议浏览、读取、写入和管理存储在路由器存储介质上的文件。这使路由器可作为简单的网络附加存储（NAS）设备，用于在本地网络中共享文件、备份数据或路由器配置备份文件。

:::warning
RouterOS 仅支持 SMB2.1、SMB3.0 和 SMB3.1.1。由于存在安全漏洞，不支持 SMB1。

SMIPS 设备不支持 SMB。
:::

添加第一个共享后，服务器会自动启动（`enabled=auto` 为默认值；相关设置请参阅 [`/ip/smb`](/docs/storage/smb)），也可以将其限制为特定接口并重命名。

### Shares

**Sub-menu:** `/ip/smb/shares`

[`/ip/smb/shares`](/docs/cli-reference/ip/smb/shares) 用于配置可通过 SMB 访问的共享名称和目录。如果配置中指定的目录不存在，将自动创建。可通过 `valid-users` / `invalid-users` 限制对单个共享的访问，通过 `require-encryption` 强制加密（建议 macOS 客户端使用），并通过 `read-only` 设置只读访问。

### Users

**Sub-menu:** `/ip/smb/users`

[`/ip/smb/users`](/docs/cli-reference/ip/smb/users) 用于设置可访问路由器 SMB 共享的用户。每个用户都有名称、密码以及适用于所有共享的 `read-only` 限制（默认值：yes）。系统会自动创建默认的 `guest` 用户；该用户无需密码即可对共享进行只读访问。除非网络中的任何人都可以读取共享，否则请禁用该用户。

### 示例 {#example}

要通过 SMB 共享路由器上的文件夹：

1. 创建用户：

   ```routeros
   /ip/smb/users/add read-only=no name=mtuser password=mtpasswd
   ```

2. 创建文件夹和共享。文件夹存在后，客户端即可打开该共享：

   ```routeros
   /file/add name=backup type=directory
   /ip/smb/shares/add directory=backup name=backup
   ```

3. 禁用 `guest` 用户，使只有 `mtuser` 可以打开该共享：

   ```routeros
   /ip/smb/users/disable guest
   ```

添加第一个共享后，服务器会启动（`enabled=auto`）；在任何情况下，执行 `/ip/smb/set enabled=yes` 都会启动服务器。检查设置：

```text
/ip/smb/print
     enabled: auto       
      status: enabled    
      domain: MSHOME     
     comment: MikrotikSMB
  interfaces: all
```

```text
/ip/smb/users/print
Flags: X - DISABLED; * - DEFAULT; r - READ-ONLY
Columns: NAME
#     NAME  
0 X*r guest 
1     mtuser
```

默认共享 `pub` 处于禁用状态：

```text
/ip/smb/shares/print
Flags: X - DISABLED; * - DEFAULT
Columns: NAME, DIRECTORY, REQUIRE-ENCRYPTION
#    NAME    DIRECTORY  REQUIRE-ENCRYPTION
0 X* pub     /pub       no                
1    backup  /backup    no
```

Linux 客户端使用如下命令连接，例如 `smbclient //192.168.88.1/backup -U mtuser`。SMB1 客户端无法连接。

## SMB 客户端 {#smb-client}

**Sub-menu:** `/disk`

SMB 客户端会将远程 SMB 共享作为磁盘挂载到路由器上。它支持 SMB2.1、SMB3.0 和 SMB3.1.1 方言；不支持 SMB1。

### 配置示例 {#configuration-example}

```routeros
/disk/add type=smb smb-address=10.0.2.2 smb-share=share1 \
    smb-user=smbu smb-password=<password>
```

该共享挂载为 `smb-<address>-<share>`，此处为 `smb-10-0-2-2-share1`，其文件与任何其他磁盘的文件一样显示在 `/file` 中。
