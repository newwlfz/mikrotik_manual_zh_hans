---
sidebar_key: "cli-reference/snmp/send-trap"
sidebar_position: 2
title: "send-trap"
source: https://manual.mikrotik.com/docs/cli-reference/snmp/send-trap
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T19:20:21.960Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## snmp/send-trap 
**类型：** 命令

`send-trap` 命令会立即向配置的 Trap 目标发送一个 SNMP Trap，适用于测试 Trap 能否到达采集器。该 Trap 使用 SNMP 服务的 `trap-target`、`trap-community` 和 `trap-version` 设置（当 `trap-version=1` 时为经典的 v1 企业级 Trap；否则会在 MikroTik Trap OID `1.3.6.1.4.1.14988.1.1.9.0.1` 下携带 OID 和值）。有关 Trap 配置，请参阅 [SNMP 指南](/docs/diagnostics-monitoring-and-troubleshooting)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="oid" typ="string">OID of the object the trap reports.</ArgTableRow>
<ArgTableRow arg="type" typ="enum (integer | string | nullobj | obj-id | ip-address | counter32 | timeticks | unsigned) { integer:0x02, string:0x04, nullobj:0x05, obj-id:0x06, ip-address:0x40, counter32:0x41, timeticks:0x43, unsigned:0x47 }">
SNMP type of the value. Accepted values:
- `integer` - A signed integer.
- `string` - An octet string.
- `nullobj` - A NULL value.
- `obj-id` - An object identifier.
- `ip-address` - An IP address.
- `counter32` - A 32-bit counter.
- `timeticks` - A time in hundredths of a second.
- `unsigned` - An unsigned integer.
</ArgTableRow>
<ArgTableRow arg="value" typ="string">Value to send, in the format the selected `type` expects.</ArgTableRow>
</ArgTable>
