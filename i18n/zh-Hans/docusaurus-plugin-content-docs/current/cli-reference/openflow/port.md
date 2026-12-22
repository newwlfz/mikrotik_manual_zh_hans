---
sidebar_key: "cli-reference/openflow/port"
sidebar_position: 4
title: "port"
source: https://manual.mikrotik.com/docs/cli-reference/openflow/port
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## openflow/port
**软件包：** openflow
**类型：** 目录

该菜单列出由 OpenFlow 控制的端口。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该条目已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">该条目处于非活动状态。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该条目为动态条目。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="enum ()" mandatory="1">由 OpenFlow 控制的接口名称。</ArgTableRow>
<ArgTableRow arg="switch" typ="enum" mandatory="1">能够控制该端口的交换机名称。</ArgTableRow>
<ArgTableRow arg="port-id" typ="num">在流规则中用于标识接口的端口 ID。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="tx-bytes" typ="num">接口上传输的字节数。</ArgTableRow>
<ArgTableRow arg="tx-packets" typ="num">接口上传输的数据包数量。</ArgTableRow>
<ArgTableRow arg="rx-bytes" typ="num">接口上接收的字节数。</ArgTableRow>
<ArgTableRow arg="rx-packets" typ="num">接口上接收的数据包数量。</ArgTableRow>
</ArgTable>
