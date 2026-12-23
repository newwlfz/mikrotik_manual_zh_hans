---
sidebar_key: "cli-reference/iot/bluetooth/scanners"
title: "scanners"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/scanners
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/scanners
**软件包：** iot
**类型：** 目录

每个 Bluetooth 设备的扫描器设置。启用的扫描器会接收附近设备的广播报告：报告列在 [`advertisements`](./scanners/advertisements.md) 中，发送这些报告的设备列在 [`peripheral-devices`](./peripheral-devices.md) 中。该菜单中每个 Bluetooth 设备对应一个条目。请参阅 [Bluetooth](../../../internet-of-things.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">扫描器已禁用，设备不会收到任何广播报告。扫描器默认禁用。使用 `enable` 或 `disabled=no` 启用它。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="type" typ="enum (passive | active) { passive:0, active:1 }">
扫描类型。
- `passive`（默认） - 扫描器仅监听广播，不发送任何内容。
- `active` - 当扫描器收到可扫描的广播时，会发送扫描请求（SCAN_REQ）以获取广播者的扫描响应（SCAN_RSP）。
</ArgTableRow>
<ArgTableRow arg="interval" typ="num">Time after which the scanner starts to scan the next advertising channel, in milliseconds. Range: 3..10240. Default: 100ms.</ArgTableRow>
<ArgTableRow arg="window" typ="num">扫描器在单个广播信道上花费的扫描时间，单位为毫秒。该值不能大于 `interval`：取值更长时会被拒绝，并提示 `scan window must be smaller or equal to scan interval`。取值范围：3..10240。默认值：50ms。</ArgTableRow>
<ArgTableRow arg="own-address-type" typ="enum (public | random-static | rpa-fallback-to-public | rpa-fallback-to-random) { public:0, random-static:1, rpa-fallback-to-public:2, rpa-fallback-to-random:3 }">
当 `type=active` 时，扫描请求中使用的地址类型。
- `public` - 使用设备的公共地址，即向 IEEE 注册的永久地址。
- `random-static`（默认）- 使用在 [`/iot/bluetooth`](/docs/cli-reference/iot/bluetooth/docs/cli-reference/iot/bluetooth) 中设置的 `random-static-address`。
- `rpa-fallback-to-public` - 使用可解析私有地址（RPA）。只有持有路由器身份解析密钥（IRK）的接收方才能解析该地址。如果无法生成 RPA，则使用公共地址。
- `rpa-fallback-to-random` - 使用可解析私有地址（RPA）。如果无法生成 RPA，则使用随机静态地址。
</ArgTableRow>
<ArgTableRow arg="filter-policy" typ="enum (default | whitelist) { default:0, whitelist:1 }">
蓝牙控制器将哪些广播传递给扫描器。
- `default`（默认）- 扫描器接受来自所有广播者的 ADV_IND、ADV_NOCONN_IND、ADV_SCAN_IND 和 SCAN_RSP PDU，以及 TargetA 为扫描器地址的 ADV_DIRECT_IND PDU。
- `whitelist` - 扫描器仅接受来自地址与 [`whitelist`](./whitelist.md) 中已启用条目匹配的广播者的 ADV_IND、ADV_NOCONN_IND、ADV_SCAN_IND 和 SCAN_RSP PDU，以及 TargetA 为扫描器地址的 ADV_DIRECT_IND PDU。
</ArgTableRow>
<ArgTableRow arg="filter-duplicates" typ="enum (off | keep-oldest | keep-newest | keep-unique) { off:0, keep-oldest:1, keep-newest:2, keep-unique:3 }">
丢弃来自同一广播者的重复广播。重复指来自同一广播者地址的报告，但 `keep-unique` 例外，它比较的是数据。
- `off`（默认）- 保留所有报告。
- `keep-oldest` - 保留每个广播者地址的第一个报告，丢弃后续报告。该过滤在控制器层完成，因此是最高效的方式。
- `keep-newest` - 保留每个广播者地址的最新报告。每个新报告都会替换上一个报告。
- `keep-unique` - 保留载荷唯一的报告。当相同数据（AdvData）再次来自同一广播者时，仅保留第一个报告。
</ArgTableRow>
<ArgTableRow arg="phy" typ="enum (1M | 2M | CODED) { 1M:0, 2M:1, CODED:2 }">
设备扫描的物理层。
- `1M`（默认）- 标准速率 1 Mbps，覆盖范围一般。
- `2M` - 最高速率 2 Mbps，覆盖范围较短。
- `CODED` - 最低速率 125 kbps，覆盖范围更远。蓝牙芯片不支持该值的设备会以 `target phy is not supported` 拒绝该值。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="device" typ="enum">扫描器设置所属的蓝牙设备，来自 [`/iot/bluetooth`](/docs/cli-reference/iot/bluetooth/docs/cli-reference/iot/bluetooth)。</ArgTableRow>
</ArgTable>
