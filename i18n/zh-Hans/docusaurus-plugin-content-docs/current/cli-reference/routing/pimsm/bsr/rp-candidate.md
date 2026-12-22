---
sidebar_key: "cli-reference/routing/pimsm/bsr/rp-candidate"
sidebar_position: 2
title: "rp-candidate"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/bsr/rp-candidate
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/pimsm/bsr/rp-candidate 
**条件：** !smips
**类型：** 目录

候选 rendezvous point（RP）设置。候选 RP 会向 bootstrap router（BSR）通告自身，BSR 将其加入 RP 集合，并发送给所有 PIM 路由器。请参阅 [PIM-SM](../../../../user-guides/routing-and-networking-protocols/multicast/pim-sm.md) 页面。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该候选者已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">该候选者处于非活动状态。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">PIM 实例。</ArgTableRow>
<ArgTableRow arg="group" typ="address (flags=46/)">该候选者作为 RP 服务的组播组范围。默认值：`224.0.0.0/4`。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46i)">候选 RP 的地址及其接口，例如 `10.0.0.1%lo`。地址必须指明接口。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">RP 优先级。对于相同的组范围，路由器使用优先级值最低的候选 RP。默认：192。</ArgTableRow>
<ArgTableRow arg="holdtime" typ="num">BSR 在没有新通告的情况下将候选 RP 保留在 RP 集合中的时长，以秒为单位。[`rp-set`](./rp-set.md) 中的 `rp.timeout` 负责该倒计时。范围：150..65535。</ArgTableRow>
</ArgTable>
