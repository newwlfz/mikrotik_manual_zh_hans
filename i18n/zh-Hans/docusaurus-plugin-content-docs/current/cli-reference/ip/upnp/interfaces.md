---
sidebar_key: "cli-reference/ip/upnp/interfaces"
sidebar_position: 1
title: "interfaces"
source: https://manual.mikrotik.com/docs/cli-reference/ip/upnp/interfaces
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/upnp/interfaces 
**类型：** Directory

UPnP 服务的接口分配：连接 Internet 的接口（`external`）和本地 UPnP 客户端连接的接口（`internal`）。每个外部接口都各有一个 WANConnectionDevice 服务，因此可同时启用多个外部接口。详情请参阅 [UPnP 指南页面](/docs/firewall-and-quality-of-service)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled。该接口不被 UPnP 使用。新建条目创建为启用状态。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">接口名称。在 `internal` 接口上，控制服务监听其地址的 TCP 端口 2828，SSDP 通告也从该接口发出。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (external | internal) { external:1, internal:2 }" mandatory="1">
UPnP 接口角色：
- `external` - 面向 Internet 的接口。为客户端端口映射创建的动态 dst-nat 规则使用该接口作为 `in-interface`，并使用其地址作为 `dst-address`。
- `internal` - 本地接口，UPnP 客户端连接到此接口。
</ArgTableRow>
<ArgTableRow arg="forced-ip" typ="super { forced-ip: ipAddr
 }">将此地址用作接口的外部 IP 地址：该地址会在 `GetExternalIPAddress` 响应中报告给客户端，并在动态 dst-nat 规则中用作 `dst-address`。当外部接口有多个地址时设置。未设置时，使用该接口的主地址。</ArgTableRow>
</ArgTable>
