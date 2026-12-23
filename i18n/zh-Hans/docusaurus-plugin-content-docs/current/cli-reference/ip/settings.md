---
sidebar_key: "cli-reference/ip/settings"
sidebar_position: 21
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/ip/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/settings 
**类型：** Settings Directory

该菜单用于配置各种与 IPv4 和 IPv6 相关的内核及系统级网络参数。这些设置控制操作系统如何处理 IP 流量和网络通信。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ip-forward" typ="bool">启用或禁用接口之间的数据包转发。对于路由器，按照 [RFC 1812](https://tools.ietf.org/html/rfc1812) 将所有配置参数重置为默认值。</ArgTableRow>
<ArgTableRow arg="send-redirects" typ="bool">发送 ICMP 重定向。在路由器上启用此功能。</ArgTableRow>
<ArgTableRow arg="accept-source-route" typ="bool">接受带有 SRR 选项的数据包。接受源路由（SSRR/LSRR）数据包存在众所周知的安全风险，即可能被用于源地址欺骗，除非网络配置需要，否则应保持禁用。</ArgTableRow>
<ArgTableRow arg="accept-redirects" typ="bool">接受 ICMP 重定向消息。在主机上启用，在路由器上禁用。</ArgTableRow>
<ArgTableRow arg="secure-redirects" typ="bool">仅接受默认网关列表中列出的网关发送的 ICMP 重定向消息。</ArgTableRow>
<ArgTableRow arg="rp-filter" typ="enum (no | strict | loose) { no:0, strict:1, loose:2 }">
启用或禁用源地址验证。
- `no` - 不验证源地址。
- `strict` - 严格模式，如 [RFC 3704](https://tools.ietf.org/html/rfc3704) 中定义的严格反向路径。每个传入数据包都会对照 FIB 进行检查，如果接口不是最佳反向路径，数据包检查将失败。默认情况下，检查失败的数据包会被丢弃。
- `loose` - 宽松模式，如 [RFC 3704](https://tools.ietf.org/html/rfc3704) 中定义的宽松反向路径。每个传入数据包的源地址都会对照 FIB 进行检查，如果无法通过任何接口到达该源地址，数据包检查将失败。
[RFC 3704](https://tools.ietf.org/html/rfc3704) 建议启用 `strict` 模式以防止 DDoS 攻击中的 IP 欺骗。
如果使用非对称路由、复杂路由或 VRRP，则 `strict` 模式会导致问题，此时应改为启用 `loose` 模式。
</ArgTableRow>
<ArgTableRow arg="ipv4-multipath-hash-policy" typ="enum (l3 | l4 | l3-inner) { l3:0, l4:1, l3-inner:2 }">
用于 [ECMP](/docs/user-guides/routing-and-networking-protocols/routing-decision#multipath-ecmp-routes) 路由的 IPv4 哈希策略。
- l3 - 对源 IP 地址和目的 IP 地址进行三层哈希。
- l3-inner - 执行三层哈希，或在可用时执行内层三层哈希。
- l4 - 对源 IP 地址、目的 IP 地址、IP 协议、源端口和目的端口进行四层哈希。
启用 [L3 hardware offloading](/docs/bridging-and-switching/l3-hardware-offloading) 后，由硬件转发的 ECMP 使用交换芯片自身的哈希掩码，其中对 TCP/UDP 包含 L4 端口；已配置的策略会被忽略。FastTrack 卸载的连接遵循内核 FIB 查找，可能选择不同的 nexthop。[FastPath](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path) 对 IPv4 和 IPv6 流量应用 `l4` 策略。FastPath 不读取内层头部，因此 `l3-inner` 策略无法为 FastPath 缓存的流量提供按流分发。
</ArgTableRow>
<ArgTableRow arg="tcp-syncookies" typ="bool">当套接字的 SYN backlog 队列溢出时发送 syncookies。这有助于防止 SYN flood 攻击。不过，syncookies 违反 TCP 协议并会阻止使用 TCP 扩展，可能降低某些服务的性能（例如 SMTP 中继）。你的客户端和与你联系的中继可能会察觉到这种性能下降。</ArgTableRow>
<ArgTableRow arg="tcp-timestamps" typ="enum (disabled | random-offset | enabled) { disabled:0, random-offset:1, enabled:2 }">启用或禁用 TCP 时间戳，或为 TCP 时间戳添加随机偏移（默认行为）。禁用时间戳有助于减小性能下降的尖峰。</ArgTableRow>
<ArgTableRow arg="max-neighbor-entries" typ="num">
设置 Linux `gc_thresh3`。ARP 表中允许的邻居数量上限。默认值取决于已安装的内存大小。可以设置高于默认值的数值，但会增加内存耗尽的风险。
特定内存大小对应的默认值：
- 64 MiB 时为 2048，
- 128 MiB 时为 4096，
- 256 MiB 时为 8192，
- 512 MiB 或更高时为 16384。
ARP 缓存用于存储 ARP 条目，如果其中某些条目不完整，它们可能在缓存中无限期保留。只有当缓存中的条目数量少于允许上限的四分之一时，才会出现这种情况。这样做的目的是避免在 ARP 表尚未接近满载时无谓地运行垃圾回收器。
</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="time">在所有使用 ARP 的接口上设置 Linux 的 `base_reachable_time`（`base_reachable_time_ms`）。ARP 条目的初始有效性在发现邻居后从区间 [`timeout/2 - 3*timeout/2`] 中选取（默认从 15s 到 45s）。可以使用后缀 ms、s、m、h、d 分别表示毫秒、秒、分钟、小时或天。如果未设置后缀，则使用秒（s）。该参数表示在此期间内如果没有人与特定 MAC/IP 通信，一条有效的 ARP 记录在多长时间内被视为完整。该参数并不表示 ARP 条目从 ARP 缓存中删除的时间（请参阅 `max-neighbor-entries` 设置）。</ArgTableRow>
<ArgTableRow arg="icmp-rate-limit" typ="num">限制类型匹配 icmp-rate-mask 的 ICMP 数据包向特定目标发送的最大速率。值为 `0` 表示禁用限制，其他值表示响应之间的最小间隔时间（毫秒）。</ArgTableRow>
<ArgTableRow arg="icmp-rate-mask" typ="num">用于限制速率的 ICMP 类型掩码。详情请参阅 [Linux 手册页](http://man7.org/linux/man-pages/man7/icmp.7.html)。</ArgTableRow>
<ArgTableRow arg="icmp-errors-use-inbound-interface-address" typ="bool">启用后，发送 ICMP 错误消息回复时，其源地址将与导致该错误的接收接口的主地址相同。此选项用于复杂网络调试。</ArgTableRow>
<ArgTableRow arg="ipv4-high-fragment-thresh" typ="num">
设置内核可用于所有分片重组队列（每个接口和每个流）的总内存上限（以字节为单位）。当缓存使用的总内存达到此限制时，内核开始丢弃新到达的分片，从而导致数据包被丢弃。提高该限制可降低在高分片场景（例如使用 VPN 的高吞吐链路或受 MTU 限制的路径）下发生丢弃的几率，但同时也会提高可占用的最大 RAM 容量。
默认值取决于已安装的 RAM 容量：
- 64 MiB RAM：512 KiB，
- 128 MiB RAM：1024 KiB，
- 256 MiB RAM：2048 KiB，
- 512 MiB RAM：4096 KiB，
- 1 GiB RAM：16 MiB，
- 2 GiB 或更高 RAM：32 MiB。
</ArgTableRow>

<ArgTableRow arg="ipv4-fragment-time" typ="num">在内存中保留 IPv4 分片的时间，单位为秒。</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="bool">允许 [Fast Path](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path)</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="ipv4-fast-path-active" typ="bool">指示 fast-path 是否启用。</ArgTableRow>
<ArgTableRow arg="ipv4-fast-path-packets" typ="num">经 fast-path 处理的数据包数量。</ArgTableRow>
<ArgTableRow arg="ipv4-fast-path-bytes" typ="num">经 fast-path 处理的字节数量。</ArgTableRow>
<ArgTableRow arg="ipv4-fasttrack-active" typ="bool">指示 fasttrack 是否启用。</ArgTableRow>
<ArgTableRow arg="ipv4-fasttrack-packets" typ="num">快速跟踪的数据包数量。</ArgTableRow>
<ArgTableRow arg="ipv4-fasttrack-bytes" typ="num">快速跟踪的字节数。</ArgTableRow>
</ArgTable>
