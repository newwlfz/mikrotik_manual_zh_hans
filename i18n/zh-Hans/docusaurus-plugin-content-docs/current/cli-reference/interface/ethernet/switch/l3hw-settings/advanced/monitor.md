---
sidebar_key: "cli-reference/interface/ethernet/switch/l3hw-settings/advanced/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/l3hw-settings/advanced/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/l3hw-settings/advanced/monitor 
**系统能力：** rbswitch 和 crs_prestera
**类型：** 命令

[Monitor](./monitor.md) 的增强版本，为高级用户提供额外的遥测数据。Advanced Monitor 还包含基础 Monitor 的全部数据。

```ros
/interface/ethernet/switch/l3hw-settings/advanced> monitor once
        ipv4-routes-total: 29968
           ipv4-routes-hw: 29957
          ipv4-routes-cpu: 11
  ipv4-shortest-hw-prefix: 0
               ipv4-hosts: 3
        ipv6-routes-total: 4
           ipv6-routes-hw: 0
          ipv6-routes-cpu: 4
  ipv6-shortest-hw-prefix: 0
               ipv6-hosts: 0
         route-queue-size: 0
         route-queue-rate: 0
       route-process-rate: 0
     fasttrack-ipv4-conns: 0
     fasttrack-queue-size: 0
     fasttrack-queue-rate: 0
   fasttrack-process-rate: 0
   fasttrack-hw-min-speed: 0
   fasttrack-hw-offloaded: 0
    fasttrack-hw-unloaded: 0
                  lpm-cap: 54560
                lpm-usage: 31931
             lpm-bank-cap: 2728
           lpm-bank-usage: 46,0,0,0,2589,2591,1983,0,2728,2728,2728,2728,2728,2728,2728,2728,2728,170,0,0
                  pbr-cap: 8192
                pbr-usage: 0
             pbr-lpm-bank: 3
                nat-usage: 0
              nexthop-cap: 8192
            nexthop-usage: 85
```

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="error-code" typ="num">L3HW 驱动处于故障状态时的错误代码。</ArgTableRow>
<ArgTableRow arg="state" typ="enum (ok | stopping | starting | fib-failure | net-failure | switch-failure | fasttrack-failure | out-of-memory) { ok:0, stopping:1, starting:2, fib-failure:3, net-failure:4, switch-failure:5, fasttrack-failure:6, out-of-memory:0xFFFFFFF4 }">L3HW 驱动的当前状态。</ArgTableRow>
<ArgTableRow arg="ipv4-routes-total" typ="num">由交换机驱动处理的 IPv4 路由总数。</ArgTableRow>
<ArgTableRow arg="ipv4-routes-hw" typ="num">硬件卸载的 IPv4 路由数量（又称硬件路由）。</ArgTableRow>
<ArgTableRow arg="ipv4-routes-cpu" typ="num">重定向到 CPU 的 IPv4 路由数量（也称为软件路由）。</ArgTableRow>
<ArgTableRow arg="ipv4-shortest-hw-prefix" typ="num">IPv4 的**最短硬件前缀（SHWP）**。如果整个 IPv4 路由表无法装入硬件内存，则采用**部分卸载**：前缀较长的路由被卸载到硬件，而前缀较短的路由被重定向到 CPU。该字段显示卸载到硬件内存的最短路由前缀（/x）。所有比该前缀更短的前缀均由 CPU 处理。`ipv4-shortest-hw-prefix=0` 表示整个 IPv4 路由表均已卸载到硬件内存。</ArgTableRow>
<ArgTableRow arg="ipv4-hosts" typ="num">硬件卸载的 IPv4 主机（/32 路由）数量。</ArgTableRow>
<ArgTableRow arg="ipv6-routes-total" typ="num">由交换机驱动程序处理的 IPv6 路由总数。</ArgTableRow>
<ArgTableRow arg="ipv6-routes-hw" typ="num">硬件卸载的 IPv6 路由数量（也称为硬件路由）。仅在启用 IPv6 硬件路由（`ipv6-hw=yes`）时显示。</ArgTableRow>
<ArgTableRow arg="ipv6-routes-cpu" typ="num">重定向到 CPU 的 IPv6 路由数量（也称为软件路由）。仅在启用 IPv6 硬件路由（`ipv6-hw=yes`）时显示。</ArgTableRow>
<ArgTableRow arg="ipv6-shortest-hw-prefix" typ="num">IPv6 的**最短硬件前缀（SHWP）**。如果整个 IPv6 路由表无法全部容纳到硬件内存中，则启用**部分卸载**：最长前缀卸载到硬件，较短前缀重定向到 CPU。此字段显示卸载到硬件内存的最短路由前缀（/x）。所有比此前缀更短的前缀均由 CPU 处理。`ipv6-shortest-hw-prefix=0` 表示整个 IPv6 路由表均卸载到硬件内存。仅在启用 IPv6 硬件路由（`ipv6-hw=yes`）时显示。</ArgTableRow>
<ArgTableRow arg="ipv6-hosts" typ="num">硬件卸载的 IPv6 主机数量（/128 路由）。仅在启用 IPv6 硬件路由（`ipv6-hw=yes`）时显示。</ArgTableRow>
<ArgTableRow arg="route-queue-size" typ="num" syscap="!switch-marvell">用于由交换机芯片驱动程序处理的队列中的路由数量。正常工作状态下，该字段为 0，表示所有路由均由驱动程序处理。</ArgTableRow>
<ArgTableRow arg="route-queue-rate" typ="num" syscap="!switch-marvell">路由被添加到队列中以供交换机驱动程序处理的速率（即 `route-queue-size` 每秒的增长速率）。</ArgTableRow>
<ArgTableRow arg="route-process-rate" typ="num" syscap="!switch-marvell">交换机驱动程序处理此前已入队路由的速率（即 `route-queue-size` 每秒的缩减速率）。</ArgTableRow>
<ArgTableRow arg="nexthop-cap" typ="num">交换机芯片提供的硬件 nexthop 条目的最大数量。</ArgTableRow>
<ArgTableRow arg="nexthop-usage" typ="num">当前正在使用的硬件 nexthop 条目数量。该计数包含交换机驱动程序为自身预留的条目，因此即使在未卸载任何路由之前，该值也不为零。经由单个网关的路由使用一个条目，而 ECMP 组的每条路径按权重单位各使用一个条目。</ArgTableRow>
<ArgTableRow arg="vxlan-mtu-packet-drop" typ="num" syscap="prestera-bc2">由于超出接口 MTU 设置而丢弃的 VXLAN 数据包数量。</ArgTableRow>
<ArgTableRow arg="fasttrack-ipv4-conns" typ="num" syscap="prestera-bc2">硬件卸载的 FastTrack 连接数量。仅当启用 FastTrack 连接的硬件卸载时才会显示该参数。</ArgTableRow>
<ArgTableRow arg="fasttrack-queue-size" typ="num" syscap="prestera-bc2">等待交换机芯片驱动程序处理的 FastTrack 连接队列中的连接数量。</ArgTableRow>
<ArgTableRow arg="fasttrack-queue-rate" typ="num" syscap="prestera-bc2">FastTrack 连接被添加到队列中、由交换机驱动处理的速率（即每秒 `fasttrack-queue-size` 连接数的增长率）。</ArgTableRow>
<ArgTableRow arg="fasttrack-process-rate" typ="num" syscap="prestera-bc2">交换机驱动处理此前已排队的 FastTrack 连接的速率（即每秒 `fasttrack-queue-size` 连接数的缩减率）。</ArgTableRow>
<ArgTableRow arg="fasttrack-hw-min-speed" typ="num" syscap="prestera-bc2">当用于存储 FastTrack 的硬件内存已满时，该字段显示硬件卸载的 FastTrack 连接的最低速度（以字节/秒为单位）。该参数仅在启用 FastTrack 连接的硬件卸载时显示。</ArgTableRow>
<ArgTableRow arg="fasttrack-hw-offloaded" typ="num" syscap="prestera-bc2">卸载到硬件的 FastTrack 连接数。该计数器每秒重置一次。</ArgTableRow>
<ArgTableRow arg="fasttrack-hw-unloaded" typ="num" syscap="prestera-bc2">从硬件上卸载（重定向到软件路由）的 FastTrack 连接数。计数器每秒重置。</ArgTableRow>
<ArgTableRow arg="lpm-cap" typ="num" syscap="!prestera-ac3">LPM 硬件表的大小（LPM = Longest Prefix Match）。LPM 存储用于硬件路由的路由索引。并非所有交换机芯片型号都使用 LPM，其他型号使用 TCAM。</ArgTableRow>
<ArgTableRow arg="lpm-usage" typ="num" syscap="!prestera-ac3">已使用的 LPM 块数量。</ArgTableRow>
<ArgTableRow arg="lpm-bank-cap" typ="num" syscap="!prestera-ac3">LPM 内存按 bank 组织。此值表示单个 bank 的大小（以 LPM 块为单位）。bank 大小取决于交换机芯片型号。lpm-cap / lpm-bank-cap = bank 数量。</ArgTableRow>
<ArgTableRow arg="lpm-bank-usage" typ="multi { array-id, lpm-bank: num
 }" syscap="!prestera-ac3">每个存储体的 LPM 使用量（以 LPM 块为单位）。</ArgTableRow>
<ArgTableRow arg="pbr-cap" typ="num" syscap="prestera-bc2">基于策略的路由（PBR）硬件表的大小。PBR 用于对 FastTrack 连接进行 NAT 卸载。</ArgTableRow>
<ArgTableRow arg="pbr-usage" typ="num" syscap="prestera-bc2">已使用的 PBR 条目数。</ArgTableRow>
<ArgTableRow arg="pbr-lpm-bank" typ="num" syscap="prestera-bc2">PBR 与路由表共享 LPM 内存存储体。该值显示与 PBR 共享的 LPM 存储体索引（0 = 第一个存储体）。</ArgTableRow>
<ArgTableRow arg="nat-usage" typ="num" syscap="prestera-bc2">已使用的 NAT 硬件条目数（用于 FastTrack 连接）。</ArgTableRow>
</ArgTable>
