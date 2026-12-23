---
sidebar_key: "cli-reference/ipv6/settings"
sidebar_position: 10
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/settings 
**类型：** Settings Directory

该菜单用于配置各种与 IPv6 相关的内核参数和系统级网络参数。这些设置控制操作系统如何处理 IP 流量和网络通信。

:::note
更改 IPv6 设置不会动态删除现有的 SLAAC 配置，需要重启路由器。
:::

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="disable-ipv6" typ="bool">全局禁用或启用 IPv6。禁用后，可阻止生成链路本地地址。</ArgTableRow>
<ArgTableRow arg="forward" typ="bool">启用或禁用接口间的数据包转发。</ArgTableRow>
<ArgTableRow arg="multipath-hash-policy" typ="enum (l3 | l4 | l3-inner) { l3:0, l4:1, l3-inner:2 }">
为 [ECMP](/docs/user-guides/routing-and-networking-protocols/routing-decision#multipath-ecmp-routes) 路由指定 IPv6 哈希策略：
- l3 - 对源 IP、目的 IP、流标签和 IP 协议进行三层哈希。
- l3-inner - 三层哈希，或在可用时进行内层三层哈希。
- l4 - 对源 IP、目的 IP、IP 协议、源端口和目的端口进行四层哈希。
启用 [L3 hardware offloading](/docs/bridging-and-switching/l3-hardware-offloading) 后，由硬件转发的 ECMP 使用交换芯片自身的哈希掩码，该掩码包含适用于 TCP/UDP 的 L4 端口；所配置的策略将被忽略。经 FastTrack 卸载的连接遵循内核 FIB 查找，可能选择不同的下一跳。[FastPath](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path) 对 IPv4 和 IPv6 流量应用 `l4` 策略。FastPath 不读取内层报头，因此 `l3-inner` 策略无法为 FastPath 缓存的流量提供按流分发。
</ArgTableRow>
<ArgTableRow arg="accept-redirects" typ="bool">接受或拒绝 ICMP 重定向消息。在主机上启用，在路由器上禁用。</ArgTableRow>
<ArgTableRow arg="accept-router-advertisements" typ="enum (no | yes-if-forwarding-disabled | yes) { no:0, yes-if-forwarding-disabled:1, yes:2 }">控制是否接受路由器通告（RA）消息。启用后，路由器使用[无状态地址配置](/docs/system-information-and-utilities/neighbor-discovery)获取地址。</ArgTableRow>
<ArgTableRow arg="accept-router-advertisements-on" typ="enum">指定用于监听传入路由器通告（RA）的接口。</ArgTableRow>
<ArgTableRow arg="disable-link-local-address" typ="bool">在非 VPN 接口上禁用自动链路本地地址生成。为每个接口手动分配链路本地地址时使用此选项。默认：否。如需替换某个接口上自动生成的地址，请改用该手动 IPv6 地址的 `auto-link-local` 属性。</ArgTableRow>
<ArgTableRow arg="stale-neighbor-detect-interval" typ="num">设置系统检查过期 IPv6 邻居条目并对其进行探测以验证可达性的间隔。</ArgTableRow>
<ArgTableRow arg="stale-neighbor-timeout" typ="num">过期 IPv6 邻居条目被清除前的超时时间。</ArgTableRow>
<ArgTableRow arg="min-neighbor-entries" typ="num">设置设备必须为其分配内存的 IPv6 邻居条目的最小数量。</ArgTableRow>
<ArgTableRow arg="soft-max-neighbor-entries" typ="num">设置系统应处理的 IPv6 邻居条目的预期最大数量。</ArgTableRow>
<ArgTableRow arg="max-neighbor-entries" typ="num">
设置 IPv6 邻居表项的最大数量。自 RouterOS 7.1 版本起，默认值取决于已安装的 RAM：
- 64 MiB 时为 1024
- 128 MiB 时为 2048
- 256 MiB 时为 4096
- 512 MiB 时为 8192
- 1024 MiB 或更高时为 16384
将值设置为高于默认值会增加内存耗尽的风险。
</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="bool">为 IPv6 流量启用 [Fast Path](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path)。</ArgTableRow>
</ArgTable>
Fasttrack 和 fastpath 的值为自该功能上次启用或系统重启以来的累计值。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="ipv6-fast-path-active" typ="bool">表示 IPv6 快速路径功能当前是否处于活动状态。</ArgTableRow>
<ArgTableRow arg="ipv6-fast-path-packets" typ="num">通过 IPv6 快速路径处理的数据包总数。</ArgTableRow>
<ArgTableRow arg="ipv6-fast-path-bytes" typ="num">通过 IPv6 快速路径处理的字节总数。</ArgTableRow>
<ArgTableRow arg="ipv6-fasttrack-active" typ="bool">指示 IPv6 fasttrack 功能当前是否已激活。</ArgTableRow>
<ArgTableRow arg="ipv6-fasttrack-packets" typ="num">已通过 IPv6 fasttrack 处理的数据包总数。</ArgTableRow>
<ArgTableRow arg="ipv6-fasttrack-bytes" typ="num">已通过 IPv6 fasttrack 处理的字节总数。</ArgTableRow>
</ArgTable>
