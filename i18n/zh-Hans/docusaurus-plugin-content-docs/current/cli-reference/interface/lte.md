---
sidebar_key: "cli-reference/interface/lte"
title: "lte"
source: https://manual.mikrotik.com/docs/cli-reference/interface/lte
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/lte 
**条件：** !smips
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="R" typ="running">running</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="mtu" typ="num"></ArgTableRow>
<ArgTableRow arg="master" typ="iface_enum" mandatory="1"></ArgTableRow>
<ArgTableRow arg="pin" typ="string"></ArgTableRow>
<ArgTableRow arg="apn-profiles" typ="enum" deprecated="1"></ArgTableRow>
<ArgTableRow arg="apn-profile" typ="enum" mandatory="1"></ArgTableRow>
<ArgTableRow arg="modem-init" typ="string">调制解调器初始化时发送的字符串</ArgTableRow>
<ArgTableRow arg="operator" typ="string">运营商锁定，使用数值：mccmnc</ArgTableRow>
<ArgTableRow arg="allow-roaming" typ="bool"></ArgTableRow>
<ArgTableRow arg="sms-read" typ="bool">如果在 /tool/sms 中启用了任何接口，则忽略此设置</ArgTableRow>
<ArgTableRow arg="sms-protocol" typ="enum (mbim | at | qmi | auto)"></ArgTableRow>
<ArgTableRow arg="network-mode" typ="multi { array-id, network: enum
 }"></ArgTableRow>
<ArgTableRow arg="band" typ="multi { array-id, band: enum
 }">LTE 频段</ArgTableRow>
<ArgTableRow arg="nr-band" typ="multi { array-id, nr-band: enum
 }">NR 频段</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-name" typ="string"></ArgTableRow>
<ArgTableRow arg="advertised-mtu" typ="num"></ArgTableRow>
</ArgTable>
