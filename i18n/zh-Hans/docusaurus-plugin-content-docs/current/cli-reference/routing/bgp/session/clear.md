---
sidebar_key: "cli-reference/routing/bgp/session/clear"
sidebar_position: 1
title: "clear"
source: https://manual.mikrotik.com/docs/cli-reference/routing/bgp/session/clear
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## routing/bgp/session/clear 
**条件：** !smips
**类型：** 命令

清除会话标志。例如，在达到前缀限制后，若要重新建立会话，必须清除“limit-exceeded”标志。可通过指定 `flag` 参数完成，该参数可接受以下值：

* input-last-notification  
* limit-exceeded  
* output-last-notification  
* refused-cap-opt  
* stopped

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="flag" typ="enum (refused-cap-opt | stopped | limit-exceeded | input-last-notification | output-last-notification)">要从 BGP 会话中清除的标志。</ArgTableRow>
</ArgTable>
