---
sidebar_key: "cli-reference/interface/bridge/settings"
sidebar_position: 9
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/interface/bridge/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/bridge/settings 
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="use-ip-firewall" typ="bool">将桥接流量交给 IP/IPv6 防火墙处理（prerouting、forward 和 postrouting 部分）。除非启用此设置，否则桥接流量会绕过 IP/IPv6 防火墙。启用后，可对经过桥接端口的流量使用 IP/IPv6 防火墙规则、Simple Queues 或全局 Queue Tree。启用此设置会关闭网桥 Fast Path，这会影响经过该网桥的连接进行 fasttrack 的能力，并因额外的处理步骤而增加 CPU 使用率。路由流量（包括来自在网桥上创建的 VLAN 接口的流量）已由 IP 防火墙处理，因此此设置对其没有额外影响。默认：否。</ArgTableRow>
<ArgTableRow arg="use-ip-firewall-for-vlan" typ="bool">将桥接的带 VLAN 标签流量交给 IP/IPv6 防火墙处理。如果将 IP/IPv6 防火墙与启用 `vlan-filtering` 的网桥一起使用（涉及 VLAN 标签处理），也应启用此设置。启用此设置且数据包在 VLAN 接口之间路由时，IP 防火墙 prerouting 链中的 `in-interface` 会匹配网桥接口，而不是各个 VLAN 接口。仅当 `use-ip-firewall` 设置为 `yes` 时，此属性才生效。默认：否。</ArgTableRow>
<ArgTableRow arg="use-ip-firewall-for-pppoe" typ="bool">将桥接的未加密 PPPoE 封装流量交给 IP/IPv6 防火墙处理。仅当 `use-ip-firewall` 设置为 `yes` 时，此属性才生效。默认：否。</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="bool">是否全局启用网桥 Fast Path。默认：是。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="bridge-fast-path-active" typ="bool">显示网桥 Fast Path 是否全局启用。不显示每个网桥接口的 Fast Path 状态。</ArgTableRow>
<ArgTableRow arg="bridge-fast-path-packets" typ="num">显示由网桥 Fast Path 转发的数据包数量。</ArgTableRow>
<ArgTableRow arg="bridge-fast-path-bytes" typ="num">显示由网桥 Fast Path 转发的字节数。</ArgTableRow>
<ArgTableRow arg="bridge-fast-forward-packets" typ="num">显示由网桥 Fast Forward 转发的数据包数量。</ArgTableRow>
<ArgTableRow arg="bridge-fast-forward-bytes" typ="num">显示网桥 Fast Forward 转发的字节数。</ArgTableRow>
</ArgTable>
