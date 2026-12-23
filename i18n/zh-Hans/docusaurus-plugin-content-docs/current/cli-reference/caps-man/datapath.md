---
sidebar_key: "cli-reference/caps-man/datapath"
sidebar_position: 6
title: "datapath"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/datapath
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## caps-man/datapath 
**软件包：** wireless-rep
**类型：** Directory

Datapath 配置文件：CAP 接口的客户端流量如何转发。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">接口的 MTU。</ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num">接口的二层 MTU。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">接口的 ARP 模式。</ArgTableRow>
<ArgTableRow arg="client-to-client-forwarding" typ="bool" unset="1">同一接口下的客户端是否可以互相访问；在 CAP 上对应本地转发，在 CAPsMAN 上对应管理器转发。默认：否。</ArgTableRow>
<ArgTableRow arg="bridge" typ="iface_enum" unset="1">在 CAPsMAN 上将接口添加到的网桥，用于 manager forwarding。</ArgTableRow>
<ArgTableRow arg="bridge-cost" typ="num" unset="1">接口的网桥端口开销。</ArgTableRow>
<ArgTableRow arg="bridge-horizon" typ="num" unset="1">接口的网桥 horizon。</ArgTableRow>
<ArgTableRow arg="openflow-switch" typ="enum" unset="1">将接口作为端口添加到的 OpenFlow 交换机。</ArgTableRow>
<ArgTableRow arg="local-forwarding" typ="bool" unset="1">
客户端流量的转发位置。
- `no`（默认）：管理器转发，CAP 将所有客户端流量发送到 CAPsMAN（UDP 端口 5247，未加密），由 CAPsMAN 将该接口添加到 `bridge`。
- `yes`：本地转发，CAP 在其自身的网桥中转发流量。
</ArgTableRow>
<ArgTableRow arg="vlan-mode" typ="enum (no-tag | use-tag | use-service-tag)" unset="1">
客户端流量的 VLAN 标记。
- `use-tag`：客户端流量使用 `vlan-id` 进行标记（本地转发时在 CAP 上标记，管理器转发时作为 CAPsMAN 上的网桥端口 VLAN）。
- `use-service-tag`：使用服务标签。
- `no-tag`：不使用 VLAN。
</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num" unset="1">客户端流量的 VLAN，配合 `vlan-mode=use-tag` 使用。</ArgTableRow>
<ArgTableRow arg="interface-list" typ="enum" unset="1">要添加接口的接口列表。</ArgTableRow>
</ArgTable>
