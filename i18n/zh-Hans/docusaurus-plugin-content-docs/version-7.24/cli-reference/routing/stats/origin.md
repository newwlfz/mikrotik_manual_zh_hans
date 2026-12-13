---
title: "origin"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/stats/origin
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T02:21:18.877Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/stats/origin 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="Y" typ="synthetic">synthetic</ArgTableRow>
<ArgTableRow arg="Z" typ="terminal">terminal</ArgTableRow>
<ArgTableRow arg="X" typ="stopping">stopping</ArgTableRow>
<ArgTableRow arg="A" typ="abandoned">abandoned</ArgTableRow>
<ArgTableRow arg="H" typ="hold">hold</ArgTableRow>
<ArgTableRow arg="U" typ="attrs-updated">attrs-updated</ArgTableRow>
<ArgTableRow arg="M" typ="attrs-merge">attrs-merge</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="type" typ="string"></ArgTableRow>
<ArgTableRow arg="instance-id" typ="num"></ArgTableRow>
<ArgTableRow arg="dealer-id" typ="num"></ArgTableRow>
<ArgTableRow arg="publisher-idx" typ="num"></ArgTableRow>
<ArgTableRow arg="route-type" typ="string"></ArgTableRow>
<ArgTableRow arg="pid" typ="enum ()"></ArgTableRow>
<ArgTableRow arg="route-count" typ="multi { route-count: num
 }"></ArgTableRow>
<ArgTableRow arg="in-policy" typ="num"></ArgTableRow>
<ArgTableRow arg="update.in-policy" typ="num"></ArgTableRow>
<ArgTableRow arg="total-route-count" typ="num"></ArgTableRow>
</ArgTable>
