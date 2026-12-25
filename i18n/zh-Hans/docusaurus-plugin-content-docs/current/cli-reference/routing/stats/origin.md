---
sidebar_key: "cli-reference/routing/stats/origin"
sidebar_position: 2
title: "origin"
source: https://manual.mikrotik.com/docs/cli-reference/routing/stats/origin
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## routing/stats/origin 
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="Y" typ="synthetic">synthetic</ArgTableRow>
<ArgTableRow arg="Z" typ="terminal">terminal</ArgTableRow>
<ArgTableRow arg="X" typ="stopping">stopping</ArgTableRow>
<ArgTableRow arg="A" typ="abandoned">abandoned</ArgTableRow>
<ArgTableRow arg="H" typ="hold">hold</ArgTableRow>
<ArgTableRow arg="U" typ="attrs-updated">attrs-updated</ArgTableRow>
<ArgTableRow arg="M" typ="attrs-merge">attrs-merge</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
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
