---
title: "logging"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/system/logging
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T02:51:15.269Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## system/logging 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
<ArgTableRow arg="*" typ="default"></ArgTableRow>
<ArgTableRow arg="Y" typ="managed"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="topics" typ="multi { array-id, array-id, topic: super { !
, topic: enum
 }
 }"></ArgTableRow>
<ArgTableRow arg="prefix" typ="string"></ArgTableRow>
<ArgTableRow arg="regex" typ="string"></ArgTableRow>
<ArgTableRow arg="action" typ="enum"></ArgTableRow>
</ArgTable>
