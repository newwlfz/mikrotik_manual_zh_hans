---
sidebar_key: "cli-reference/snmp/send-trap"
sidebar_position: 2
title: "send-trap"
source: https://manual.mikrotik.com/docs/cli-reference/snmp/send-trap
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## snmp/send-trap 
**类型：** Command

`send-trap` 命令会立即向配置的 Trap 目标发送一个 SNMP Trap，适用于测试 Trap 能否到达采集器。该 Trap 使用 SNMP 服务的 `trap-target`、`trap-community` 和 `trap-version` 设置（当 `trap-version=1` 时为经典的 v1 企业级 Trap；否则会在 MikroTik Trap OID `1.3.6.1.4.1.14988.1.1.9.0.1` 下携带 OID 和值）。有关 Trap 配置，请参阅 [SNMP 指南](/docs/diagnostics-monitoring-and-troubleshooting)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="oid" typ="string">trap 上报对象的 OID。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (integer | string | nullobj | obj-id | ip-address | counter32 | timeticks | unsigned) { integer:0x02, string:0x04, nullobj:0x05, obj-id:0x06, ip-address:0x40, counter32:0x41, timeticks:0x43, unsigned:0x47 }">
值的 SNMP 类型。可接受的值：
- `integer` - 有符号整数。
- `string` - 八位字节串。
- `nullobj` - NULL 值。
- `obj-id` - 对象标识符。
- `ip-address` - IP 地址。
- `counter32` - 32 位计数器。
- `timeticks` - 以百分之一秒为单位的时间。
- `unsigned` - 无符号整数。
</ArgTableRow>
<ArgTableRow arg="value" typ="string">要发送的值，格式需符合所选 `type` 的要求。</ArgTableRow>
</ArgTable>
