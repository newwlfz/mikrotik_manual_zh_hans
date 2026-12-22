---
sidebar_key: "cli-reference/interface/ethernet/switch/l3hw-settings/advanced"
title: "advanced"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/l3hw-settings/advanced
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/l3hw-settings/advanced
**系统能力：** rbswitch 和 crs_prestera
**类型：** 设置目录

该菜单用于针对特定使用场景调整 l3hw 设置。

未经 MikroTik 技术支持或 MikroTik 认证路由工程师指示，不建议更改高级 L3HW 设置。应用不正确的设置可能导致 L3HW 无法正常工作。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="route-queue-limit-high" typ="num" syscap="!switch-marvell">当 [`route-queue-size`](/docs/cli-reference/interface/ethernet/switch/l3hw-settings/docs/cli-reference/interface/ethernet/switch/l3hw-settings/monitor#route-queue-size) 超过此值时，交换机驱动程序将停止路由索引。降低此值可加快路由处理速度，但会增加路由在 RouterOS 中出现与写入硬件内存之间的延迟。设置为 **0** 时，只要处理队列中存在任何路由就会禁用路由索引——CPU 使用效率最高，但硬件卸载前的延迟最长。仅适用于只有静态路由的场景。不建议与路由协议（如 BGP 或 OSPF）一起使用，尤其是在路由表频繁变化时。</ArgTableRow>
<ArgTableRow arg="route-queue-limit-low" typ="num" syscap="!switch-marvell">当 [`route-queue-size`](/docs/cli-reference/interface/ethernet/switch/l3hw-settings/docs/cli-reference/interface/ethernet/switch/l3hw-settings/monitor#route-queue-size) 降至该值时，重新启用路由索引。该值不得超过上限。设置为 **0** 会指示交换机驱动程序在下一次硬件卸载尝试之前处理所有待处理路由。虽然这是期望的行为，但在持续收到 BGP 路由更新时，可能会完全阻塞硬件卸载。</ArgTableRow>
<ArgTableRow arg="shwp-reset-counter" typ="num">在路由表发生此数量的更改后，重置最短硬件前缀（SHWP）并尝试进行完整路由表卸载。  
在部分卸载时，当整个路由表无法放入硬件内存且较短前缀被重定向到 CPU 时，理论上无需尝试卸载比 SHWP 更短的路由前缀，因为这些前缀无论如何都会被重定向到 CPU。但是，路由表的显著变化可能导致索引布局不同，从而改变可硬件卸载的路由数量。因此，建议偶尔对完整路由表重新建立索引。
降低此值可能允许更多路由被硬件卸载，但会增加 CPU 使用率，反之亦然。设置 `shwp-reset-counter=0` 会在每次路由表更改后始终执行完整重新索引。
此设置仅在部分卸载期间使用，当 [`ipv4-shortest-hw-prefix`](./advanced/monitor.md#ipv4-shortest-hw-prefix)=0（IPv6 同理）时不起作用。</ArgTableRow>
<ArgTableRow arg="partial-offload-chunk" typ="num" syscap="prestera-bc2">部分卸载中增量添加的最少路由数。  
根据交换机芯片型号，路由可以按原样卸载（RouterOS 中的每个路由条目对应硬件内存中的一个条目），也可以进行索引，写入硬件内存的是索引条目。此设置仅用于后一种情况的部分卸载。
根据索引碎片化程度，添加单个 IPv4 路由可能占用 -3 到 +6 个 LPM 硬件内存块（由于索引碎片整理，某些路由添加操作可能会减少所需的硬件内存）。因此，无法预测可放入硬件内存的路由的确切数量。交换机驱动程序使用二分拆分算法来查找可放入硬件的最大路由数。
假设有 128k 条路由，全部无法放入硬件内存。该算法将数量减半，并尝试卸载 64k 条路由。假设卸载成功。在下一次迭代中，算法选择 96k，假设失败；然后 80k——再次失败，72k——成功，76k，依此类推，直到成功和失败数量之间的差值低于 `partial-offload-chunk` 值。
降低 `partial-offload-chunk` 值会增加硬件卸载的路由数，但也会提高 CPU 使用率，反之亦然。</ArgTableRow>
<ArgTableRow arg="route-index-delay-min" typ="time" syscap="!switch-marvell">路由处理与其卸载之间的最小延迟。该延迟允许将更多路由一起处理并一次性卸载，从而节省 CPU 使用率。  
该延迟还通过减少每条路由的处理工作，使整个路由表的卸载速度更快。另一方面，它会减慢单条路由的卸载速度。  
如果延迟期间收到额外路由，则该延迟会重置为 `route-index-delay-min` 的值。在延迟期间添加越来越多的路由会不断重置计时器，直到达到 `route-index-delay-max`。</ArgTableRow>
<ArgTableRow arg="route-index-delay-max" typ="time">路由处理与其卸载之间的最大延迟。达到最大延迟时，即使仍有更多路由待处理，已处理的路由也会被卸载。不过，`route-queue-limit-high` 的优先级高于此项，这意味着当队列大小达到一定值时，索引/卸载仍会暂停。</ArgTableRow>
<ArgTableRow arg="neigh-keepalive-interval" typ="time" syscap="!switch-marvell">邻居（主机）保活间隔。当主机被硬件卸载后，其所有进出流量都由交换芯片路由，RouterOS 可能会认为该邻居不活跃并将其删除。为防止这种情况，交换芯片驱动必须通过向 RouterOS 发送周期性刷新来保持已卸载邻居的活跃状态。</ArgTableRow>
<ArgTableRow arg="neigh-discovery-interval" typ="time" syscap="!switch-marvell">发送 ARP（IPv4）或 Neighbor Discovery（IPv6）请求以检查已卸载主机是否仍活跃的间隔。  
遗憾的是，交换芯片不提供每个邻居的统计信息。因此，检查已卸载主机是否仍活跃的唯一方法，是向所连接的网络偶尔发送 ARP（IPv4）/ Neighbor Discovery（IPv6）请求。  
邻居发现是在邻居保活工作中触发的。因此，发现时间会向上取整到下一个保活会话。请为 `neigh-discovery-interval` 选择一个不能被 `neigh-keepalive-interval` 整除的值，以便在不同会话中发送 ARP/ND 请求，防止广播突发。</ArgTableRow>
<ArgTableRow arg="neigh-discovery-burst-limit" typ="num" syscap="!switch-marvell">一次可发送的 ARP/ND 请求的最大数量。</ArgTableRow>
<ArgTableRow arg="neigh-discovery-burst-delay" typ="time" syscap="!switch-marvell">如果请求数量超过 `neigh-discovery-burst-limit`，ARP/ND 后续突发之间的延迟。</ArgTableRow>
<ArgTableRow arg="neigh-dump-retries" typ="num" syscap="!switch-marvell">发生失败时卸载邻居表的最大重试次数。</ArgTableRow>
</ArgTable>
