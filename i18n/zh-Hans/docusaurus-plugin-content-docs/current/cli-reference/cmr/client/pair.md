---
sidebar_key: "cli-reference/cmr/client/pair"
sidebar_position: 2
title: "pair"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/client/pair
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
---

-----------

## cmr/client/pair
**适用条件：** !smips
**类型：** 命令

启动与 CMR 服务器的配对过程。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="username" typ="string" unset="1">CMR server username.</ArgTableRow>
<ArgTableRow arg="password" typ="string" unset="1">CMR server password.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="address (flags=46v)">CMR server IP address.</ArgTableRow>
<ArgTableRow arg="status" typ="string">Pairing status.</ArgTableRow>
</ArgTable>
