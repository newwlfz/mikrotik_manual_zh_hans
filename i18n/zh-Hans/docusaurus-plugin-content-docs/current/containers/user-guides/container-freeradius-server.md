---
sidebar_key: "containers/user-guides/container-freeradius-server"
sidebar_position: 2
title: "Container - FreeRADIUS 服务器"
description: "在 RouterOS Container 中运行 FreeRADIUS 服务器，添加 RADIUS 客户端和用户，然后使用该用户登录路由器。"
tags:
  - 'radius'
  - 'container'
  - 'freeradius'
source: https://manual.mikrotik.com/docs/containers/user-guides/container-freeradius-server
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "Container - FreeRADIUS 服务器"
---

## 简介 {#introduction}

借助 Container，RouterOS 可以运行原本需要网络中单独设备或机器才能运行的服务器。

[RADIUS](../../authentication-authorization-accounting/radius.md)（Remote Authentication Dial-In User Service）让 RouterOS 能够对照中央服务器检查用户名和密码，例如用于 [PPP](../../mobile-networking/ppp.md)、[PPPoE](../../virtual-private-networks/pppoe.md)、[L2TP](../../virtual-private-networks/l2tp.md)、HotSpot 和路由器登录。本指南在路由器的 Container 中运行 [FreeRADIUS](https://www.freeradius.org/) 服务器，添加一个用户，并使用该用户登录路由器。

镜像为 [Docker Hub 上的 freeradius/freeradius-server](https://hub.docker.com/r/freeradius/freeradius-server)。查看其 [tags](https://hub.docker.com/r/freeradius/freeradius-server/tags) 以了解所支持的架构；`alpine` 标签体积更小，且使用的配置路径与本指南不同。

## 摘要 {#summary}

请先阅读 [Container](../../containers.md) 指南，尤其是[免责声明](../../containers.md#disclaimer)和[要求](../../containers.md#requirements)：必须安装 `container` 软件包，并在 device-mode 中启用容器。

该镜像下载约需 90 MB，解压后占用空间更大，因此本示例将其解压到外部磁盘 `disk1`。

:::warning

本指南展示的是用于测试的基础配置。其他选项请参阅 [FreeRADIUS 文档](https://www.freeradius.org/documentation/)。在生产环境中使用该服务器之前，请使用强度高的密钥和密码，并在不使用 debug 模式的情况下运行服务器。
:::

## Container 配置 {#container-configuration}

### 网络 {#networking}

为 Container 添加 veth 接口：

```routeros
/interface/veth/add name=veth3 address=172.20.0.2/24 gateway=172.20.0.1
```

为 Container 创建网桥，为其分配地址，并将 veth 接口添加到其中：

```routeros
/interface/bridge/add name=freeradius
/ip/address/add address=172.20.0.1/24 interface=freeradius
/interface/bridge/port/add bridge=freeradius interface=veth3
```

路由器从网桥地址 `172.20.0.1` 向服务器发送 RADIUS 请求。

如果 Container 需要访问互联网，请为其出站流量添加 NAT：

```routeros
/ip/firewall/nat/add chain=srcnat action=masquerade src-address=172.20.0.0/24
```

### Image

本示例从 Docker Hub 下载镜像（见 [Registry](../../containers.md#registry)）；也可以从 [.tar](../../containers.md#option-b-import-image-from-pc) 文件导入。设置下载镜像的解压目录：

```routeros
/container/config/set tmpdir=disk1/pull
```

添加 Container：

```routeros
/container/add remote-image=freeradius/freeradius-server:latest \
    interface=veth3 root-dir=disk1/freeradius logging=yes cmd="-X" \
    name=freeradius
```

`cmd="-X"` 以调试模式启动 FreeRADIUS：它会将每个请求及其结果写入日志，有助于你配置服务器。

RouterOS 下载并解压镜像。使用 `/container/print` 检查进度；解压完成后，Container 状态为 `stopped`。

### 启动 Container {#start-the-container}

```routeros
/container/start [find where name=freeradius]
```

启用 Container 日志记录后，[日志](../../diagnostics-monitoring-and-troubleshooting/log.md) 中会显示服务器启动信息（`/log/print where topics~"container"`，部分行已省略）：

```text
2026-11-24 07:11:43 container,info,debug freeradius: FreeRADIUS Version 3.2.10 
 2026-11-24 07:11:44 container,info,debug freeradius: Listening on auth address * port 1812 bound to server default
 2026-11-24 07:11:44 container,info,debug freeradius: Listening on acct address * port 1813 bound to server default
 2026-11-24 07:11:44 container,info,debug freeradius: Ready to process requests
```

## 服务器配置 {#server-configuration}

服务器的配置文件位于 Container 根目录下的 `disk1/freeradius/etc/freeradius`。使用 SFTP 下载这些文件（必须启用 SSH [服务](../../system-information-and-utilities/services.md)），编辑后再上传回去。本指南会修改两个文件：

- `clients.conf` - 可向服务器发送请求的 RADIUS 客户端（如路由器等设备）；
- `mods-config/files/authorize` - 用户。

下载这两个文件：

```shell
sftp admin@192.168.88.1
sftp> cd disk1/freeradius/etc/freeradius
sftp> ls
README.rst          certs               clients.conf        dictionary          
experimental.conf   hints               huntgroups          mods-available      
mods-config         mods-enabled        panic.gdb           policy.d            
proxy.conf          radiusd.conf        sites-available     sites-enabled       
templates.conf      trigger.conf        users               
sftp> get clients.conf
sftp> cd mods-config/files
sftp> get authorize
sftp> exit
```

### 客户端 {#clients}

`clients.conf` 自带许多注释示例；所有选项请参阅 [FreeRADIUS 文档](https://wiki.freeradius.org/config/Configuration-files)。在本示例中，将其内容替换为：

```text
client router {
    ipaddr = 172.20.0.1
    secret = Example-secret-1
}
```

- `ipaddr` - 路由器发送请求所使用的地址，即网桥地址。服务器会忽略来自未列出地址的请求。
- `secret` - 共享密钥，必须与路由器上 RADIUS 条目的 `secret` 一致。请使用较长的随机字符串。

### Users

在 `authorize` 中，找到用户 `bob` 对应的被注释掉的行：

```text
#bob	Cleartext-Password := "hello"
```

移除 `#` 并设置密码；其余行保持不变：

```text
bob	Cleartext-Password := "Example-pass-1"
```

这会添加用户 `bob`。要添加更多用户，请按相同格式添加更多行。

### 上传文件 {#upload-the-files}

将这两个文件上传到下载它们时所在的文件夹：

```shell
sftp admin@192.168.88.1
sftp> cd disk1/freeradius/etc/freeradius
sftp> put clients.conf
sftp> cd mods-config/files
sftp> put authorize
sftp> exit
```

重启 Container 以加载新配置：

```routeros
/container/restart [find where name=freeradius]
```

## 使用 RADIUS 用户登录 {#log-in-with-a-radius-user}

将服务器添加到路由器的 RADIUS 客户端，用于路由器登录，并使用 `clients.conf` 中的密钥：

```routeros
/radius/add service=login address=172.20.0.2 secret="Example-secret-1"
```

使路由器登录使用 RADIUS：

```routeros
/user/aaa/set use-radius=yes
```

使用 SSH、WinBox 或 WebFig 以 `bob` 身份登录路由器。要从路由器自身的终端进行测试，请通过 SSH 连接到路由器的某个地址；首次连接时，确认主机密钥，然后输入 bob 的密码：

```routeros
/system/ssh 172.20.0.1 user=bob
```

在 bob 的会话中，列出经 RADIUS 认证的会话：

```routeros
/user/active/print proplist=name,via,group where radius
```

```text
Flags: R - RADIUS
Columns: NAME, VIA, GROUP
#   NAME  VIA  GROUP
0 R bob   ssh  read 
```

`R` 标志表示该会话已通过 RADIUS 认证。`bob` 属于 `read` 组，即 `/user/aaa` 的 `default-group`，因为服务器未针对该用户发送组信息。关于如何在服务器上设置组，以及 RADIUS 账户登录路由器时需要注意的事项，请参阅[使用 RADIUS 账户登录路由器](../../authentication-authorization-accounting/radius.md#log-in-to-the-router-with-radius-accounts)。

Container 日志显示了请求与应答：

```text
2026-11-24 07:12:37 container,info,debug freeradius: (0) Received Access-Request Id 0 from 172.20.0.1:37287 to 172.20.0.2:1812 length 152
2026-11-24 07:12:37 container,info,debug freeradius: (0) Sent Access-Accept Id 0 from 172.20.0.2:1812 to 172.20.0.1:37287 length 197
```

## 故障排除 {#troubleshooting}

使用 `cmd="-X"` 时，Container 日志会显示服务器拒绝或忽略请求的原因。

路由器的地址不在 `clients.conf` 中；服务器不应答，登录在 RADIUS 超时后失败：

```text
 2026-11-24 07:22:15 container,info,debug freeradius: Ignoring request to auth address * port 1812 bound to server default from unknown client 172.20.0.1 port 51256 proto udp
```

路由器上的 `secret` 与 `clients.conf` 不匹配；服务器不应答，`/radius/monitor` 会统计超时次数：

```text
 2026-11-24 07:12:49 container,info,debug freeradius: Dropping packet without response because of error: Received packet from 172.20.0.1 with invalid Message-Authenticator!  (Shared secret is incorrect.) (from client router)
```

密码错误；服务器拒绝登录：

```text
 2026-11-24 07:12:55 container,info,debug freeradius: (7) mschap: ERROR: MS-CHAP2-Response is incorrect
 2026-11-24 07:12:56 container,info,debug freeradius: (7) Sent Access-Reject Id 5 from 172.20.0.2:1812 to 172.20.0.1:52158 length 121
```

如需在路由器侧进行更多检查，请参阅 RADIUS 页面中的[检查与故障排查](../../authentication-authorization-accounting/radius.md#check-and-troubleshoot)。

本指南使用的命令，请参阅 [`/container`](../../cli-reference/container.md)、[`/container/config`](../../cli-reference/container/config.md)、[`/radius`](../../cli-reference/radius.md) 和 [`/user/aaa`](../../cli-reference/user/aaa.md)。
