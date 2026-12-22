---
sidebar_key: "cli-reference/ip/pool/used"
sidebar_position: 1
title: "used"
source: https://manual.mikrotik.com/docs/cli-reference/ip/pool/used
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/pool/used
**类型：** 目录

该菜单列出 IP 地址池中所有已使用的 IP 地址。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="pool" typ="enum">IP 池的名称。</ArgTableRow>
<ArgTableRow arg="address" typ="ipAddr">从该池中分配给客户端的 IP 地址。</ArgTableRow>
<ArgTableRow arg="owner" typ="string">获取此 IP 地址的服务名称。</ArgTableRow>
<ArgTableRow arg="info" typ="string">附加信息，例如，对于 DHCP 为 leases 菜单中的 MAC 地址，对于 PPP 为 PPP 类型客户端的连接用户名。</ArgTableRow>
</ArgTable>
