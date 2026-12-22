---
sidebar_key: "cli-reference/interface/ethernet/switch/l3hw-settings/monitor"
sidebar_position: 2
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/l3hw-settings/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/l3hw-settings/monitor 
**系统能力：** rbswitch 和 crs_prestera
**类型：** Command

该命令用于监控交换芯片和 L3HW 相关驱动统计信息。

```ros
/interface/ethernet/switch/l3hw-settings/monitor
        ipv4-routes-total: 99363
           ipv4-routes-hw: 61250
          ipv4-routes-cpu: 38112
  ipv4-shortest-hw-prefix: 24
               ipv4-hosts: 87
        ipv6-routes-total: 15
           ipv6-routes-hw: 11
          ipv6-routes-cpu: 4
  ipv6-shortest-hw-prefix: 0
               ipv6-hosts: 7
         route-queue-size: 118
     fasttrack-ipv4-conns: 2031
   fasttrack-hw-min-speed: 0
              nexthop-cap: 8192
            nexthop-usage: 93
    vxlan-mtu-packet-drop: 0
```

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="state" typ="enum (ok | stopping | starting | fib-failure | net-failure | switch-failure | fasttrack-failure | out-of-memory) { ok:0, stopping:1, starting:2, fib-failure:3, net-failure:4, switch-failure:5, fasttrack-failure:6, out-of-memory:0xFFFFFFF4 }">L3HW 驱动的当前状态。</ArgTableRow>
<ArgTableRow arg="ipv4-routes-total" typ="num">由交换机驱动处理的 IPv4 路由总数。</ArgTableRow>
<ArgTableRow arg="ipv4-routes-hw" typ="num">硬件卸载的 IPv4 路由数。</ArgTableRow>
<ArgTableRow arg="ipv4-routes-cpu" typ="num">重定向到 CPU 的 IPv4 路由数。</ArgTableRow>
<ArgTableRow arg="ipv4-shortest-hw-prefix" typ="num">IPv4 的**最短硬件前缀（SHWP）**。如果整个 IPv4 路由表无法装入硬件内存，则采用**部分卸载**：前缀较长的路由被卸载到硬件，而前缀较短的路由被重定向到 CPU。该字段显示卸载到硬件内存的最短路由前缀（/x）。所有比该前缀更短的前缀均由 CPU 处理。`ipv4-shortest-hw-prefix=0` 表示整个 IPv4 路由表均已卸载到硬件内存。</ArgTableRow>
<ArgTableRow arg="ipv4-hosts" typ="num">硬件卸载的 IPv4 主机（/32 路由）数量。</ArgTableRow>
<ArgTableRow arg="ipv6-routes-total" typ="num">由交换机驱动程序处理的 IPv6 路由总数。</ArgTableRow>
<ArgTableRow arg="ipv6-routes-hw" typ="num">硬件卸载的 IPv6 路由数量（也称为硬件路由）。仅在启用 IPv6 硬件路由（`ipv6-hw=yes`）时显示。</ArgTableRow>
<ArgTableRow arg="ipv6-routes-cpu" typ="num">重定向到 CPU 的 IPv6 路由数量（也称为软件路由）。仅在启用 IPv6 硬件路由（`ipv6-hw=yes`）时显示。</ArgTableRow>
<ArgTableRow arg="ipv6-shortest-hw-prefix" typ="num">IPv6 的**最短硬件前缀（SHWP）**。如果整个 IPv6 路由表无法全部容纳到硬件内存中，则启用**部分卸载**：最长前缀卸载到硬件，较短前缀重定向到 CPU。此字段显示卸载到硬件内存的最短路由前缀（/x）。所有比此前缀更短的前缀均由 CPU 处理。`ipv6-shortest-hw-prefix=0` 表示整个 IPv6 路由表均卸载到硬件内存。仅在启用 IPv6 硬件路由（`ipv6-hw=yes`）时显示。</ArgTableRow>
<ArgTableRow arg="ipv6-hosts" typ="num">硬件卸载的 IPv6 主机数量（/128 路由）。</ArgTableRow>
<ArgTableRow arg="route-queue-size" typ="num" syscap="!switch-marvell">用于由交换机芯片驱动程序处理的队列中的路由数量。正常工作状态下，该字段为 0，表示所有路由均由驱动程序处理。</ArgTableRow>
<ArgTableRow arg="nexthop-cap" typ="num">交换芯片提供的硬件 nexthop 条目最大数量。</ArgTableRow>
<ArgTableRow arg="nexthop-usage" typ="num">当前正在使用的硬件 nexthop 条目数量。该计数包含交换驱动为自身保留的条目，因此即使在未卸载任何路由之前，该计数也不会为零。经由单个网关的路由使用一个条目，而 ECMP 组中的每条路径按每单位权重使用一个条目。</ArgTableRow>
<ArgTableRow arg="vxlan-mtu-packet-drop" typ="num" syscap="prestera-bc2">由于超出接口 MTU 设置而丢弃的 VXLAN 数据包数量。</ArgTableRow>
<ArgTableRow arg="fasttrack-ipv4-conns" typ="num" syscap="prestera-bc2">硬件卸载的 FastTrack 连接数量。仅当启用 FastTrack 连接的硬件卸载时才会显示该参数。</ArgTableRow>
<ArgTableRow arg="fasttrack-hw-min-speed" typ="num" syscap="prestera-bc2">当用于存储 FastTrack 的硬件内存已满时，该字段显示硬件卸载的 FastTrack 连接的最低速度（以字节/秒为单位）。该参数仅在启用 FastTrack 连接的硬件卸载时显示。</ArgTableRow>
</ArgTable>
