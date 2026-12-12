---
title: "用户"
description: "MikroTik RouterOS 用户管理页面详细说明了用户身份验证（通过本地或 RADIUS 服务器）、密码复杂度设置、用于定义访问权限的用户组策略，以及路由器用户数据库属性，包括登录地址、无活动时的操作和密码管理。"
tags:
  - 'user-management'
  - 'radius'
  - 'user-groups'
source: https://manual.mikrotik.com/docs/7.24/authentication-authorization-accounting/user
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "用户"
translated_at: "2026-12-12T11:49:33.698Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 摘要 {#summary}

MikroTik RouterOS 的路由器用户功能用于管理通过任意管理工具连接到路由器的用户。用户通过本地数据库或指定的 RADIUS 服务器进行身份验证。每个用户都会分配到一个用户组，用户组表示该用户的权限。组策略是各个策略项的组合。

如果用户身份验证通过 RADIUS 执行，则应预先配置 [RADIUS](/docs/authentication-authorization-accounting/radius) 客户端。

## 用户设置 {#user-settings}

settings 子菜单可用于控制路由器用户的密码复杂度要求。

| 属性 | 说明 |
| :-- | :-- |
| **minimum-password-length** (*integer*; 0..4294967295; Default: ) | 指定用户密码的最小字符长度 |
| **minimum-categories** (*integer*; 0..4; Default: ) | 指定密码的复杂度要求，类别包括 <em>大写字母、小写字母、数字、符号。</em><br/> |

## 用户组 {#user-groups}

路由器用户组提供了一种便捷方式，可为不同的用户类别分配不同的权限和访问权限。

### 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **name**（*string*；默认值：） | 用户组名称 |
| **policy**（*local \| telnet \| ssh \| ftp \| reboot \| read \| write \| policy \| test \| winbox \| password \| web \| sniff \| sensitive \| api \| rest-api \| romon*；默认值：**none**） | 允许的策略列表： <br/> 登录策略： <br/><ul><li>local - 授予通过控制台本地登录权限的策略</li><li>telnet - 授予通过 telnet 远程登录权限的策略</li><li>ssh - 授予通过安全外壳协议远程登录权限的策略</li><li>web - 授予通过 WebFig 远程登录权限的策略。</li><li>winbox - 授予通过 WinBox 和带宽测试身份验证远程登录权限的策略</li><li>password - 授予更改当前登录用户密码（本人密码）权限的策略 </li><li>api - 授予通过 API 访问路由器权限的策略。</li><li>rest-api - 授予通过 REST API 访问路由器权限的策略。</li><li>ftp - 授予通过 FTP 远程登录的完整权限。允许读取/写入/删除文件，并与路由器之间传输文件。应与 read/write 策略一起使用。</li><li>romon - 授予连接 RoMon 服务器权限的策略。</li></ul> 配置策略： <br/><ul><li>reboot - 允许重启路由器的策略</li><li>read - 授予对路由器配置的读取权限的策略。允许执行所有不改变路由器配置的控制台命令。不影响 FTP</li><li>write - 授予对路由器配置的写入权限的策略，但用户管理除外。该策略不允许读取配置，因此请务必同时启用 read 策略</li><li>policy - 授予用户管理权限的策略。应与 write 策略一起使用。还允许查看其他用户创建的全局变量（还需要 “test” 策略）。允许设计 <a href="/docs/management-tools/webfig#skins" rel="nofollow">皮肤</a>（还需要 “sensitive” 策略）。</li><li>test - 授予运行 ping、traceroute、bandwidth-test、wireless scan、snooper、fetch、email 和其他测试命令权限的策略</li><li>sensitive - 授予更改 “hide sensitive” 选项的权限；如果禁用此策略，则不显示敏感信息。</li><li>sniff - 授予使用数据包嗅探工具、torch 工具和流量生成器权限的策略。</li></ul> |
| **skin**（*name*；默认值：**default**） | 用于 WebFig 的皮肤 |

### 默认组 {#default-groups}

共有三个无法删除的默认系统组：

```ros
[admin@MikroTik] > /user/group/print 
0 name="read" policy=local,telnet,ssh,reboot,read,test,winbox,password,web,sniff,sensitive,api,romon,rest-api,!ftp,!write,!policy skin=default 

1 name="write" policy=local,telnet,ssh,reboot,read,write,test,winbox,password,web,sniff,sensitive,api,romon,rest-api,!ftp,!policy skin=default 

2 name="full" policy=local,telnet,ssh,ftp,reboot,read,write,policy,test,winbox,password,web,sniff,sensitive,api,romon,rest-api skin=default 
```

请注意，即使是 "*read*" 组也包含 *sensitive*、*reboot* 和其他重要策略，这意味着不应将该组授予不受信任的用户。对于真正受限的组，请创建自定义组并定义具体的策略。所有组都可以执行文件操作。策略项名称前的感叹号 "!" 表示 NOT。

## 路由器用户 {#router-users}

路由器用户数据库存储关于路由器管理人员的信息，例如用户名、密码、允许的访问地址和组。

### 属性 {#properties-1}

| 属性 | 说明 |
| :-- | :-- |
| **address**（*IP/mask \| IPv6 prefix*；默认值：） | 允许用户登录的主机或网络地址 |
| **group**（*string*；默认值：） | 用户所属组的名称 |
| **inactivity-policy**（*lockscreen* \| *logout* \| *none*；默认值：***none***） | 指定无活动时执行的操作：logout（用户将被注销）或 lockscreen（会话将被锁定，需要输入密码才能继续）。仅适用于 CLI 会话。 |
| **inactivity-timeout**（*time*；默认值：***10min***） | 指定超时时间，超过后用户将被注销或会话将被锁定。最小超时为 1 分钟，最大超时为 24 小时。仅适用于 CLI 会话。 |
| **name**（*string*；默认值：） | 用户名。必须以字母数字字符开头和结尾，但可以包含“\_”、“.”、“#”、“-”和“@”符号。但是，用户名中禁止使用“\*”符号。 |
| **password**（*string*；默认值：） *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用户密码。如果未指定，则留空（登录时按 <kbd>Enter</kbd>）。它符合 Unix 密码的标准特征，可包含字母、数字、“\*”和“\_”符号。 |
| **last-logged-in**（*time and date*；默认值：**""**） | 只读字段。用户上次登录的时间和日期。 |

### Actions

现有路由器用户可执行的操作。

| 操作 | 说明 |
| :-- | :-- |
| **password** | 用于更改用户密码的选项。 |
| **expire-password** | 使用户密码过期；下次登录时，路由器将提示更改密码。 |

### 备注 {#notes}

有一个预定义用户，拥有完全访问权限：

```ros
[admin@MikroTik] /user> print
Flags: X - disabled
# NAME GROUP ADDRESS LAST-LOGGED-IN
0 ;;; system default user
admin full 0.0.0.0/0 2010-12-08 16:19:24

```

始终应至少保留一个拥有完全访问权限的用户。如果该拥有完全访问权限的用户是唯一的一个，则无法将其删除。

## 监控活跃用户 {#monitoring-active-users}

```ros
/user/active/print
```

 该命令显示当前活跃用户及其各自的统计信息。

### 属性 {#properties-2}

所有属性均为只读。

| 属性 | 说明 |
| :-- | :-- |
| **address** (*IP/IPv6 address/MAC address*) | 用户访问路由器时所使用的主机 IP/IPv6/MAC 地址。 |
| **group** (*string*) | 用户所属的组。 |
| **name** (*string*) | 用户名。 |
| **radius** (*true \| false*) | 用户是否通过 RADIUS 服务器认证。 |
| **via** (*telnet \| ssh \| winbox \| api \| rest-api \| web \| ftp* ) | 用户的访问方式 |
| **by-romon**(MAC address) | RoMON 代理的 MAC 地址 |
| **when** (*time*) | 用户登录的时间和日期。 |

### 请求注销 {#request-logout}

使用 request logout 功能可以关闭活动会话。

```routeros
 /user/active/request-logout ACTIVE_USER_SESSION_NUMBER
```

## 远程 AAA {#remote-aaa}

路由器用户远程 AAA 可通过 RADIUS 服务器实现路由器用户认证和计费。仅当本地用户数据库中找不到所需用户名时，才会查询 RADIUS 用户数据库。

### 属性 {#properties-3}

| 属性 | 说明 |
| :-- | :-- |
| **accounting** (*yes \| no*；默认值：**yes**) | 是否应向 RADIUS 服务器发送登录、注销的计费信息。带宽使用统计不属于 `/user` 计费的一部分。 |
| **exclude-groups** (*组名列表*；默认值：) | Exclude-groups 由不允许用于经 RADIUS 认证的用户的组组成。如果 RADIUS 服务器提供了此列表中指定的组，则将改用 default-group。这样可防止权限提升：某个用户（没有策略权限）可以更改 RADIUS 服务器列表、搭建自己的 RADIUS 服务器，并 <br/>以 admin 身份登录。 |
| **default-group** (*字符串*；默认值：**read**) | 通过 RADIUS 服务器认证的用户默认使用的用户组。 |
| **interim-update** (*时间*；默认值：**0s**) | Interim-Update 时间间隔 |
| **use-radius** (*yes \|no*；默认值：**no**) | 启用通过 RADIUS 进行的用户认证。 |

:::info
如果使用 RADIUS，则需要在 RADIUS 服务器中启用 CHAP 支持，WinBox 才能正常工作。
:::

## SSH 密钥 {#ssh-keys}

 此菜单允许导入用于 SSH 认证的私钥和公钥。

:::warning
默认情况下，如果已为用户添加 SSH 密钥，则不允许该用户通过密码使用 SSH 登录。详情请参阅 [SSH](/docs/management-tools/ssh) 页面。
:::

### 公钥 {#public-keys}

该菜单用于导入（或添加）并列出已导入的公钥。公钥用于在使用 SSH 密钥登录路由器时验证另一台设备的身份。

:::info
支持 PEM、PKCS#8 或 OpenSSH 格式的 RSA、Ed25519 和 Ed25519-sk 密钥。
:::

| 属性 | 说明 |
| :-- | :-- |
| **user** (read-only*)* | 已分配该 SSH 密钥的系统用户 |
| **info** (read-only*)* | 密钥信息 |
| **key-type** (read-only*)* | 密钥类型 |
| **bits** (read-only*)* | 密钥长度 |
| **fingerprint** (read-only*)* | 以 SHA256（Base64）格式表示的密钥指纹 |

#### 导入 SSH 公钥 {#import-public-ssh-key}

导入 SSH 公钥时，必须指定密钥文件以及将分配该 SSH 密钥的系统用户；此外，也可以指定密钥所有者。

| 属性 | 说明 |
| :-- | :-- |
| **user** (*string*; Default: ) | 已分配该 SSH 密钥的系统用户 |
| **key-owner** (*string*) | SSH 密钥所有者 |
| **public-key-file** (*string*) | 路由器根目录中包含公钥的文件名 |

#### 添加 SSH 公钥 {#add-public-ssh-key}

可以*添加* SSH 公钥（粘贴 SSH 密钥字符串）；必须提供密钥字符串，以及该 SSH 密钥所分配到的系统用户。

:::note
仅可*添加* OpenSSH 格式的密钥
:::

| 属性 | 说明 |
| :-- | :-- |
| **user** (*string*; 默认值：) | 该 SSH 密钥分配到的系统用户 |
| **key** (*string*) | 公钥 |

### 私钥 {#private-keys}

该菜单用于导入并列出已导入的私钥。私钥用于在使用 SSH 密钥登录另一台设备时验证路由器身份。

导入私钥时，可以指定 key-owner。

:::info
支持 PEM 或 PKCS#8 格式的 RSA 和 Ed25519 密钥。
:::

| 属性 | 说明 |
| :-- | :-- |
| **user** (*string*; Default: ) | 已分配该 SSH 密钥的系统用户 |
| **key-owner** (*string*) | SSH 密钥所有者 |
| **key-type** (read-only*)* | 密钥类型 |
| **bits** (read-only*)* | 密钥长度 |

#### 导入 SSH 私钥 {#import-private-ssh-key}

导入 SSH 私钥时，必须指定密钥文件以及该 SSH 密钥要分配到的系统用户，还可以提供密钥口令并指定密钥所有者。

| 属性 | 说明 |
| :-- | :-- |
| **user** (*string*; Default: ) | 已分配该 SSH 密钥的系统用户 |
| **key-owner** (*string*) | SSH 密钥所有者 |
| **passphrase** *(string) [sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 密钥文件口令 |
| **private-key-file** (*string*) | 路由器根目录中包含私钥的文件名 |
