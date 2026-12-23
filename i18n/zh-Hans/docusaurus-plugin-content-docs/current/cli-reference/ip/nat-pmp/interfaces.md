---
sidebar_key: "cli-reference/ip/nat-pmp/interfaces"
sidebar_position: 1
title: "interfaces"
source: https://manual.mikrotik.com/docs/cli-reference/ip/nat-pmp/interfaces
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/nat-pmp/interfaces 
**类型：** Directory

NAT-PMP 服务的接口分配：连接 Internet 的接口（`external`）和 NAT-PMP 客户端所连接的接口（`internal`）。该列表仅接受一个外部接口（`only one external interface can be added to the list`）。请参阅 [NAT-PMP 指南页面](/docs/firewall-and-quality-of-service)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">已禁用。该接口不被 NAT-PMP 使用。新建条目默认启用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">接口名称。在 `internal` 接口上，服务监听客户端请求，并在组播组 224.0.0.1、UDP 端口 5350 上发送外部地址通告。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (external | internal)" mandatory="1">
NAT-PMP 接口角色：
- `external` - 面向 Internet 的接口。仅允许一个外部接口。
- `internal` - NAT-PMP 客户端所连接的本地接口。
</ArgTableRow>
<ArgTableRow arg="forced-ip" typ="super { forced-ip: ipAddr
 }">将报告给客户端的此地址作为路由器的外部地址，而不是接口地址；例如，外部接口有多个地址时使用。</ArgTableRow>
</ArgTable>
