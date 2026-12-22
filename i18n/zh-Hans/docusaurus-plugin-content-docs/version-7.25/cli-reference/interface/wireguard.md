---
title: "wireguard"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/wireguard
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wireguard
**类型：** 目录

[WireGuard](../../virtual-private-networks/wireguard.md) 在由公钥标识的对等点之间创建加密 IP 隧道。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">隧道名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">Layer3 最大传输单元。</ArgTableRow>
<ArgTableRow arg="listen-port" typ="num">WireGuard 服务用于侦听传入会话的端口。</ArgTableRow>
<ArgTableRow arg="private-key" typ="string">一个 base64 私钥。如果未指定，则在创建接口时自动生成。每个网络接口都有一个私钥和一个对等端列表。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">指定 WireGuard UDP 套接字使用哪个 VRF，以确定加密数据包的发送或接收方式。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="public-key" typ="string">根据私钥计算出的 base64 公钥。对等端使用公钥相互认证。</ArgTableRow>
</ArgTable>
