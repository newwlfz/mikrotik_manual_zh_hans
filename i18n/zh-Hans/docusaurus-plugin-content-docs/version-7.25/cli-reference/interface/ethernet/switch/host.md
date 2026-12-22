---
title: "host"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/host
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/host
**系统能力：** rbswitch 和 oldswitch
**类型：** Directory

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="switch" typ="enum" mandatory="1">要分配 MAC 地址的交换机名称。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">主机的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="ports" typ="multi { array-id, port: alt { port: enum
, trunk: iface_enum
 }
 }" mandatory="1">接口名称；静态 MAC 地址可以映射到多个端口，包括交换机 CPU 端口。</ArgTableRow>
<ArgTableRow arg="copy-to-cpu" typ="bool">是否将匹配 MAC 目的地址的帧的副本发送到交换机 CPU 端口（对于 CRS3xx 系列交换机，匹配目的地址或源地址）。</ArgTableRow>
<ArgTableRow arg="redirect-to-cpu" typ="bool">是否将具有匹配 MAC 目的地址的帧重定向到交换机 CPU 端口（对于 CRS3xx 系列交换机，匹配目的地址或源地址）。</ArgTableRow>
<ArgTableRow arg="drop" typ="bool">是否丢弃在某个端口接收到的具有匹配 MAC 源地址的帧（对于 CRS3xx 系列交换机，匹配目的地址或源地址）。</ArgTableRow>
<ArgTableRow arg="mirror" typ="bool">是否将具有匹配 MAC 目的地址的帧的副本发送到 `mirror-target` 端口（对于 CRS3xx 系列交换机，匹配目的地址或源地址）。</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">静态添加的 MAC 地址条目的 VLAN ID。</ArgTableRow>
<ArgTableRow arg="share-vlan-learned" typ="bool">静态主机 MAC 地址查找是使用共享 VLAN 学习（SVL）还是独立 VLAN 学习（IVL）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="timeout" typ="time"></ArgTableRow>
</ArgTable>
