---
sidebar_key: "cli-reference/interface/pptp-server/server"
sidebar_position: 2
title: "server"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pptp-server/server
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T01:17:30.633Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/pptp-server/server 
**类型：** 设置目录

[PPTP](/docs/virtual-private-networks/pptp) 服务器的全局设置。启用后，服务器监听 TCP 端口 1723。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">Defines whether the PPTP server is enabled. Default: `no`.</ArgTableRow>
<ArgTableRow arg="max-mtu" typ="num">Maximum Transmission Unit: the largest packet the server sends over a PPTP tunnel. The tunnel comes up with the lower of the client and server values. Default: `1450`.</ArgTableRow>
<ArgTableRow arg="max-mru" typ="num">Maximum Receive Unit: the largest packet the server receives over a PPTP tunnel. Default: `1450`.</ArgTableRow>
<ArgTableRow arg="mrru" typ="num">Maximum packet size that can be received on the link. If a packet is bigger than the tunnel MTU, it is split into multiple packets, allowing full-size IP or Ethernet packets to be sent over the tunnel. Default: `disabled`.</ArgTableRow>
<ArgTableRow arg="authentication" typ="ubit (pap, chap, mschap1, mschap2)">Authentication methods that the server accepts. Default: `mschap1,mschap2`.</ArgTableRow>
<ArgTableRow arg="keepalive-timeout" typ="enum (disabled) { disabled:0 }">If the server receives no packet during the keepalive period, it sends keepalive packets once per second, up to five times, and disconnects the client if none is answered. Default: `30`.</ArgTableRow>
<ArgTableRow arg="default-profile" typ="enum">PPP profile used when establishing the tunnel unless the secret specifies another one. Default: `default-encryption`.</ArgTableRow>
</ArgTable>
