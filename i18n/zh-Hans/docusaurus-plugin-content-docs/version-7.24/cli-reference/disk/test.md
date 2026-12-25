---
title: "test"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/disk/test
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## disk/test
**条件：** !smips
**类型：** 命令

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="N" typ="initializing">initializing</ArgTableRow>
<ArgTableRow arg="R" typ="running">running</ArgTableRow>
<ArgTableRow arg="F" typ="failed">failed</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="disk" typ="multi { array-id, disk: enum
 }"></ArgTableRow>
<ArgTableRow arg="block-size" typ="num"></ArgTableRow>
<ArgTableRow arg="thread-count" typ="num"></ArgTableRow>
<ArgTableRow arg="direction" typ="enum (read | write)"></ArgTableRow>
<ArgTableRow arg="type" typ="enum (device | filesystem)"></ArgTableRow>
<ArgTableRow arg="pattern" typ="enum (sequential | random)"></ArgTableRow>
<ArgTableRow arg="entries-to-show" typ="num"></ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="seq" typ="enum (TOT) { TOT:0xffffffff }"></ArgTableRow>
<ArgTableRow arg="rate" typ="num"></ArgTableRow>
<ArgTableRow arg="iops" typ="num"></ArgTableRow>
<ArgTableRow arg="bytes" typ="num"></ArgTableRow>
<ArgTableRow arg="disk" typ="enum (TOT) { TOT:0xffffffff }"></ArgTableRow>
<ArgTableRow arg="thread" typ="enum (TOT) { TOT:0xffffffff }"></ArgTableRow>
<ArgTableRow arg="type" typ="enum (device | filesystem)"></ArgTableRow>
<ArgTableRow arg="pattern" typ="enum (sequential | random)"></ArgTableRow>
<ArgTableRow arg="dir" typ="enum (read | write)"></ArgTableRow>
<ArgTableRow arg="bsize" typ="num"></ArgTableRow>
<ArgTableRow arg="state" typ="string"></ArgTableRow>
</ArgTable>
