---
title: "used"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ip/pool/used
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T22:02:39.812Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## ip/pool/used
**类型：** 目录

该菜单列出 IP 地址池中所有已使用的 IP 地址。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="pool" typ="enum">Name of the IP pool.</ArgTableRow>
<ArgTableRow arg="address" typ="ipAddr">IP address that is assigned to a client from the pool.</ArgTableRow>
<ArgTableRow arg="owner" typ="string">Name of the service which acquired this IP address.</ArgTableRow>
<ArgTableRow arg="info" typ="string">Additional info, for example, for DHCP - MAC address from the leases menu and for PPP - connections username of a PPP type client.</ArgTableRow>
</ArgTable>
