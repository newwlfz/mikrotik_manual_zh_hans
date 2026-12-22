---
sidebar_key: "cli-reference/openflow/flow"
sidebar_position: 1
title: "flow"
source: https://manual.mikrotik.com/docs/cli-reference/openflow/flow
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## openflow/flow
**软件包：** openflow
**类型：** 目录

该菜单列出负责在 OpenFlow 端口之间转发数据包的已安装流。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">该条目处于非活动状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="switch" typ="enum">安装该规则的控制器名称。</ArgTableRow>
<ArgTableRow arg="version" typ="num">安装该流表项的交换机的 OpenFlow 协议版本。</ArgTableRow>
<ArgTableRow arg="match" typ="string">流表项所匹配的匹配字段。</ArgTableRow>
<ArgTableRow arg="actions" typ="string">对匹配该流表项的数据包应用的动作。</ArgTableRow>
<ArgTableRow arg="info" typ="string">其他流条目信息，例如优先级、超时和 cookie。</ArgTableRow>
<ArgTableRow arg="table-id" typ="num">规则所在表的 ID。</ArgTableRow>
<ArgTableRow arg="bytes" typ="num">规则匹配的字节数。</ArgTableRow>
<ArgTableRow arg="packets" typ="num">规则匹配的数据包数。</ArgTableRow>
<ArgTableRow arg="duration" typ="time">自流条目安装以来经过的时间。</ArgTableRow>
</ArgTable>
