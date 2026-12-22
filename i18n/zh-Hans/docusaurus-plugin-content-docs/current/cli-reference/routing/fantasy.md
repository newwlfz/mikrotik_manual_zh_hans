---
sidebar_key: "cli-reference/routing/fantasy"
sidebar_position: 4
title: "fantasy"
source: https://manual.mikrotik.com/docs/cli-reference/routing/fantasy
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## routing/fantasy
**类型：** 目录

Fantasy 菜单是一种为测试目的生成大量路由的便捷方式。与脚本相比，这种方法的主要优势在于生成速度快且简单。只需禁用 fantasy 规则，即可轻松删除所有由 fantasy 生成的路由。

Fantasy 使用基于哈希后的路由序列号、种子和其他参数的随机生成器。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">invalid</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="dst-address" typ="address (flags=46it/)">将生成路由所依据的前缀。</ArgTableRow>
<ArgTableRow arg="prefix-length" typ="range">生成路由的前缀长度（可指定为整数范围）。例如，`dst-address=192.168.0.0/16` 和 `prefix-length=24` 将从 `192.168.0.0/16` 子网中生成 /24 路由。</ArgTableRow>
<ArgTableRow arg="gateway" typ="address (flags=46iv/)"></ArgTableRow>
<ArgTableRow arg="scope" typ="range">要设置的 scope；可设置为范围。</ArgTableRow>
<ArgTableRow arg="target-scope" typ="range">要设置的目标 scope；可设置为范围。</ArgTableRow>
<ArgTableRow arg="instance-id" typ="range"></ArgTableRow>
<ArgTableRow arg="dealer-id" typ="range"></ArgTableRow>
<ArgTableRow arg="seed" typ="string">随机生成器种子。</ArgTableRow>
<ArgTableRow arg="count" typ="num"></ArgTableRow>
<ArgTableRow arg="offset" typ="num">路由序列号偏移。</ArgTableRow>
<ArgTableRow arg="priv-offs" typ="range"></ArgTableRow>
<ArgTableRow arg="priv-size" typ="range"></ArgTableRow>
<ArgTableRow arg="use-hold" typ="bool"></ArgTableRow>
</ArgTable>
