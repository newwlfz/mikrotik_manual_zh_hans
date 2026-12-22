---
sidebar_key: "cli-reference/routing/pimsm/neighbor"
sidebar_position: 6
title: "neighbor"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/neighbor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/pimsm/neighbor
**条件：** !smips
**类型：** 目录

neighbor 菜单显示所有检测到的、正在运行 PIM 的邻居及其状态。该菜单包含动态和只读条目。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="R" typ="designated-router">该邻居是网段上选举出的指定路由器（DR）。</ArgTableRow>
<ArgTableRow arg="J" typ="join-tracking">该邻居支持加入跟踪。它会在其 Hello 消息的 LAN Prune Delay 选项中设置 Tracking（T）位。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">此邻居所在 PIM 实例的名称。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46i)">显示邻居的 IP 地址以及检测到该邻居的本地接口。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">指示邻居的优先级值。</ArgTableRow>
<ArgTableRow arg="timeout" typ="time">显示在未收到新的 Hello 消息时，邻居从列表中移除前的剩余时间。保持时间等于邻居的 `hello-period * 3.5`。</ArgTableRow>
<ArgTableRow arg="propagation-delay" typ="time">表示邻居在 Hello 消息中 LAN Prune Delay 选项内的传播延迟值。</ArgTableRow>
<ArgTableRow arg="override-interval" typ="time">表示邻居在 Hello 消息中 LAN Prune Delay 选项内的覆盖间隔值。</ArgTableRow>
</ArgTable>
