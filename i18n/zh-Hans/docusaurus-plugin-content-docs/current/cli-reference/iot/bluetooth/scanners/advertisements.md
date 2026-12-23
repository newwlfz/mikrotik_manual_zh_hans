---
sidebar_key: "cli-reference/iot/bluetooth/scanners/advertisements"
title: "advertisements"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/scanners/advertisements
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/scanners/advertisements 
**软件包：** iot
**类型：** 目录

扫描器已收到的广播报告。该列表最多保存 1024 条报告：列表满时，每条新报告都会替换最旧的一条。可使用 `print where` 按任意属性过滤该列表。[`clear`](./advertisements/clear.md) 会清空该列表。请参阅 [Bluetooth](../../../../internet-of-things.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="device" typ="enum">接收该报告的 Bluetooth 设备。</ArgTableRow>
<ArgTableRow arg="pdu-type" typ="enum (adv-ind | adv-direct-ind | adv-scan-ind | adv-noconn-ind | scan-rsp | unknown) { adv-ind:0, adv-direct-ind:1, adv-scan-ind:2, adv-noconn-ind:3, scan-rsp:4, unknown:5 }">广播的 PDU 类型：`adv-ind`、`adv-direct-ind`、`adv-scan-ind`、`adv-noconn-ind`、`scan-rsp` 或 `unknown`。</ArgTableRow>
<ArgTableRow arg="time" typ="date">收到该报告的日期和时间。</ArgTableRow>
<ArgTableRow arg="epoch" typ="num">收到报告的时间，以 Unix 纪元起的毫秒数表示。</ArgTableRow>
<ArgTableRow arg="address-type" typ="enum (public | random) { public:0, random:1 }">广播方的地址类型：`public` 或 `random`。</ArgTableRow>
<ArgTableRow arg="address" typ="macAddr">广播方的蓝牙地址。</ArgTableRow>
<ArgTableRow arg="rssi" typ="num">收到的广播的信号强度，单位为 dBm。在 `where` 过滤条件中，使用普通数字进行比较，例如 `where rssi > -40`。</ArgTableRow>
<ArgTableRow arg="length" typ="num">广播数据长度，单位为字节。</ArgTableRow>
<ArgTableRow arg="data" typ="string">广播数据（有效载荷中的 AdvData 部分），以十六进制格式表示。</ArgTableRow>
<ArgTableRow arg="phy" typ="enum (1M | 2M | CODED-S8 | CODED-S2 | NONE) { 1M:0, 2M:1, CODED-S8:2, CODED-S2:3, NONE:4 }">广播主 PHY</ArgTableRow>
<ArgTableRow arg="phy-secondary" typ="enum (1M | 2M | CODED-S8 | CODED-S2 | NONE) { 1M:0, 2M:1, CODED-S8:2, CODED-S2:3, NONE:4 }">广播辅 PHY</ArgTableRow>
<ArgTableRow arg="legacy" typ="bool">广播旧版兼容性</ArgTableRow>
<ArgTableRow arg="filter-comment" typ="string">在任一过滤策略下，与广播者地址匹配的 [`whitelist`](../whitelist.md) 条目的注释。没有条目匹配时为空。</ArgTableRow>
</ArgTable>
