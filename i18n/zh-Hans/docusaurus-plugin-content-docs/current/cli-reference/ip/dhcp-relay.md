---
sidebar_key: "cli-reference/ip/dhcp-relay"
title: "dhcp-relay"
source: https://manual.mikrotik.com/docs/cli-reference/ip/dhcp-relay
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/dhcp-relay 
**类型：** 目录

DHCP Relay 将其接口上客户端的 DHCP 请求转发到其他网络中的 DHCP Server，并将响应返回给客户端。新建的 DHCP Relay 默认禁用；添加后启用。概述和示例请参阅 [DHCP Relay](../../network-management/dhcp/relay.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">中继已禁用。新建的中继默认处于禁用状态。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">中继配置无效。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">中继的名称。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">中继用于监听来自客户端的 DHCP 请求的接口。</ArgTableRow>
<ArgTableRow arg="dhcp-server-vrf" typ="enum">访问 DHCP 服务器所用的 VRF。当其与 `interface` 的 VRF 不同时，必须将服务器发送到 `local-address` 的回复引入此 VRF，例如通过 dst-nat 规则。默认值：main。</ArgTableRow>
<ArgTableRow arg="dhcp-server" typ="multi { address: ipAddr
 }" mandatory="1">要将请求转发到的 DHCP 服务器。中继会将每个请求转发给所有这些服务器。</ArgTableRow>
<ArgTableRow arg="delay-threshold" typ="alt { const: enum (none) { none:0 }
, time: time
 }">请求必须达到的秒数字段（`secs`）最小值，达到该值后才会被转发，因此中继仅转发已尝试了这么长时间的客户端。使用 `none` 时，将转发所有请求。默认值：none。</ArgTableRow>
<ArgTableRow arg="local-address" typ="ipAddr">中继写入所转发请求的网关地址字段（`giaddr`）的地址。DHCP 服务器会将回复发送到此地址，并根据其 `relay` 属性选择服务器。使用 `0.0.0.0` 时，将使用 `interface` 的地址。默认值：0.0.0.0。</ArgTableRow>
<ArgTableRow arg="add-relay-info" typ="bool">是否向转发的请求中添加中继代理信息（选项 82）。电路 ID 为 `interface` 的 MAC 地址，远程 ID 为客户端的 MAC 地址；如果设置了 `relay-info-remote-id`，则使用该值。默认：否。</ArgTableRow>
<ArgTableRow arg="relay-info-remote-id" typ="string">用于作为选项 82 中的远程 ID 发送的文本，替代客户端的 MAC 地址。仅与 `add-relay-info=yes` 一起使用。</ArgTableRow>
<ArgTableRow arg="local-address-as-src-ip" typ="bool">是否通过 `local-address` 发送转发的请求，而不是通过面向服务器的接口地址发送。默认：否。</ArgTableRow>
</ArgTable>
