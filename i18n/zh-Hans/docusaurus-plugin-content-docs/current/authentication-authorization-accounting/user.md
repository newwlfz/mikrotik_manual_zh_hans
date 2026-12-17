---
sidebar_key: "authentication-authorization-accounting/user"
sidebar_position: 7
title: "用户"
description: "RouterOS 用户管理：本地用户数据库、用户组和策略、密码复杂度与过期、会话不活动处理、SSH 密钥认证，以及管理登录的 RADIUS 认证与计帐。"
tags:
  - 'user-management'
  - 'radius'
  - 'user-groups'
source: https://manual.mikrotik.com/docs/authentication-authorization-accounting/user
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T12:44:42.589Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "用户"
---

`/user` 中的路由器用户功能用于管理通过管理工具访问路由器的账户：WinBox、WebFig、通过 SSH 或 Telnet 访问的控制台、API 和 REST API。RouterOS 使用本地用户数据库或 RADIUS 服务器对用户进行认证。每个用户只能属于一个用户组，该组的策略定义用户可在路由器上执行的操作。有关加固建议（每位管理员独立账户、密钥登录、服务限制），请参阅[保护路由器](/docs/getting-started/securing-your-router)。

## 创建用户 {#create-a-user}

默认配置包含一个用户 `admin`，属于 `full` 组。创建具有用户所需策略的组，然后添加用户：

```ros
/user/group/add name=managers policy=ssh,read,write,password
/user/add name=john group=managers password="StrongPass123!"
```

```ros
[admin@MikroTik] > /user/group/print where name=managers
4  name="managers"
   policy=ssh,read,write,password,!local,!telnet,!ftp,!reboot,!policy,!test,
      !winbox,!web,!sniff,!sensitive,!api,!romon,!rest-api skin=default
```

未列出的策略会从该组中撤销。密码可包含任意字符，包括空格和 UTF-8 字符。添加用户时，password 参数为必填项；显式设置为空密码（`password=""`）允许使用空密码登录。

将 `address` 设置为 IP 前缀，使用户只能从匹配的源地址登录：

```ros
/user/set john address=192.168.88.0/24
```

用户名可包含字母、数字以及字符 `_` `.` `#` `-` `@`，必须以字母或数字结尾，且不能以 `.` 或 `-` 开头。

有关全部用户属性，请参阅 CLI 参考中的 [`/user`](/docs/authentication-authorization-accounting/user)。

## 更改密码 {#change-a-password}

用户使用 `/password` 命令修改自己的密码，可在交互模式下修改，也可在一行命令中完成：

```ros
/password old-password=StrongPass123! new-password=NewStrongPass456 confirm-new-password=NewStrongPass456
```

用户所属的用户组必须包含 `password` 策略，否则命令会失败并提示“not enough permissions”。

管理员使用 `/user/set` 修改其他用户的密码：

```ros
/user/set john password="NewStrongPass456"
```

如需强制用户在下次登录时设置新密码，请将当前密码设为过期：

```ros
/user/expire-password john
```

```ros
[admin@MikroTik] > /user/print where name=john
Flags: E - EXPIRED
Columns: NAME, GROUP, ADDRESS, INACTIVITY-POLICY
#   NAME  GROUP     ADDRESS          INACTIVITY-POLICY
2 E john  managers  192.168.88.0/24  none
```

下次交互式登录时，路由器会要求用户设置新密码；管理员设置的新密码也会清除 `E` 标志。

通过 [`/user/settings`](/docs/cli-reference/user/settings) 中的复杂度设置强制使用更强的密码：`minimum-password-length` 和 `minimum-categories`（即密码必须包含数字、小写字母、大写字母和符号中的多少组）。

## 用户组 {#user-groups}

组用于向用户分配访问权限。完整的策略列表及每项策略授予的权限请参阅 [`/user/group`](/docs/authentication-authorization-accounting/docs/cli-reference/user/group)。

RouterOS 有三个无法删除的默认用户组：

```ros
[admin@MikroTik] > /user/group/print
0  name="read"
   policy=local,telnet,ssh,reboot,read,test,winbox,password,web,sniff,
      sensitive,api,romon,rest-api,!ftp,!write,!policy skin=default

1  name="write"
   policy=local,telnet,ssh,reboot,read,write,test,winbox,password,web,sniff,
      sensitive,api,romon,rest-api,!ftp,!policy skin=default

2  name="full"
   policy=local,telnet,ssh,ftp,reboot,read,write,policy,test,winbox,password,
      web,sniff,sensitive,api,romon,rest-api
```

:::warning
即使是 `read` 用户组也包含 `reboot` 和 `sensitive` 策略。不要将其分配给不受信任的用户；而应创建一个仅包含其所需策略的自定义用户组。
:::

在策略前加上感叹号 `!`，会从用户组中撤销该策略。

### 创建只读用户 {#create-a-read-only-user}

若要让他人查看配置而不做任何更改，请创建一个组，为其配置 `read` 策略以及该用户登录所用工具的策略，然后将该用户添加到该组中：

```ros
/user/group/add name=readonly policy=read,winbox,web,ssh
/user/add name=viewer group=readonly password="StrongPass123!"
```

该用户可以在 WinBox、WebFig 以及通过 SSH 查看配置。更改配置、重启、运行 ping 和 torch 等工具，以及使用 `/password` 更改自己的密码，都会失败并提示 `not enough permissions`。如果没有 `sensitive` 策略，该用户将无法查看密码：`/export show-sensitive` 会将其显示为 `*****`。

## 锁定或关闭非活动会话 {#lock-or-close-inactive-sessions}

为用户设置 `inactivity-timeout`（范围为 1 分钟至 24 小时）和 `inactivity-policy`，以处理空闲的控制台会话：

- `logout` 会关闭空闲会话，并显示消息“`<name>` was logged out due to inactivity”。
- `lockscreen` 会锁定会话，并要求输入用户密码才能恢复；<kbd>Control</kbd>+<kbd>D</kbd> 会关闭已锁定的会话。

## SSH keys

`/user/ssh-keys` 菜单存储分配给用户的 SSH 公钥，而 `/user/ssh-keys/private` 存储用于标识路由器自身的私钥；当路由器通过 SSH 连接其他设备时（例如使用 `/system/ssh` 或 `/tool/fetch`）会使用这些私钥。

:::warning
当为用户分配了 SSH 密钥后，SSH 将不再接受该用户的密码认证。支持的配置请参阅 [SSH](/docs/management-tools/ssh) 页面。
:::

将密钥文件上传到路由器，然后为用户导入：

```ros
/user/ssh-keys/import public-key-file=mykey.pub user=john info="john laptop"
```

```ros
[admin@MikroTik] > /user/ssh-keys/print where user=john
Columns: USER, KEY-TYPE, BITS, INFO
#  USER  KEY-TYPE  BITS  INFO
1  john  ed25519    256  john laptop
```

公钥导入支持 OpenSSH 单行格式、PKCS#1 PEM（`BEGIN RSA PUBLIC KEY`）和 PKCS#8/SPKI PEM（`BEGIN PUBLIC KEY`）文件。支持 RSA、Ed25519 以及 ECDSA 曲线 P-256、P-384 和 P-521。还可以直接使用 `/user/ssh-keys/add key="ssh-ed25519 AAAA..." user=john` 粘贴 OpenSSH 格式的密钥；密钥字符串末尾的注释将成为该密钥的 `info`。

对于 ECDSA 密钥，`KEY-TYPE` 显示曲线名称（`secp256r1`、`secp384r1` 或 `secp521r1`），而 `BITS` 保持为空。

私钥导入支持 PKCS#1 PEM（`BEGIN RSA PRIVATE KEY`）和 PKCS#8 文件，包括明文（`BEGIN PRIVATE KEY`）和加密（`BEGIN ENCRYPTED PRIVATE KEY`，需要 `passphrase` 参数）两种。PKCS#8 文件可包含 RSA、Ed25519 或位于 P-256、P-384 或 P-521 曲线上的 ECDSA 密钥：

```ros
/user/ssh-keys/private/import private-key-file=routerkey.pem user=john passphrase=keypass
```

OpenSSH 格式的私钥（`BEGIN OPENSSH PRIVATE KEY`）不被接受。有关所有属性，请参阅 CLI 参考中的 [`/user/ssh-keys`](/docs/cli-reference/user/ssh-keys) 和 [`/user/ssh-keys/private`](/docs/cli-reference/user/ssh-keys/private)。

:::info
公钥指数较弱（7 或更低）的 RSA 密钥仍可继续使用，但会在 `/user/ssh-keys` 和 `/user/ssh-keys/private` 的 print 输出中显示 `key uses insecure RSA public exponent!` 注释标记。请将此类密钥对替换为更强的密钥对。
:::

## RADIUS authentication

路由器用户的远程 AAA 会通过 RADIUS 服务器对管理登录进行认证，并向其发送计费记录。请先配置 RADIUS 客户端：添加一个带有 `service=login` 的 [`/radius`](/docs/authentication-authorization-accounting/radius) 条目，然后启用 [`/user/aaa`](/docs/cli-reference/user/aaa)。对于 RADIUS 服务器，任何装有 [User Manager](/docs/authentication-authorization-accounting/user-manager) 软件包的 RouterOS 均可使用：

```ros
# on the RADIUS server
/user-manager/set enabled=yes
/user-manager/router/add name=main address=192.168.88.24 shared-secret=radiusSecret
/user-manager/user/add name=john-remote password=JohnPass456

# on the router the users log in to
/radius/add service=login address=192.168.88.36 secret=radiusSecret
/user/aaa/set use-radius=yes
```

User Manager 默认允许每个用户一个并发登录（`shared-users`）；当第一个会话处于活动状态时，使用相同名称的第二次登录会被拒绝。

仅当用户名不存在于本地用户数据库时，才会查询 RADIUS；同名的本地用户始终优先。通过 RADIUS 认证的用户会获得 `default-group`（默认为 `read`），除非服务器发送的 `Mikrotik-Group` 属性指定了其他本地组（在 User Manager 中，请在用户上设置 `attributes="Mikrotik-Group:full"`）。`exclude-groups` 中列出的组绝不会从服务器接受，用户将改为获得 `default-group`。

活动的 RADIUS 认证会话会在 `/user/active/print` 中显示 `R`（radius）标志。

## 监控活动会话 {#monitor-active-sessions}

`/user/active/print` 显示已连接的管理会话：

```ros
[admin@MikroTik] > /user/active/print
Flags: R - RADIUS
Columns: WHEN, NAME, ADDRESS, VIA
#   WHEN                 NAME         ADDRESS        VIA
0 R 2026-09-25 09:32:20  john-remote  192.168.88.17  ssh
```

使用 `/user/active/remove` 关闭会话：

```ros
/user/active/remove [find name=john-remote]
```

有关会话属性，包括 `M`（by-romon）标志和完整的 `via` 列表，请参阅 [`/user/active`](/docs/cli-reference/user/active)。

## 技术细节 {#technical-details}

### 过期密码流程 {#expired-password-flow}

`/user/expire-password` 设置用户的 `E` 标志。下次交互登录时，路由器会显示“Change your password (Ctrl-C to skip)”，随后提示输入“new password”和“repeat new password”；两次输入不一致时会显示“New passwords do not match!”，并重复提示。按下 <kbd>Control</kbd>+<kbd>C</kbd> 可跳过更改。非交互会话（通过 SSH 执行命令）不会收到提示。为该用户设置新密码会清除该标志。

### RADIUS 认证和计费 {#radius-authentication-and-accounting}

- 转发到 RADIUS 的密码登录通过 MS-CHAPv2 进行认证（Access-Request 携带 `MS-CHAP-Challenge` 和 `MS-CHAP2-Response`）。
- 启用 `accounting=yes` 后，路由器在登录时发送 Accounting-Request（Start），在退出登录时发送 Accounting-Request（Stop）；`interim-update` 设置会话活动期间发送 Interim-Update 消息的间隔。管理会话的计费数据不包含带宽计数器。
- `radius` 日志主题显示交换的确切属性：`/system/logging/add topics=radius`。

## 阅读更多 {#read-more}

- [`/user`](/docs/authentication-authorization-accounting/user)、[`/user/settings`](/docs/cli-reference/user/settings)、[`/user/group`](/docs/authentication-authorization-accounting/docs/cli-reference/user/group)、[`/user/active`](/docs/cli-reference/user/active)、[`/user/aaa`](/docs/cli-reference/user/aaa)、[`/user/ssh-keys`](/docs/cli-reference/user/ssh-keys) 在 CLI 参考中
- [RADIUS 客户端](/docs/authentication-authorization-accounting/radius)
- [User Manager](/docs/authentication-authorization-accounting/user-manager)
- [SSH](/docs/management-tools/ssh)
