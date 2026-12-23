---
sidebar_key: "cli-reference/iot/modbus"
title: "modbus"
source: https://manual.mikrotik.com/docs/cli-reference/iot/modbus
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/modbus 
**软件包：** iot
**类型：** 设置目录

Modbus 服务的设置。请参阅 [Modbus](./modbus.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="disabled" typ="bool">Modbus 服务是否被禁用。默认值：yes。</ArgTableRow>
<ArgTableRow arg="hardware-port" typ="enum">该服务使用的 `/port` 中的端口。默认值：modbus。</ArgTableRow>
<ArgTableRow arg="tcp-port" typ="num">设备用于 Modbus TCP 通信的 TCP 端口。范围：1..65535。默认值：502。</ArgTableRow>
<ArgTableRow arg="timeout" typ="num">发送 Modbus 请求与接收应答之间的最长时间，单位为毫秒。如果应答耗时更长，请求将失败。范围：10..10000。默认：1000。</ArgTableRow>
<ArgTableRow arg="rx-switch-offset" typ="num">Modbus 窗口（引脚方向）从 Tx 切换到 Rx 的速度，单位为微秒。默认：0。</ArgTableRow>
<ArgTableRow arg="interframe-gap" typ="num">发送后的静默间隔，单位为毫秒，适用于不遵守标准 3.5 字符间隔、应答过早或过晚的从站设备。`0` 表示约 4 ms 的 3.5 字符间隔。默认：0。</ArgTableRow>
<ArgTableRow arg="disable-security-rules" typ="bool">`/iot/modbus/security-rules` 的安全规则是否已禁用。默认：是。</ArgTableRow>
</ArgTable>
