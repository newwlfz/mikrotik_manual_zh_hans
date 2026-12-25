---
title: "logging"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/system/logging
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## system/logging 
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled"></ArgTableRow>
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
<ArgTableRow arg="*" typ="default"></ArgTableRow>
<ArgTableRow arg="Y" typ="managed"></ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="topics" typ="multi { array-id, array-id, topic: super { !
, topic: enum
 }
 }"></ArgTableRow>
<ArgTableRow arg="prefix" typ="string"></ArgTableRow>
<ArgTableRow arg="regex" typ="string"></ArgTableRow>
<ArgTableRow arg="action" typ="enum"></ArgTableRow>
</ArgTable>
