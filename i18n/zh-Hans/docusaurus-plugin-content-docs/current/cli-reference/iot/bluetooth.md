---
sidebar_key: "cli-reference/iot/bluetooth"
title: "bluetooth"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth
**软件包：** iot
**类型：** 目录

路由器的 Bluetooth 设备（芯片），包含其地址、天线和流量计数器。`print stats` 显示计数器，[`reset-counters`](./bluetooth/reset-counters.md) 清除计数器。设备的扫描器、广播器和白名单设置位于 [`scanners`](./bluetooth/scanners.md)、[`advertisers`](./bluetooth/advertisers.md) 和 [`whitelist`](./bluetooth/whitelist.md) 菜单中。请参阅 [Bluetooth](./bluetooth.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="offline">Bluetooth 设备处于离线状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Bluetooth 设备的名称。其他 Bluetooth 菜单在其 `device` 属性中通过此名称引用该设备，并在重命名后随之更新。默认值：bt1。</ArgTableRow>
<ArgTableRow arg="random-static-address" typ="macAddr">设备的随机静态地址。当扫描器和广播器的 `own-address-type` 为 `random-static` 时，它们会使用该地址。地址的最高两位必须为 1，因此第一个八位组必须为 `C0` 或更高，其余位不能全为 0 或全为 1。其他值将被拒绝，并显示 `invalid random static address`。该地址属于配置的一部分，重启后保持不变。</ArgTableRow>
<ArgTableRow arg="antenna" typ="enum (internal | external) { internal:0, external:1 }">
蓝牙芯片使用的天线。
- `internal`（默认）：内置天线。
- `external`：外置天线。
</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="public-address" typ="macAddr">设备的公共地址，即在 IEEE 注册的永久地址。该地址无法更改。`00:00:00:00:00:00` 表示设备未分配公共地址。</ArgTableRow>
<ArgTableRow arg="rx-bytes" typ="num">从 Bluetooth 芯片接收的字节数。</ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="num">发送到 Bluetooth 芯片的字节数。</ArgTableRow>
<ArgTableRow arg="rx-errors" typ="num">接收错误。</ArgTableRow>
<ArgTableRow arg="tx-errors" typ="num">发送错误。</ArgTableRow>
<ArgTableRow arg="rx-evt" typ="num">从蓝牙芯片接收的事件。</ArgTableRow>
<ArgTableRow arg="tx-cmd" typ="num">发送至蓝牙芯片的命令。</ArgTableRow>
<ArgTableRow arg="rx-acl" typ="num">通过 Bluetooth 连接接收的数据包。</ArgTableRow>
<ArgTableRow arg="tx-acl" typ="num">通过 Bluetooth 连接发送的数据包。</ArgTableRow>
</ArgTable>
