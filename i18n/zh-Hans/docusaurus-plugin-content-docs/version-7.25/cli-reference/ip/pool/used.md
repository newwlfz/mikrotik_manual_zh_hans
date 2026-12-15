---
title: "used"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/pool/used
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T14:58:56.614Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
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
