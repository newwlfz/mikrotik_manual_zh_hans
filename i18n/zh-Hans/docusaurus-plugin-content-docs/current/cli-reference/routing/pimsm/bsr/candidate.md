---
sidebar_key: "cli-reference/routing/pimsm/bsr/candidate"
sidebar_position: 1
title: "candidate"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/bsr/candidate
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/pimsm/bsr/candidate
**条件：** !smips
**类型：** 目录

候选自举路由器（BSR）设置。优先级最高的候选者将成为 BSR，并将 RP 集合分发给所有 PIM 路由器。请参阅 [PIM-SM](../../../../user-guides/routing-and-networking-protocols/multicast/pim-sm.md) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">候选已被禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">候选处于非活动状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">PIM 实例。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46i)">候选 BSR 的地址及其接口，例如 `10.0.0.1%lo`。该地址必须指定接口：否则，`add` 会失败并提示 `address interface must be specified`。</ArgTableRow>
<ArgTableRow arg="scope4" typ="address (flags=4/)" unset="1">候选者作为 BSR 提供服务的 IPv4 组播范围。默认值：`224.0.0.0/4`。</ArgTableRow>
<ArgTableRow arg="scope6" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="priority" typ="num">BSR 优先级。优先级最高的候选者成为 BSR。默认值：64。</ArgTableRow>
<ArgTableRow arg="hash-mask-length" typ="num">BSR 随 RP 集分发的哈希掩码长度。默认值：30。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="enum (candidate | pending | elected)">候选者在 RFC 5059 定义的候选 BSR 状态机中的状态：`elected`（即 BSR）、`candidate` 或 `pending`。</ArgTableRow>
</ArgTable>
