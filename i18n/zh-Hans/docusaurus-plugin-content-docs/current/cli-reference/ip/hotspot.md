---
sidebar_key: "cli-reference/ip/hotspot"
title: "hotspot"
source: https://manual.mikrotik.com/docs/cli-reference/ip/hotspot
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/hotspot
**类型：** 目录

`/ip/hotspot` 菜单列出路由器的 HotSpot 服务器。一个服务器运行在一个接口上。使用 [`/ip/hotspot/setup`](./hotspot/setup.md) 创建服务器及其所需的配置。请参阅 [HotSpot](../../authentication-authorization-accounting/hotspot-captive-portal.md) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">服务器已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">服务器无效，例如其接口不存在。</ArgTableRow>
<ArgTableRow arg="S" typ="HTTPS">服务器配置文件使用 `https` 登录方式。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">HotSpot 服务器的名称。</ArgTableRow>
<ArgTableRow arg="interface" typ="alt { interface: iface_enum
, interface: iface_enum
 }" mandatory="1">服务器运行所在的接口。若要服务多个端口，请使用网桥接口，而不是网桥端口。</ArgTableRow>
<ArgTableRow arg="address-pool" typ="enum (none) { none:0 }">用于客户端地址的 IP 池。服务器用它为自身地址不符合网络的客户端分配有效地址。`none` - 不更改客户端地址。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">来自 `/ip/hotspot/profile` 的服务器配置文件，包含登录方式、HTML 目录和 RADIUS 设置。</ArgTableRow>
<ArgTableRow arg="idle-timeout" typ="alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }">未登录主机在无流量达到该时间后被从 `/ip/hotspot/host` 中移除。默认值：`5m`。</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }">未登录的主机在被从 `/ip/hotspot/host` 中移除之前可以处于不可达状态的时间。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="login-timeout" typ="alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }">未登录的主机被从 `/ip/hotspot/host` 中移除之前经过的时间。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="addresses-per-mac" typ="enum (unlimited) { unlimited:0 }">一个 MAC 地址在此服务器上可以使用的 IP 地址数量。默认值：`2`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="ip-of-dns-name" typ="ipAddr">服务器配置文件的 `dns-name` 为客户端解析到的 IP 地址。</ArgTableRow>
<ArgTableRow arg="proxy-status" typ="string">此服务器的 HotSpot 服务状态，例如 `running`。</ArgTableRow>
</ArgTable>
