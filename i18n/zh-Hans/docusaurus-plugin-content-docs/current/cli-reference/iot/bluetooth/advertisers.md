---
sidebar_key: "cli-reference/iot/bluetooth/advertisers"
title: "advertisers"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/advertisers
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:52:34.777Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## iot/bluetooth/advertisers 
**软件包：** iot
**类型：** Directory

每个 Bluetooth 设备的广播者设置。已启用的广播者会发送广播数据包，其载荷由选定的 [`ad-structures`](/docs/cli-reference/iot/bluetooth/advertisers/ad-structures) 构建。菜单中每个 Bluetooth 设备对应一个条目。请参阅 [Bluetooth](/docs/internet-of-things)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">广播者已禁用，设备不会发送任何广播数据包。广播者默认禁用。使用 `enable` 或 `disabled=no` 启用它。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="min-interval" typ="num">广播数据包之间的最小间隔，单位为毫秒。该值不能大于 `max-interval`。范围：20..10240。默认值：1280ms。</ArgTableRow>
<ArgTableRow arg="max-interval" typ="num">广播数据包之间的最大间隔，单位为毫秒。数据包每隔 `min-interval` 到 `max-interval` 毫秒广播一次。范围：20..10240。默认值：2560ms。</ArgTableRow>
<ArgTableRow arg="own-address-type" typ="enum (public | random-static | rpa-fallback-to-public | rpa-fallback-to-random)">
用于广播数据包 AdvA 字段的地址类型。
- `public` - 使用设备的公共地址，即已在 IEEE 注册的永久地址。
- `random-static`（默认）- 使用在 [`/iot/bluetooth`](/docs/cli-reference/iot/bluetooth/docs/cli-reference/iot/bluetooth) 中设置的 `random-static-address`。
- `rpa-fallback-to-public` - 使用可解析私有地址（RPA）。只有持有路由器身份解析密钥（IRK）的接收方才可解析该地址。若无法生成 RPA，则使用公共地址。
- `rpa-fallback-to-random` - 使用可解析私有地址（RPA）。若无法生成 RPA，则使用随机静态地址。
</ArgTableRow>
<ArgTableRow arg="channel-map" typ="ubit (37, 38, 39)">使用的广播信道：`37`、`38` 和 `39` 中的任意一个。至少需要一个信道。默认：37,38,39。</ArgTableRow>
<ArgTableRow arg="phy" typ="enum (1M | 2M | CODED) { 1M:0, 2M:1, CODED:2 }">
设备进行广播所用的物理层。
- `1M`（默认）- 标准速率 1 Mbps，中等距离。
- `2M` - 最高速率 2 Mbps，近距离。
- `CODED` - 最低速率 125 kbps，距离更远。蓝牙芯片不支持该值的设备会以 `target phy is not supported` 拒绝该值。
</ArgTableRow>
<ArgTableRow arg="legacy" typ="bool">
广播类型。
- `yes`（默认）- 传统广播。有效载荷限制为 31 字节，且仅在主广播信道上发送。
- `no` - 扩展广播。有效载荷最大可达 191 字节，主信道和次信道同时使用。蓝牙芯片仅支持传统广播的设备会以 `only legacy payloads supported` 拒绝该值。
</ArgTableRow>
<ArgTableRow arg="ad-structures" typ="multi { array-id, structure: enum
 }">组成广播数据包载荷（AdvData）的 [`ad-structures`](/docs/cli-reference/iot/bluetooth/advertisers/ad-structures) 名称，以逗号分隔。总大小超过广播类型限制的列表将被拒绝。默认值：空。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="device" typ="enum">广播器设置所属的蓝牙设备，来自 [`/iot/bluetooth`](/docs/cli-reference/iot/bluetooth/docs/cli-reference/iot/bluetooth)。</ArgTableRow>
<ArgTableRow arg="ad-size" typ="num">所选 AD 结构的总大小，单位为字节。每个结构占用的字节数为数据长度加 2 字节，分别用于长度和类型。</ArgTableRow>
</ArgTable>
