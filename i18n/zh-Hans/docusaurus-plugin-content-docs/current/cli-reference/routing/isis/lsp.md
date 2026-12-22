---
sidebar_key: "cli-reference/routing/isis/lsp"
sidebar_position: 4
title: "lsp"
source: https://manual.mikrotik.com/docs/cli-reference/routing/isis/lsp
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/isis/lsp 
**类型：** 目录

IS-IS 链路状态数据库：各层级所有路由器的 LSP。只读。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">保存该 LSP 的实例。</ArgTableRow>
<ArgTableRow arg="level" typ="enum (l1 | l2)">LSP 的级别：`l1` 或 `l2`。</ArgTableRow>
<ArgTableRow arg="lsp-id" typ="string">LSP ID：发起路由器的系统 ID、伪节点字节（`00` 表示路由器本身，其他值表示其作为 DIS 的广播链路的伪节点 LSP）和分片号。</ArgTableRow>
<ArgTableRow arg="age" typ="num">LSP 的剩余生存时间，单位为秒。LSP 发送时的生存时间为 1200 秒。</ArgTableRow>
<ArgTableRow arg="checksum" typ="num">LSP 的校验和。</ArgTableRow>
<ArgTableRow arg="sequence" typ="num">序列号。始发路由器每次生成新版本的 LSP 时都会递增该序列号。</ArgTableRow>
<ArgTableRow arg="body" typ="string" unset="1">LSP 的内容：`areas`、`nlpid`、IS 邻居（`is-reach`、`is-reach-ext`）以及带度量的前缀（`ip-reach`、`ip-reach-ext`、`ip6-reach`）。</ArgTableRow>
</ArgTable>
