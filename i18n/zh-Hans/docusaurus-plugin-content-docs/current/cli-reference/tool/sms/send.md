---
sidebar_key: "cli-reference/tool/sms/send"
sidebar_position: 2
title: "send"
source: https://manual.mikrotik.com/docs/cli-reference/tool/sms/send
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T01:22:55.830Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## tool/sms/send
**条件：** !smips
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="port" typ="alt { serial: enum
, interface: iface_enum
 }"></ArgTableRow>
<ArgTableRow arg="channel" typ="num"></ArgTableRow>
<ArgTableRow arg="phone-number" typ="string"></ArgTableRow>
<ArgTableRow arg="smsc" typ="string"></ArgTableRow>
<ArgTableRow arg="message" typ="string"></ArgTableRow>
<ArgTableRow arg="type" typ="enum (class-1 | class-0 | ussd)"></ArgTableRow>
<ArgTableRow arg="status-report-request" typ="bool"></ArgTableRow>
</ArgTable>
