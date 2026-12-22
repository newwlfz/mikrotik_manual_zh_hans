---
sidebar_key: "cli-reference/user-manager/user/monitor"
sidebar_position: 4
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/user/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/user/monitor
**软件包：** userman-5
**类型：** 命令

用户总计。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="total-uptime" typ="time">该用户所有会话的总时长。</ArgTableRow>
<ArgTableRow arg="total-download" typ="num">所有会话中发送给用户的字节数。</ArgTableRow>
<ArgTableRow arg="total-upload" typ="num">所有会话中从用户接收的字节数。</ArgTableRow>
<ArgTableRow arg="active-sessions" typ="num">活动会话数。</ArgTableRow>
<ArgTableRow arg="active-sub-sessions" typ="num"></ArgTableRow>
<ArgTableRow arg="actual-profile" typ="enum">用户当前拥有的配置。</ArgTableRow>
<ArgTableRow arg="attributes-details" typ="object { attribute-value: super { attribute: enum
, [value] :string
, [value-type] :enum (ip-address | string | uint32 | hex | ip6-prefix | macro)
, [raw-value] :0xstring
 }
 }">用户获取的属性，每项包含名称、值、类型和编码后的值。</ArgTableRow>
</ArgTable>
