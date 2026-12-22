---
title: "l3hw-settings"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/ethernet/switch/l3hw-settings
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/l3hw-settings
**系统能力：** rbswitch 和 crs_prestera
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="autorestart" typ="bool" syscap="!prestera-cpss">驱动程序故障时自动重启 L3HW</ArgTableRow>
<ArgTableRow arg="fasttrack-hw" typ="bool" syscap="!prestera-ac3">FastTrack 连接的硬件卸载</ArgTableRow>
<ArgTableRow arg="ipv6-hw" typ="bool">IPv6 硬件卸载</ArgTableRow>
<ArgTableRow arg="icmp-reply-on-error" typ="bool">当数据包发生错误（TTL、MTU 等）时，将数据包重定向到 CPU 以回复 ICMP（yes），或静默丢弃（no）</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hw-supports-fasttrack" typ="bool">硬件是否支持 FastTrack 卸载？</ArgTableRow>
</ArgTable>
