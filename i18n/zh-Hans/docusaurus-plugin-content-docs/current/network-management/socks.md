---
sidebar_key: "network-management/socks"
title: "SOCKS"
description: "RouterOS 中的 SOCKS 代理服务器：启用服务器，通过访问列表限制可以使用它的对象，使用用户对客户端进行身份验证，并监控活动的代理连接。"
tags:
  - 'socks'
  - 'access-control'
  - 'proxy'
source: https://manual.mikrotik.com/docs/network-management/socks
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

SOCKS 是用于 TCP 连接的代理协议。支持 SOCKS 的应用程序连接到代理，指明其想要访问的目标，由代理建立连接并转发数据。由于连接由代理建立，能够访问代理的应用程序便可以使用原本会被防火墙规则阻止的目标，同时你可以在一个地方统一控制允许哪些客户端和哪些目标。SOCKS 适用于任何基于 TCP 的协议，例如 HTTP、FTP 或 SSH。

当 [Device-mode](../system-information-and-utilities/device-mode.md) 为 `home` 或 `basic` 时，SOCKS 服务器不可用。

RouterOS 包含一个 SOCKS 服务器（位于 `/ip/socks`，即本页所述内容）以及用于相反方向的 [Socksify](./socks/socksify.md) 服务：将防火墙规则选出的流量通过上游 SOCKS 服务器转发。

<DocCardList />

## Enable the server

该服务器默认禁用。设置协议 `version` 并启用它：

```ros
/ip/socks/set version=5 enabled=yes
```

默认的 `version=4` 仅接受 SOCKS4 客户端；SOCKS5 客户端会被拒绝。若需支持 SOCKS5 客户端，请选择 `5`；密码认证同样需要版本 5。

使用这些设置后，服务器会在路由器的所有地址上监听 TCP 端口 1080。在添加访问列表规则之前，任何能访问该端口的人都可以使用代理。

## 访问列表 {#access-list}

**子菜单：** `/ip/socks/access`

访问列表控制服务器接受哪些请求。规则按顺序检查，由第一条匹配的规则决定。未匹配任何规则的请求会被**允许**；空列表允许所有请求。若要使用限制性列表，请在末尾添加一条 `deny` 规则：

```ros
/ip/socks/access/add src-address=192.168.0.0/24 action=allow
/ip/socks/access/add action=deny
```

除了地址和端口之外，`dst-address` 还接受域名；只有按名称请求目标地址的客户端才会匹配该域名。

:::warning
使用访问列表或防火墙规则保护代理。开放的 SOCKS 代理会让任何人都能通过路由器转发连接，例如滥用它发送垃圾邮件。
:::

## 用户与认证 {#users-and-authentication}

**子菜单：** `/ip/socks/users`

使用 `/ip/socks/set auth-method=password` 时，客户端必须使用列表中用户的用户名和密码进行认证；当不存在用户时，连接会被拒绝。认证采用 SOCKS5 用户名/密码方式：

```ros
/ip/socks/set version=5 auth-method=password
/ip/socks/users/add name=alice password=s3cret
```

新建用户默认处于启用状态。密码不会显示在 `print` 输出中：

```ros
[admin@MikroTik] /ip/socks/users> print
Columns: NAME, ONLY-ONE
# NAME      ONLY-ONE
0 alice     no
```

## 监控连接 {#monitor-connections}

**子菜单：** `/ip/socks/connections`

该只读列表显示服务器当前中继的连接，包括客户端地址、请求的目标地址和字节计数器。`user` 列显示已认证用户（如有）：

```ros
[admin@MikroTik] /ip/socks/connections> print detail
0  src-address=192.168.0.2:59264 dst-address=198.51.100.8:21 type=out
   tx=103 rx=737 user=alice
```

## 应用示例：通过 SOCKS 服务器使用 FTP {#application-example-ftp-through-the-socks-server}

你的网络 192.168.0.0/24 通过地址为 203.0.113.104 和 192.168.0.1 的路由器进行伪装，且防火墙阻止直接访问 FTP：

```ros
[admin@MikroTik] /ip/firewall/nat> print
0   chain=srcnat action=masquerade src-address=192.168.0.0/24
[admin@MikroTik] /ip/firewall/filter> print
0   chain=forward action=drop protocol=tcp src-address=192.168.0.0/24
    dst-port=21
```

为允许客户端 192.168.0.2 通过代理访问 198.51.100.8 上的 FTP 服务器，请启用服务器并添加访问规则：允许客户端连接 FTP 服务器的 21 端口，并允许其向该服务器发起被动数据连接（高位端口），然后拒绝其他所有流量：

```ros
[admin@MikroTik] /ip/socks> set enabled=yes version=5
[admin@MikroTik] /ip/socks> print
                  enabled: yes
                     port: 1080
  connection-idle-timeout: 2m
          max-connections: 200
                      vrf: main
                  version: 5
              auth-method: none
[admin@MikroTik] /ip/socks> access/add src-address=192.168.0.2 dst-address=198.51.100.8 dst-port=21 action=allow
[admin@MikroTik] /ip/socks> access/add src-address=192.168.0.2 dst-address=198.51.100.8 dst-port=1024-65535 action=allow
[admin@MikroTik] /ip/socks> access/add action=deny
[admin@MikroTik] /ip/socks> access/print
0   src-address=192.168.0.2 dst-address=198.51.100.8 dst-port=21 action=allow

1   src-address=192.168.0.2 dst-address=198.51.100.8 dst-port=1024-65535 action=allow

2   action=deny
```

传输进行期间，控制连接和被动数据连接会显示在上一节所述的连接列表中。

将 FTP 客户端配置为使用 SOCKS，地址为路由器地址 192.168.0.1，TCP 端口为 1080。
