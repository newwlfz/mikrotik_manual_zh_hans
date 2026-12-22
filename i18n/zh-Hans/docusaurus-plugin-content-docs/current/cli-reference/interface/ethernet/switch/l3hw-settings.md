---
sidebar_key: "cli-reference/interface/ethernet/switch/l3hw-settings"
title: "l3hw-settings"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/l3hw-settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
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
<ArgTableRow arg="autorestart" typ="bool" syscap="!switch-marvell">驱动程序发生故障时自动重启 L3HW。如果未启用 autorestart，则 `l3-hw-offloading` 会被禁用，错误代码显示在 [monitor](/docs/cli-reference/interface/ethernet/switch/docs/cli-reference/interface/ethernet/switch/l3hw-settings/monitor) 中。autorestart 不适用于系统级故障，例如 OOM（内存耗尽）。</ArgTableRow>
<ArgTableRow arg="fasttrack-hw" typ="bool" syscap="!prestera-ac3">启用或禁用 FastTrack HW Offloading。除非需要预留 HW TCAM 内存（例如用于创建动态交换机 ACL 规则），否则请保持启用。并非所有交换芯片都支持 FastTrack HW Offloading（参见 [`hw-supports-fasttrack`](./l3hw-settings.md#hw-supports-fasttrack)）。</ArgTableRow>
<ArgTableRow arg="ipv6-hw" typ="bool">IPv6 硬件卸载。默认禁用。IPv6 路由会占用大量 HW 内存，仅当 IPv6 流量足够大、能够从硬件路由中获益时才启用该选项。</ArgTableRow>
<ArgTableRow arg="icmp-reply-on-error" typ="bool">由于硬件无法发送 ICMP 报文，出错时（例如“Time Exceeded”、“Fragmentation required”等）必须将数据包重定向到 CPU 以发送 ICMP 应答。启用该选项有助于网络诊断，但可能带来被 DDoS 攻击利用的潜在风险。禁用该选项时，出错情况下数据包会在硬件层面被静默丢弃。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="hw-supports-fasttrack" typ="bool">指示硬件（交换芯片）是否支持 FastTrack 硬件卸载。</ArgTableRow>
</ArgTable>
