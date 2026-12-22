---
title: "uib-g"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/routing/pimsm/uib-g
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/pimsm/uib-g
**条件：** !smips
**类型：** 目录

上游信息库菜单显示任意源组播 (*,G) 与特定源组播 (S,G) 组及其状态。这些菜单仅包含只读条目。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="R" typ="rp-local">路由器本身即为该组的汇聚点（Rendezvous Point，RP）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">创建该组播组所在的 PIM 实例名称。</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46i)">组播组地址。</ArgTableRow>
<ArgTableRow arg="rp" typ="address (flags=46i)">该组的 Rendezvous Point 地址。</ArgTableRow>
<ArgTableRow arg="rpf" typ="address (flags=46i)">反向路径转发（RPF）指示该组的 Join 报文所指向的路由器地址和出接口。</ArgTableRow>
</ArgTable>
