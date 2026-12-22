---
sidebar_key: "cli-reference/interface/dot1x/server/active"
sidebar_position: 1
title: "active"
source: https://manual.mikrotik.com/docs/cli-reference/interface/dot1x/server/active
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/dot1x/server/active 
**条件：** !smips
**类型：** 目录

在 Dot1X 服务器端口上通过认证的设备。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">设备端口。</ArgTableRow>
<ArgTableRow arg="username" typ="string">请求者的身份，或用于 MAC 认证的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="client-mac" typ="macAddr">设备的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="session-id" typ="string">会话 ID，即通过 Acct-Session-Id 发送给 RADIUS 服务器的值。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">端口作为 untagged 端口所属的 VLAN：来自 RADIUS 服务器，或为 guest、reject 或 server-fail VLAN。</ArgTableRow>
<ArgTableRow arg="auth-info" typ="string">设备获取访问权限的方式：`dot1x`、`dot1x (guest vlan)`、`dot1x (reject vlan)`、`dot1x (server fail vlan)`、`mac-auth`、`mac-auth (reject vlan)`、`mac-auth (server fail vlan)`。</ArgTableRow>
</ArgTable>
