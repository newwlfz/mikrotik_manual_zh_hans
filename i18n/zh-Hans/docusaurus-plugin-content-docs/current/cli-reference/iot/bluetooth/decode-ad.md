---
sidebar_key: "cli-reference/iot/bluetooth/decode-ad"
sidebar_position: 3
title: "decode-ad"
source: https://manual.mikrotik.com/docs/cli-reference/iot/bluetooth/decode-ad
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/bluetooth/decode-ad
**软件包：** iot
**类型：** 命令

解码以十六进制格式给出的一个广播载荷并输出其内容。支持解码 MikroTik、iBeacon、Eddystone-UID 和 Eddystone-TLM 载荷。其他数据会被拒绝，并返回 `No viable ad structure in raw data`。仅输出已解码载荷类型的值。请参阅 [Bluetooth](../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="data" typ="string">十六进制格式的广播数据，如广播报告的 `data` 属性或外围设备的 `last-data` 中所示。必填。</ArgTableRow>
<ArgTableRow arg="key" typ="string">标签的加密密钥，32 个十六进制字符，用于解密加密的 MikroTik 载荷。没有密钥时，加密载荷会显示为 `encrypted: yes`，且各值均为零。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="type" typ="enum (unknown | mikrotik | ibeacon | eddystone-uid | eddystone-url | eddystone-tlm | eddystone-eid) { unknown:0, mikrotik:1, ibeacon:2, eddystone-uid:3, eddystone-url:4, eddystone-tlm:5, eddystone-eid:6 }">已解码的载荷类型：`mikrotik`、`ibeacon`、`eddystone-uid`、`eddystone-url`、`eddystone-tlm` 或 `eddystone-eid`。</ArgTableRow>
<ArgTableRow arg="version" typ="num">MikroTik 或 Eddystone-TLM 载荷的版本。</ArgTableRow>
<ArgTableRow arg="encrypted" typ="bool">MikroTik 载荷是否加密。</ArgTableRow>
<ArgTableRow arg="acc-x" typ="num">X 轴加速度，单位 g（MikroTik 载荷）。</ArgTableRow>
<ArgTableRow arg="acc-y" typ="num">Y 轴加速度，单位 g（MikroTik 载荷）。</ArgTableRow>
<ArgTableRow arg="acc-z" typ="num">Z 轴方向的加速度，单位为 g（MikroTik 载荷）。</ArgTableRow>
<ArgTableRow arg="temperature" typ="num">温度，单位为摄氏度（MikroTik 和 Eddystone-TLM 载荷）。</ArgTableRow>
<ArgTableRow arg="uptime" typ="num">设备运行时间，单位为秒（MikroTik 和 Eddystone-TLM 载荷）。</ArgTableRow>
<ArgTableRow arg="flags" typ="multi { array-id, flags: enum (reed-switch | tilt | free-fall | impact-x | impact-y | impact-z) { reed-switch:0, tilt:1, free-fall:2, impact-x:3, impact-y:4, impact-z:5 }
 }">在 MikroTik 载荷中设置的触发器：`reed-switch`、`tilt`、`free-fall`、`impact-x`、`impact-y`、`impact-z`。</ArgTableRow>
<ArgTableRow arg="battery" typ="num">电池电量百分比（MikroTik 载荷）。</ArgTableRow>
<ArgTableRow arg="uuid" typ="string">Proximity UUID（iBeacon 载荷）。</ArgTableRow>
<ArgTableRow arg="major" typ="num">Major 值（iBeacon 载荷）。</ArgTableRow>
<ArgTableRow arg="minor" typ="num">Minor 值（iBeacon 载荷）。</ArgTableRow>
<ArgTableRow arg="rssi-at-1m" typ="num">在 1 m 处的校准信号强度，单位为 dBm（iBeacon 和 Eddystone-UID 载荷）。</ArgTableRow>
<ArgTableRow arg="namespace" typ="string">命名空间（Eddystone-UID 载荷）。</ArgTableRow>
<ArgTableRow arg="instance" typ="string">实例（Eddystone-UID 载荷）。</ArgTableRow>
<ArgTableRow arg="battery-voltage" typ="num">电池电压，单位为伏特（Eddystone-TLM 载荷）。</ArgTableRow>
<ArgTableRow arg="packet-count" typ="num">设备自启动以来已发送的广播数量（Eddystone-TLM 载荷）。</ArgTableRow>
<ArgTableRow arg="tx-power" typ="num"></ArgTableRow>
<ArgTableRow arg="eid" typ="string"></ArgTableRow>
</ArgTable>
