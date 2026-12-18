---
sidebar_key: "cli-reference/routing/bgp/session/dump-saved-advertisements"
sidebar_position: 2
title: "dump-saved-advertisements"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/session/dump-saved-advertisements
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T16:16:28.598Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/bgp/session/dump-saved-advertisements 
**条件：** !smips
**类型：** 命令

将指定 BGP 会话中已保存的通告导出到 \*.pcap 文件。需要在该连接上启用 `output.keep-sent-attributes=yes`。若未启用，命令将失败并提示 `output.keep-sent-attributes not enabled`。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="save-to" typ="string">The filename where to store the PCAP data.</ArgTableRow>
</ArgTable>
