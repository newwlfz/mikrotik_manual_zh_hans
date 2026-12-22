---
title: "l3hw-settings"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/l3hw-settings
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/l3hw-settings
**系统能力：** rbswitch 和 crs_prestera
**类型：** 设置目录

L3HW 设置菜单用于配置三层硬件卸载驱动的全局参数。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="autorestart" typ="bool" syscap="!prestera-cpss">驱动程序发生故障时自动重启 L3HW。如果未启用 autorestart，则 `l3-hw-offloading` 会被禁用，错误代码显示在 [monitor](/docs/cli-reference/interface/ethernet/switch/monitor) 中。autorestart 不适用于系统级故障，例如 OOM（内存耗尽）。</ArgTableRow>
<ArgTableRow arg="fasttrack-hw" typ="bool" syscap="!prestera-ac3">启用或禁用 FastTrack 硬件卸载。除非需要预留 HW TCAM 内存（例如用于创建动态交换机 ACL 规则），否则请保持启用。并非所有交换机芯片都支持 FastTrack 硬件卸载（参见 [`hw-supports-fasttrack`](#hw-supports-fasttrack)）。</ArgTableRow>
<ArgTableRow arg="ipv6-hw" typ="bool">IPv6 硬件卸载。IPv6 路由会占用大量 HW 内存，仅当 IPv6 流量足够大、能够受益于硬件路由时才启用该选项。</ArgTableRow>
<ArgTableRow arg="icmp-reply-on-error" typ="bool">由于硬件无法发送 ICMP 报文，出错时（例如“Time Exceeded”、“Fragmentation required”等）必须将数据包重定向到 CPU 以发送 ICMP 应答。启用该选项有助于网络诊断，但可能带来被 DDoS 攻击利用的潜在风险。禁用该选项时，出错情况下数据包会在硬件层面被静默丢弃。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hw-supports-fasttrack" typ="bool">指示硬件（交换芯片）是否支持 FastTrack 硬件卸载。</ArgTableRow>
</ArgTable>
