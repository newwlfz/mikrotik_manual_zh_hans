---
sidebar_key: "cli-reference/iot/bluetooth/peripheral-devices"
sidebar_position: 4
title: "peripheral-devices"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/peripheral-devices
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:52:34.777Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## iot/bluetooth/peripheral-devices 
**软件包：** iot
**类型：** Directory

扫描器已收到其广播的 Bluetooth 设备，并包含 MikroTik、iBeacon 和 Eddystone 载荷的解码内容。条目由扫描器创建，因此列表遵循其 `filter-policy`：在白名单策略下，仅列出白名单中的设备。如果超过一分钟未收到来自该设备的广播，则移除该条目，除非 `persist=yes`。以 `mtik-`、`ibeacon-` 和 `eddy-` 开头的属性仅对发送该载荷类型的设备显示。请参阅 [Bluetooth](/docs/internet-of-things)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address-type" typ="enum (public | random) { public:0, random:1 }" mandatory="1">设备的地址类型：`public` 或 `random`。</ArgTableRow>
<ArgTableRow arg="address" typ="macAddr" mandatory="1">设备的 Bluetooth 地址。</ArgTableRow>
<ArgTableRow arg="name" typ="string">条目名称，用于在列表中查找设备。在 `find` 中以及 [`connections`](/docs/cli-reference/iot/bluetooth/connections) 命令的 `pdev` 参数中，可使用该名称代替地址。默认值：设备的地址。</ArgTableRow>
<ArgTableRow arg="persist" typ="bool">
设备停止广播后，该条目是否仍保留在列表中。
- `no`（默认）- 超过一分钟未收到广播时，删除该条目。
- `yes` - 保留该条目。超时后，条目仍保留 `name`、`rssi`、`last-data` 和 `last-seen`，已解码的值会被清空，直到收到下一次广播。重启后条目及其名称仍会保留。
</ArgTableRow>
<ArgTableRow arg="mtik-key" typ="string">标签用于其加密 MikroTik 载荷的加密密钥，32 个十六进制字符。其他值会被拒绝，并提示 `Key not valid`。默认：空。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="rssi" typ="num">最近一次收到的广播的信号强度，单位为 dBm。</ArgTableRow>
<ArgTableRow arg="last-data" typ="string">最近一次收到的广播的广播数据，采用十六进制格式。</ArgTableRow>
<ArgTableRow arg="last-seen" typ="date">最后接收到的广播的日期和时间。</ArgTableRow>
<ArgTableRow arg="beacon-types" typ="multi { array-id, beacon-types: enum (unknown | mikrotik | ibeacon | eddystone-uid | eddystone-url | eddystone-tlm | eddystone-eid) { unknown:0, mikrotik:1, ibeacon:2, eddystone-uid:3, eddystone-url:4, eddystone-tlm:5, eddystone-eid:6 }
 }">从设备广播中解码出的负载类型：`mikrotik`、`ibeacon`、`eddystone-uid`、`eddystone-url`、`eddystone-tlm`、`eddystone-eid`。如果设备不发送其中任何类型，则为空。</ArgTableRow>
<ArgTableRow arg="mtik-version" typ="num">MikroTik 负载的版本。</ArgTableRow>
<ArgTableRow arg="mtik-encrypted" typ="bool">MikroTik 负载是否加密。</ArgTableRow>
<ArgTableRow arg="mtik-acc-x" typ="num">来自 MikroTik 载荷的 X 轴加速度，单位为 g。</ArgTableRow>
<ArgTableRow arg="mtik-acc-y" typ="num">来自 MikroTik 载荷的 Y 轴加速度，单位为 g。</ArgTableRow>
<ArgTableRow arg="mtik-acc-z" typ="num">来自 MikroTik 载荷的 Z 轴加速度，单位为 g。</ArgTableRow>
<ArgTableRow arg="mtik-temperature" typ="num">来自 MikroTik 载荷的温度，单位为摄氏度。脚本以千分之一度为单位读取该值：`23937` 表示 23.937C。</ArgTableRow>
<ArgTableRow arg="mtik-battery" typ="num">MikroTik 载荷中的电池电量，以百分比表示。</ArgTableRow>
<ArgTableRow arg="mtik-uptime" typ="num">MikroTik 载荷中标签的运行时间，以秒为单位。</ArgTableRow>
<ArgTableRow arg="mtik-flags" typ="multi { array-id, flags: enum (reed-switch | tilt | free-fall | impact-x | impact-y | impact-z) { reed-switch:0, tilt:1, free-fall:2, impact-x:3, impact-y:4, impact-z:5 }
 }">MikroTik 载荷中已设置的触发器：`reed-switch`、`tilt`、`free-fall`、`impact-x`、`impact-y`、`impact-z`。</ArgTableRow>
<ArgTableRow arg="ibeacon-uuid" typ="string">iBeacon 载荷中的 Proximity UUID。</ArgTableRow>
<ArgTableRow arg="ibeacon-major" typ="num">iBeacon 载荷中的 Major 值。</ArgTableRow>
<ArgTableRow arg="ibeacon-minor" typ="num">iBeacon 载荷中的 Minor 值。</ArgTableRow>
<ArgTableRow arg="ibeacon-rssi-at-1m" typ="num">在距离 iBeacon 载荷 1 m 处校准的信号强度，单位为 dBm。</ArgTableRow>
<ArgTableRow arg="eddy-rssi-at-1m" typ="num">在距离 Eddystone-UID 载荷 1 m 处校准的信号强度，单位为 dBm。</ArgTableRow>
<ArgTableRow arg="eddy-namespace" typ="string">Eddystone-UID 载荷中的 Namespace。</ArgTableRow>
<ArgTableRow arg="eddy-instance" typ="string">Eddystone-UID 载荷中的 Instance。</ArgTableRow>
<ArgTableRow arg="eddy-version" typ="num">Eddystone-TLM 载荷中的 Version。</ArgTableRow>
<ArgTableRow arg="eddy-battery-voltage" typ="num">Eddystone-TLM 载荷中的电池电压，单位为伏特。</ArgTableRow>
<ArgTableRow arg="eddy-temperature" typ="num">来自 Eddystone-TLM 载荷的温度，单位为摄氏度。</ArgTableRow>
<ArgTableRow arg="eddy-packet-count" typ="num">设备自启动以来发送的广播次数，来自 Eddystone-TLM 载荷。</ArgTableRow>
<ArgTableRow arg="eddy-uptime" typ="num">设备的运行时长，来自 Eddystone-TLM 载荷，单位为秒。</ArgTableRow>
<ArgTableRow arg="eddy-tx-power" typ="num"></ArgTableRow>
<ArgTableRow arg="eddy-eid" typ="string"></ArgTableRow>
</ArgTable>
