---
title: "uib-g"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/routing/pimsm/uib-g
captured_at: '2026-12-12T06:36:03.410Z'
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
<ArgTableRow arg="R" typ="rp-local">rp-local</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">创建组播组所在的 PIM 实例名称。</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46i)">组播组的地址。</ArgTableRow>
<ArgTableRow arg="rp" typ="address (flags=46i)">该组的 Rendezvous Point 地址。</ArgTableRow>
<ArgTableRow arg="rpf" typ="address (flags=46i)">反向路径转发（RPF）指明该组的 Join 消息所指向的路由器地址和出接口。</ArgTableRow>
<ArgTableRow arg="rp-local" typ="bool">指示组播路由器自身是否为 RP。</ArgTableRow>
</ArgTable>
