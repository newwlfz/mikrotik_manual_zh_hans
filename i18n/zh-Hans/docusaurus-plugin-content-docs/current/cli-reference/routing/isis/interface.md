---
sidebar_key: "cli-reference/routing/isis/interface"
sidebar_position: 3
title: "interface"
source: https://manual.mikrotik.com/docs/cli-reference/routing/isis/interface
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/isis/interface 
**类型：** 目录

运行 IS-IS 的接口，由 [`/routing/isis/interface-template`](./interface-template.md) 创建，包含正在使用的链路类型、定时器和度量值。只读。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">接口所属的实例。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">接口。</ArgTableRow>
<ArgTableRow arg="ptp" typ="switch">仅在点对点链路中显示。</ArgTableRow>
<ArgTableRow arg="hello-interval" typ="num" unset="1">点对点链路的 Hello 间隔，单位为秒。</ArgTableRow>
<ArgTableRow arg="ptp.usage" typ="ubit (l1, l2)" unset="1">在点对点链路上运行的级别。</ArgTableRow>
<ArgTableRow arg="ptp.3way-state" typ="enum (down | init | up)" unset="1">RFC 5303 三次握手的状态，在 `ptp.hello-3way` 开启时显示：`down`、`init` 或 `up`。</ArgTableRow>
<ArgTableRow arg="l1.psnp-interval" typ="num" unset="1">正在使用的 Level 1 PSNP 间隔，单位为秒。</ArgTableRow>
<ArgTableRow arg="l1.csnp-interval" typ="num" unset="1">广播链路上正在使用的 Level 1 CSNP 间隔，单位为秒。</ArgTableRow>
<ArgTableRow arg="l1.metric" typ="num" unset="1">正在使用的 Level 1 度量值。</ArgTableRow>
<ArgTableRow arg="l1.hello-interval" typ="num" unset="1">广播链路上的 Level 1 Hello 间隔，单位为秒。</ArgTableRow>
<ArgTableRow arg="l1.hello-dr-interval" typ="num" unset="1">此路由器为 DIS 时的 Level 1 Hello 间隔，单位为秒。</ArgTableRow>
<ArgTableRow arg="l1.hello-multiplier" typ="num" unset="1">正在使用的 Level 1 Hello 倍数。</ArgTableRow>
<ArgTableRow arg="l1.priority" typ="num" unset="1">正在使用的 Level 1 DIS 优先级。</ArgTableRow>
<ArgTableRow arg="l1.passive" typ="switch">当接口在 Level 1 处于 passive 状态时显示。</ArgTableRow>
<ArgTableRow arg="l2.psnp-interval" typ="num" unset="1">正在使用的 Level 2 PSNP 间隔，单位为秒。</ArgTableRow>
<ArgTableRow arg="l2.csnp-interval" typ="num" unset="1">广播链路上正在使用的 Level 2 CSNP 间隔，单位为秒。</ArgTableRow>
<ArgTableRow arg="l2.metric" typ="num" unset="1">正在使用的 Level 2 度量值。</ArgTableRow>
<ArgTableRow arg="l2.hello-interval" typ="num" unset="1">广播链路上的 Level 2 Hello 间隔，单位为秒。</ArgTableRow>
<ArgTableRow arg="l2.hello-dr-interval" typ="num" unset="1">当此路由器为 DIS 时的 Level 2 Hello 间隔，单位为秒。</ArgTableRow>
<ArgTableRow arg="l2.hello-multiplier" typ="num" unset="1">正在使用的 Level 2 Hello 乘数。</ArgTableRow>
<ArgTableRow arg="l2.priority" typ="num" unset="1">Level 2 DIS 优先级正在使用。</ArgTableRow>
<ArgTableRow arg="l2.passive" typ="switch">当接口在 Level 2 处于被动状态时显示。</ArgTableRow>
</ArgTable>
