---
sidebar_key: "cli-reference/interface/dot1x/server"
title: "server"
source: https://manual.mikrotik.com/docs/cli-reference/interface/dot1x/server
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/dot1x/server 
**Conditions:** !smips
**类型：** Directory

路由器作为 802.1X 认证器的端口。端口仅允许 EAPOL 帧通过，直到其上的设备通过 RADIUS 服务器完成认证（`/radius` 条目，`service=dot1x`）。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">以太网接口或接口列表。</ArgTableRow>
<ArgTableRow arg="accounting" typ="bool">为会话发送 RADIUS 计费信息。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="interim-update" typ="time">会话计费更新的间隔。默认：`0s`（不更新）。</ArgTableRow>
<ArgTableRow arg="auth-types" typ="ubit (dot1x, mac-auth)">
默认：`dot1x`。
- `dot1x` - 设备使用 EAP 进行认证。
- `mac-auth` - 路由器以设备的 MAC 地址作为用户名向 RADIUS 服务器发起请求。设备必须至少发送一个帧。
同时启用两者时，路由器先尝试 `dot1x`，当设备在三个 `retrans-timeout` 周期内未响应时使用 `mac-auth`。
</ArgTableRow>
<ArgTableRow arg="mac-auth-mode" typ="enum (mac-as-username | mac-as-username-and-password)">
MAC 认证请求中的 User-Password。默认值：`mac-as-username`。
- `mac-as-username` - 密码为空。
- `mac-as-username-and-password` - MAC 地址同时用作密码。
</ArgTableRow>

<ArgTableRow arg="radius-mac-format" typ="enum (XX:XX:XX:XX:XX:XX | XX-XX-XX-XX-XX-XX | XXXXXXXXXXXX | xx:xx:xx:xx:xx:xx | xx-xx-xx-xx-xx-xx | xxxxxxxxxxxx) { XX:XX:XX:XX:XX:XX:0, XX-XX-XX-XX-XX-XX:3, XXXXXXXXXXXX:5, xx:xx:xx:xx:xx:xx:7, xx-xx-xx-xx-xx-xx:10, xxxxxxxxxxxx:12 }">MAC 认证请求的 User-Name 和 User-Password 中 MAC 地址的书写格式。默认：`XX:XX:XX:XX:XX:XX`。</ArgTableRow>
<ArgTableRow arg="reauth-timeout" typ="time" deprecated="1"></ArgTableRow>
<ArgTableRow arg="reauth-period" typ="time">在此时间后重新对每个设备进行身份验证：Dot1X 设备会收到新的 EAP 请求，MAC 认证设备会再次向 RADIUS 服务器进行验证。默认未设置：不会重新对设备进行身份验证。</ArgTableRow>
<ArgTableRow arg="auth-timeout" typ="time">设备 EAP 认证的总时间。默认值：`1m`。</ArgTableRow>
<ArgTableRow arg="retrans-timeout" typ="time">当设备不应答时，路由器在此时间后再次发送 EAP 请求。默认值：`30s`。</ArgTableRow>
<ArgTableRow arg="reject-vlan-id" typ="num">当 RADIUS 服务器以 Access-Reject 应答时，该端口使用的 VLAN。服务器不应答时不使用。需要启用 `vlan-filtering=yes` 的网桥。默认未设置。</ArgTableRow>
<ArgTableRow arg="guest-vlan-id" typ="num">当设备在三个 `retrans-timeout` 周期内未应答 EAP 请求且未使用 `mac-auth` 时，该端口使用的 VLAN。当请求方稍后通过认证时，端口会离开此 VLAN。需要启用 `vlan-filtering=yes` 的网桥。默认未设置。</ArgTableRow>
<ArgTableRow arg="server-fail-vlan-id" typ="num">当 RADIUS 服务器不应答时，该端口使用的 VLAN。需要启用 `vlan-filtering=yes` 的网桥。默认未设置。</ArgTableRow>
</ArgTable>
