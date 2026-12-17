---
title: "SMB"
description: "RouterOS 内置 SMB 服务器，用于通过 SMB/CIFS 协议共享文件，支持 SMB2.1、3.0 和 3.1.1。用户可通过 /ip/smb、/ip/smb/shares 和 /ip/smb/users 配置服务器设置、共享和用户权限。Storage 软件包还提供 SMB 客户端，用于将远程共享挂载为磁盘。"
tags:
  - 'smb'
source: https://manual.mikrotik.com/docs/7.25/storage/smb
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T08:43:47.904Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterOS 内置 **SMB 服务器**，用于与网络客户端共享路由器上的文件夹。此外，[Storage 软件包](/docs) 还增加了 **SMB 客户端**，允许 RouterOS 将远程 SMB 共享挂载为磁盘。

## SMB server

**子菜单：** `/ip/smb` **所需软件包：** `system`

SMB 服务器为路由器上已配置的文件夹提供文件共享访问权限，允许网络客户端通过 SMB/CIFS 协议浏览、读取、写入和管理存储在路由器存储介质上的文件。这使路由器可作为简单的网络附加存储（NAS）设备，用于在本地网络中共享文件、备份数据或路由器配置备份文件。

:::warning
RouterOS 仅支持 SMB2.1、SMB3.0 和 SMB3.1.1。由于存在安全漏洞，不支持 SMB1。

SMIPS 设备不支持 SMB。
:::

添加第一个共享后，服务器会自动启动（`enabled=auto` 为默认值；相关设置请参阅 [`/ip/smb`](/docs/cli-reference/ip/smb)），也可以将其限制为特定接口并重命名。

### Shares

**Sub-menu:** `/ip/smb/shares`

[`/ip/smb/shares`](/docs/cli-reference/ip/smb/shares) 用于配置可通过 SMB 访问的共享名称和目录。如果配置中指定的目录不存在，将自动创建。可通过 `valid-users` / `invalid-users` 限制对单个共享的访问，通过 `require-encryption` 强制加密（建议 macOS 客户端使用），并通过 `read-only` 设置只读访问。

### Users

**Sub-menu:** `/ip/smb/users`

[`/ip/smb/users`](/docs/cli-reference/ip/smb/users) 用于设置可访问路由器 SMB 共享的用户。每个用户都有一个名称、一个密码，以及一个对所有共享生效的 `read-only` 限制（默认值：yes）。系统会自动创建一个默认的 `guest` 用户，该用户默认处于禁用状态。

### 示例 {#example}

要让 SMB 服务能够访问 RouterOS 文件夹，请按以下步骤操作：

创建用户。

```ros
/ip/smb/users/add read-only=no name=mtuser password=mtpasswd
```

- 添加共享文件夹。

```ros
/ip/smb/shares/add directory=backup name=backup
```

- 启用 SMB 服务：

```ros
#this step is optional, as the default is "enabled=auto"
/ip/smb/set enabled=yes
```

现在查看结果：

- 检查常规服务设置。

```ros
/ip/smb/print
      enabled: yes
        status: enabled
        domain: MSHOME
       comment: MikrotikSMB
    interfaces: all
```

- SMB 用户设置

```ros
/ip/smb/users/print
Flags: X - DISABLED; * - DEFAULT; r - READ-ONLY
Columns: NAME, PASSWORD
#     NAME    PASSWORD
0 X*r guest          
1     mtuser  mtpasswd
```

- 最后是 SMB 共享设置。

```ros
/ip/smb/shares/print
Flags: X - DISABLED; * - DEFAULT
Columns: NAME, DIRECTORY, REQUIRE-ENCRYPTION
#    NAME    DIRECTORY  REQUIRE-ENCRYPTION
;;; default share
0 X* pub     /pub       no               
1    backup  backup     no
```

现在，可以进行其他配置更改，例如禁用默认用户和共享等。

## SMB client

**子菜单：** `/disk` **所需软件包：** [Storage 软件包](/docs)

Storage 软件包添加了一个 SMB 客户端，可将远程 SMB 共享挂载为路由器上的本地磁盘。该软件包目前支持 SMB2.1、SMB3.0 和 SMB3.1.1 协议版本（由于存在安全漏洞，不支持 SMB1）。

### 配置示例 {#configuration-example}

```ros
/disk/add smb-address=10.155.145.11 smb-share=share1 smb-user=user smb-password=password type=smb
```

挂载后的共享会作为磁盘出现在 `/file` 中，并可像其他磁盘一样进行管理。
