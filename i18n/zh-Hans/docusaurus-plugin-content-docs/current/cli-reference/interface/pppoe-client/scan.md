---
sidebar_key: "cli-reference/interface/pppoe-client/scan"
sidebar_position: 2
title: "scan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/pppoe-client/scan
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## interface/pppoe-client/scan
**类型：** 命令

PPPoE 扫描器可扫描二层广播域中的所有活跃 PPPoE 服务器。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="interface" typ="iface_enum">用于扫描 PPPoE 服务器的接口。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="service" typ="string">服务器上配置的服务名称。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">检测到的服务器的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="ac-name" typ="string">接入集中器的名称。</ArgTableRow>
</ArgTable>
