---
sidebar_key: "cli-reference/interface/ethernet"
title: "ethernet"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

-----------

## interface/ethernet
**类型：** 目录

以太网接口：链路模式、流量控制、SFP 设置、PoE 输出、ARP 和 Loop Protect。指南：[以太网](./ethernet.md)。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">接口已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">该接口正在运行。部分接口没有运行检查，始终报告为正在运行。</ArgTableRow>
<ArgTableRow arg="S" typ="slave">该接口是另一个接口的从属接口，例如 [bridge](../../bridging-and-switching.md) 或 [bonding](./bonding.md) 接口的端口。</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string">接口的名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">三层最大传输单元。高于 `l2mtu` 的取值会被降低为 `l2mtu`，因此请先提高 `l2mtu`。默认值：`1500`。</ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num">L2 最大传输单元：不含 MAC 帧头的最大帧，上限为 `/interface` 中的 `max-l2mtu`。更改该值可能会使设备的所有接口重新加载（链路断开并重新连接），详情请参阅 [RouterOS 中的 MTU](../../hardware/mtu-in-routeros.md)。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">接口的 MAC 地址。[`reset-mac-address`](./ethernet/reset-mac-address.md) 会将其恢复为 `orig-mac-address`。</ArgTableRow>
<ArgTableRow arg="orig-mac-address" typ="macAddr">接口的原始 MAC 地址，由制造商设置。</ArgTableRow>
<ArgTableRow arg="disable-running-check" typ="bool" syscap="uefi">是否跳过链路检测。设为 `no` 时，路由器会检测接口是否已连接到网络中的设备。仅适用于 CHR 和 x86。默认值：`yes`，因为较旧的网卡不支持该检测。</ArgTableRow>
<ArgTableRow arg="auto-negotiation" typ="bool">接口是否根据 `advertise` 中的模式与对端协商链路模式。禁用时（强制模式），接口仅使用 `speed` 中的链路模式和 `fec-mode` 中的 FEC 模式：两端必须设置相同。两端协商的方式取决于接口以及线缆或模块，请参阅[自动协商和强制链路模式](./ethernet.md#auto-negotiation-and-forced-link-mode)。不要只在一端禁用自动协商，否则以太网接口可能无法正常工作。例如，一端强制为 `100M-baseT-full` 时，协商的一端会以半双工运行。自动协商禁用时不支持千兆和 NBASE-T 双绞线链路。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="advertise" typ="multi { array-id }">接口在自动协商时提供的链路模式，请参阅[通告](./ethernet.md#advertise)。允许使用多个链路模式。通告比接口支持的更快的链路模式可能导致未定义的行为。</ArgTableRow>
<ArgTableRow arg="tx-flow-control" typ="enum (off | on | auto) { off:0, on:1, auto:2 }">
端口是否向对端发送暂停帧，以暂时停止其传输。仅当路由器的输出接口拥塞且数据包无法传输时，才会发送暂停帧。
- `off`（默认）- 端口不发送暂停帧。
- `on` - 端口发送暂停帧。
- `auto` - 与 `on` 相同，但当 `auto-negotiation=yes` 时：此时流控会结合对端通告的内容进行协商。
在分配了 PFC 配置文件的交换机端口上忽略（内置 `disabled` 配置文件除外），参见 [基于优先级的流控（PFC）](../../bridging-and-switching/quality-of-service.md#priority-based-flow-control-pfc)。
在 Marvell-98DX3257 交换芯片的 1 Gbps 以太网接口上不工作（例如 CRS354 系列）。
</ArgTableRow>
<ArgTableRow arg="rx-flow-control" typ="enum (off | on | auto) { off:0, on:1, auto:2 }">
端口是否处理接收到的暂停帧，并在需要时暂停其传输。
- `off`（默认）- 端口忽略暂停帧。
- `on` - 端口处理暂停帧。
- `auto` - 与 `on` 相同，但当 `auto-negotiation=yes` 时：流量控制会结合对端通告的内容进行确定。
在分配了 PFC 配置文件的交换机端口上忽略（内置 `disabled` 配置文件除外），参见 [基于优先级的流量控制（PFC）](../../bridging-and-switching/quality-of-service.md#priority-based-flow-control-pfc)。
在 Marvell-98DX3257 交换芯片的 1 Gbps 以太网接口上不工作（例如 CRS354 系列）。
</ArgTableRow>
<ArgTableRow arg="cable-settings" typ="enum (short | standard | default) { short:0, standard:1, default:2 }">电缆长度设置。仅适用于 NS DP83815/6 网卡。默认值：`default`。</ArgTableRow>
<ArgTableRow arg="mdix-enable" typ="bool">端口是否启用自动 MDI/MDI-X 交叉线纠正。仅部分硬件可更改，例如 RB500 的 ether1；在其他硬件上固定为 `yes`。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="speed" typ="enum (10M-baseT-half | 10M-baseT-full | 100M-baseT-half | 100M-baseT-full | 1G-baseT-half | 1G-baseT-full | 10G-baseT | 2.5G-baseT | 2.5G-baseX | 5G-baseT | 40G-baseCR4 | 40G-baseSR4-LR4 | 25G-baseCR | 25G-baseSR-LR | 50G-baseCR2 | 100G-baseSR4-LR4 | 100G-baseCR4 | 50G-baseSR2-LR2 | 1G-baseX | 10G-baseCR | 10G-baseSR-LR | 50G-baseSR-LR | 50G-baseCR | 100G-baseSR2-LR2 | 100G-baseCR2 | 200G-baseSR4-LR4 | 200G-baseCR4 | 400G-baseSR8-LR8 | 400G-baseCR8 | 100M-baseFX-half | 100M-baseFX-full)">当 `auto-negotiation=no` 时接口使用的链路模式。只允许一种链路模式。使用快于接口所支持速度的链路模式可能导致未定义行为。链路模式列于 [Advertise](./ethernet.md#advertise)。</ArgTableRow>
<ArgTableRow arg="poe-out" typ="enum (off | auto-on | forced-on | forced-on-a | forced-on-bt) { off:0, auto-on:1, forced-on:2, forced-on-a:3, forced-on-bt:4 }" syscap="poe">
端口的 PoE out 状态，请参阅 [PoE-Out](../../hardware/poe-out.md)。无论处于何种状态，短路和过载保护始终开启。
- `auto-on`（默认）- 端口先检测所连接设备的电阻，仅当电阻处于 3 kΩ 至 26.5 kΩ 范围内时才供电。
- `forced-on` - 禁用电阻检测，始终在 B 对（备用）上供电。
- `forced-on-a` - 与 `forced-on` 相同，但在 A 对（主用）上供电。仅适用于支持 802.3bt PoE out 的 PSE。
- `forced-on-bt` - 与 `forced-on` 相同，但在全部 4 对上供电。仅适用于支持 802.3bt PoE out 的 PSE，且只能通过 CLI 设置：WinBox 和 WebFig 无法选择该项。
- `off` - 关闭该端口的所有检测和供电。
</ArgTableRow>
<ArgTableRow arg="poe-voltage" typ="enum (auto | low | high) { auto:0, low:1, high:2 }" syscap="poe">选择两种 PoE 输出电压之一。仅对支持可切换电压模式的 PSE 生效，详情请参阅 [PoE-Out](../../hardware/poe-out.md)。默认值：`auto`。</ArgTableRow>
<ArgTableRow arg="poe-priority" typ="num" syscap="poe">当达到 PoE 总输出上限时 PoE 输出端口的重要性：优先级最低的端口最先断电。`0` 为最高优先级，`99` 为最低优先级。两个或更多端口优先级相同时，端口号最小的端口优先级更高。路由器每 6 秒检查一次因优先级而被关闭的端口是否可以重新供电。默认值：`10`。</ArgTableRow>
<ArgTableRow arg="power-cycle-ping-enabled" typ="bool" syscap="poe">当 `power-cycle-ping-address` 处的宿主不响应 ICMP 或 MAC-Telnet 数据包时，是否对 PoE 输出端口进行断电重启。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="power-cycle-ping-address" typ="alt { ip: ipAddr
, ipv6: ip6Addr
, mac: macAddr
 }" syscap="poe">要监控的受电设备的地址：IPv4、IPv6 或 MAC。对于 IP 地址，路由器需要到该设备的活动路由。对于 MAC 地址，路由器仅从此接口发送 MAC-Telnet Ping 请求。使用网桥 VLAN 过滤或 VLAN 交换时，请使用 IP 地址。详情请参阅 [PoE-Out](../../hardware/poe-out.md)。</ArgTableRow>
<ArgTableRow arg="power-cycle-ping-timeout" typ="time" syscap="poe">当受监控主机在该时间长度内无响应时，PoE out 端口会关闭 5 秒。取值范围：0..1h。默认值：`5s`。</ArgTableRow>
<ArgTableRow arg="power-cycle-interval" typ="alt { symbolic-names: enum (none) { none:0 }
, time-interval: time
 }" syscap="poe">定期对 PoE out 端口执行断电重启：每隔一个间隔，电源关闭 5 秒后再重新开启。与 `power-cycle-ping-enabled` 无关。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="sfp-rate-select" typ="enum (low | high)">控制 SFP 模块的速率选择引脚。默认值：`high`。</ArgTableRow>
<ArgTableRow arg="sfp-ignore-rx-los" typ="bool">是否忽略 SFP 模块报告的信号丢失（RX LOS）。默认：`no`。</ArgTableRow>
<ArgTableRow arg="combo-mode" typ="enum (auto | copper | sfp) { auto:0, copper:1, sfp:2 }">
选择 combo 接口使用哪个端口。
- `auto`（默认）- 最先连接的端口建立链路。如果该链路发生故障，另一个端口会尝试建立新链路。重启后，任一端口都可能处于工作状态：先建立链路的那个端口。
- `copper` - 接口仅通过 RJ45 以太网端口工作。
- `sfp` - 接口仅通过 SFP/SFP+ 插槽工作。
</ArgTableRow>
<ArgTableRow arg="fec-mode" typ="enum (off | auto | fec74 | fec91) { off:0, auto:1, fec74:2, fec91:3 }">
前向纠错（FEC）模式。两端使用相同模式，参见 [FEC](./ethernet.md#fec)。FEC 不匹配可能导致链路无法工作，甚至出现虚假的链路连通状态。建议启用 FEC，尤其是在 CRS3xx 和 CRS5xx 系列交换机之间的链路上，因为某些光模块依赖 MAC 的 FEC 功能。
- `auto`（默认）- 在 CRS8xx 交换机上，对于 25 Gbit/s 及更高速率的 DAC 链路，两端会协商 FEC 模式。在其他情况下，与 `off` 相同。
- `fec74` - IEEE 802.3 clause 74 FEC（FC-FEC），适用于 25、40 和 50 Gbit/s 链路模式。
- `fec91` - IEEE 802.3 clause 91 FEC（RS-FEC），适用于 25、50、100、200 和 400 Gbit/s 链路模式。
- `off` - 无 FEC。
</ArgTableRow>
<ArgTableRow arg="sfp-shutdown-temperature" typ="num">接口暂时关闭时的模块温度（单位：摄氏度）。默认值：SFP、SFP+ 和 SFP28 接口为 `95`，QSFP+ 和 QSFP28 接口为 `80`。</ArgTableRow>
<ArgTableRow arg="passthrough-interface" typ="iface_enum { none:0 }" syscap="pcie_passthrough">在 CCR2004-1G-2XS-PCIe 上将接口设置为直通模式。默认情况下，PCIe 接口会显示为四个虚拟以太网接口：其中两个接口以直通模式连接到 25G SFP28 插槽，另外两个接口与千兆以太网端口桥接，用于管理访问。</ArgTableRow>
<ArgTableRow arg="ploam-password" typ="string"></ArgTableRow>
<ArgTableRow arg="loid" typ="string"></ArgTableRow>
<ArgTableRow arg="loid-password" typ="string"></ArgTableRow>
<ArgTableRow arg="vendor-id" typ="string"></ArgTableRow>
<ArgTableRow arg="serial-number" typ="string"></ArgTableRow>
<ArgTableRow arg="equipment-id" typ="string"></ArgTableRow>
<ArgTableRow arg="registration-id" typ="string"></ArgTableRow>
<ArgTableRow arg="sw-version" typ="string"></ArgTableRow>
<ArgTableRow arg="hw-version" typ="string"></ArgTableRow>
<ArgTableRow arg="omcc-version" typ="enum (v1.0 | v1.1 | v1.2 | v1.3 | v1.4 | v1.5 | v1.6 | v1.0-ext | v1.1-ext | v1.2-ext | v1.3-ext | v1.4-ext | v1.5-ext)"></ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">
地址解析协议模式。
- `enabled`（默认）- 接口使用 ARP。
- `disabled` - 接口不使用 ARP。
- `local-proxy-arp` - 路由器在接口上执行代理 ARP，并将响应发送到同一接口。
- `proxy-arp` - 路由器在接口上执行代理 ARP，并将响应发送到其他接口。
- `reply-only` - 接口仅回复来自 [ARP 表](../ip/arp.md) 中静态条目的 IP 和 MAC 地址对的请求。不会存储动态条目，因此必须存在静态条目，通信才能正常工作。
</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">ARP 记录在其 IP 地址不再收到数据包后，在 ARP 表中保留多长时间。`auto` 使用 `/ip/settings` 中的 `arp-timeout`，默认为 30s。默认值：`auto`。</ArgTableRow>
<ArgTableRow arg="arp-accept" typ="bool">是否接受尚未加入 ARP 表的设备发送的免费 ARP（GARP）帧。设为 `no` 时，不会创建新的 ARP 条目；设为 `yes` 时，会创建新的 ARP 条目。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="loop-protect" typ="enum (default | off | on) { default:0, off:1, on:2 }">启用或禁用接口上的 [Loop Protect](../../bridging-and-switching/user-guides/loop-protect.md)。`default` 等同于 `off`。默认：`default`。</ArgTableRow>
<ArgTableRow arg="loop-protect-send-interval" typ="time">接口上发送 Loop Protect 数据包的频率。默认：`5s`。</ArgTableRow>
<ArgTableRow arg="loop-protect-disable-time" typ="time">检测到环路时接口被禁用的时长。`0` 表示永久禁用接口。默认：`5m`。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="default-name" typ="string">接口的厂商设置名称。</ArgTableRow>
<ArgTableRow arg="switch" typ="enum" syscap="switch">接口所属的交换机芯片，例如 `switch1`。</ArgTableRow>
<ArgTableRow arg="loop-protect-status" typ="enum (off | on | disabled) { off:1, on:2, disabled:3 }">
接口的 Loop Protect 状态。
- `on` - Loop Protect 已启用：接口发送并监听 Loop Protect 数据包。
- `off` - Loop Protect 已禁用。
- `disabled` - Loop Protect 已启用，且接口已收到 Loop Protect 数据包并禁用自身以防止环路。
</ArgTableRow>
<ArgTableRow arg="driver-rx-byte" typ="multi { counter: num
 }">设备 CPU 接收的总字节数。</ArgTableRow>
<ArgTableRow arg="driver-rx-packet" typ="multi { counter: num
 }">设备 CPU 接收的总数据包数。</ArgTableRow>
<ArgTableRow arg="driver-tx-byte" typ="multi { counter: num
 }">设备 CPU 发送的总字节数。</ArgTableRow>
<ArgTableRow arg="driver-tx-packet" typ="multi { counter: num
 }">设备 CPU 发送的总数据包数。</ArgTableRow>
<ArgTableRow arg="rx-bytes" typ="multi { counter: num
 }">接收字节总数。</ArgTableRow>
<ArgTableRow arg="rx-packet" typ="multi { counter: num
 }">已接收数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-too-short" typ="multi { counter: num
 }">接收到的短于最小 64 字节的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-64" typ="multi { counter: num
 }">接收到的 64 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-65-127" typ="multi { counter: num
 }">接收到的 65 至 127 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-128-255" typ="multi { counter: num
 }">接收的 128 至 255 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-256-511" typ="multi { counter: num
 }">接收的 256 至 511 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-512-1023" typ="multi { counter: num
 }">接收的 512 至 1023 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-1024-1518" typ="multi { counter: num
 }">接收的 1024 至 1518 字节帧总数。</ArgTableRow>
<ArgTableRow arg="rx-1519-max" typ="multi { counter: num
 }">接收到的 1519 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-too-long" typ="multi { counter: num
 }">接收到的超过网络设备支持的最大帧大小的帧总数，请参阅 `/interface` 中的 `max-l2mtu`。</ArgTableRow>
<ArgTableRow arg="rx-broadcast" typ="multi { counter: num
 }">接收到的广播帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-pause" typ="multi { counter: num
 }">接收到的暂停帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-multicast" typ="multi { counter: num
 }">接收到的组播帧总数。</ArgTableRow>
<ArgTableRow arg="rx-fcs-error" typ="multi { counter: num
 }">接收到的校验和错误的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-align-error" typ="multi { counter: num
 }">接收到的对齐错误事件总数：位未按八位组边界对齐的帧。</ArgTableRow>
<ArgTableRow arg="rx-fragment" typ="multi { counter: num
 }">接收到的分片帧总数（与 IP 分片无关）。</ArgTableRow>
<ArgTableRow arg="rx-overflow" typ="multi { counter: num
 }">接收到的溢出帧总数，当设备资源不足以接收帧时可能导致该情况。</ArgTableRow>
<ArgTableRow arg="rx-control" typ="multi { counter: num
 }">接收到的控制帧或暂停帧总数。</ArgTableRow>
<ArgTableRow arg="rx-unknown-op" typ="multi { counter: num
 }">接收到的以太网协议未知的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-length-error" typ="multi { counter: num
 }">接收到的帧长度错误的帧总数。</ArgTableRow>
<ArgTableRow arg="rx-code-error" typ="multi { counter: num
 }">接收到的代码错误帧总数。</ArgTableRow>
<ArgTableRow arg="rx-carrier-error" typ="multi { counter: num
 }">接收到的载波侦听错误帧总数。</ArgTableRow>
<ArgTableRow arg="rx-jabber" typ="multi { counter: num
 }">接收到的 jabber 帧总数：即发送长度超过最大帧长的帧。</ArgTableRow>
<ArgTableRow arg="rx-drop" typ="multi { counter: num
 }">已丢弃的接收数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-ip-header-checksum-error" typ="multi { counter: num
 }">接收到的 IP 报头校验和错误帧总数。</ArgTableRow>
<ArgTableRow arg="rx-tcp-checksum-error" typ="multi { counter: num
 }">接收到的带有 TCP 首部校验和错误的数据帧总数。</ArgTableRow>
<ArgTableRow arg="rx-udp-checksum-error" typ="multi { counter: num
 }">接收到的带有 UDP 首部校验和错误的数据帧总数。</ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="multi { counter: num
 }">发送的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-packet" typ="multi { counter: num
 }">已发送数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-too-short" typ="multi { counter: num
 }">发送的长度小于最小 64 字节的数据帧总数。</ArgTableRow>
<ArgTableRow arg="tx-64" typ="multi { counter: num
 }">发送的 64 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-65-127" typ="multi { counter: num
 }">发送的 65 到 127 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-128-255" typ="multi { counter: num
 }">发送的 128 到 255 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-256-511" typ="multi { counter: num
 }">发送的 256 到 511 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-512-1023" typ="multi { counter: num
 }">发送的 512 至 1023 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-1024-1518" typ="multi { counter: num
 }">发送的 1024 至 1518 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-1519-max" typ="multi { counter: num
 }">发送的 1519 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-too-long" typ="multi { counter: num
 }">发送的超过最大帧大小的帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-broadcast" typ="multi { counter: num
 }">传输的广播帧总数。</ArgTableRow>
<ArgTableRow arg="tx-pause" typ="multi { counter: num
 }">传输的暂停帧总数。</ArgTableRow>
<ArgTableRow arg="tx-multicast" typ="multi { counter: num
 }">传输的多播帧总数。</ArgTableRow>
<ArgTableRow arg="tx-underrun" typ="multi { counter: num
 }">欠载帧总数，当设备资源不足以传输帧时可能出现。</ArgTableRow>
<ArgTableRow arg="tx-collision" typ="multi { counter: num
 }">发生冲突的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-excessive-collision" typ="multi { counter: num
 }">发生多次冲突且始终未能成功传输的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-multiple-collision" typ="multi { counter: num
 }">发生多次冲突后成功发送的帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-single-collision" typ="multi { counter: num
 }">仅发生一次冲突、随后成功发送的已发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-excessive-deferred" typ="multi { counter: num
 }">因介质繁忙而被延迟过长时间的发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-deferred" typ="multi { counter: num
 }">因介质繁忙而在首次传输尝试时被延迟的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-late-collision" typ="multi { counter: num
 }">在传输已进行一半后发生冲突的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-total-collision" typ="multi { counter: num
 }">冲突总数。</ArgTableRow>
<ArgTableRow arg="tx-pause-honored" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-drop" typ="multi { counter: num
 }">因输出队列已满而被丢弃的已传输帧总数。</ArgTableRow>
<ArgTableRow arg="tx-jabber" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-fcs-error" typ="multi { counter: num
 }">校验和错误的已发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-control" typ="multi { counter: num
 }">已发送的控制帧或暂停帧总数。</ArgTableRow>
<ArgTableRow arg="tx-fragment" typ="multi { counter: num
 }">已发送的分片帧总数（与 IP 分片无关）。</ArgTableRow>
<ArgTableRow arg="tx-carrier-sense-error" typ="multi { counter: num
 }">载波侦听错误的已发送帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-64" typ="multi { counter: num
 }">发送和接收的 64 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-65-127" typ="multi { counter: num
 }">发送和接收的 65 至 127 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-128-255" typ="multi { counter: num
 }">发送和接收的 128 至 255 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-256-511" typ="multi { counter: num
 }">发送和接收的 256 至 511 字节帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-512-1023" typ="multi { counter: num
 }">发送和接收的 512 至 1023 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-1024-1518" typ="multi { counter: num
 }">发送和接收的 1024 至 1518 字节帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-1519-max" typ="multi { counter: num
 }">发送和接收的 1519 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom0-drop-packet" typ="multi { counter: num
 }">由 [交换机端口](/docs/cli-reference/interface/docs/cli-reference/interface/ethernet/switch/port) 的 `queue-custom-drop-counter0-includes` 选定的丢弃数据包计数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom0-drop-byte" typ="multi { counter: num
 }">由 [switch port](/docs/cli-reference/interface/docs/cli-reference/interface/ethernet/switch/port) 的 `queue-custom-drop-counter0-includes` 选定的丢弃字节数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom1-drop-packet" typ="multi { counter: num
 }">由 [switch port](/docs/cli-reference/interface/docs/cli-reference/interface/ethernet/switch/port) 的 `queue-custom-drop-counter1-includes` 选定的丢弃数据包数。</ArgTableRow>
<ArgTableRow arg="tx-queue-custom1-drop-byte" typ="multi { counter: num
 }">由 [switch port](/docs/cli-reference/interface/docs/cli-reference/interface/ethernet/switch/port) 的 `queue-custom-drop-counter1-includes` 选定的丢弃字节数。</ArgTableRow>
<ArgTableRow arg="policy-drop-packet" typ="multi { counter: num
 }">由 [switch port](/docs/cli-reference/interface/docs/cli-reference/interface/ethernet/switch/port) 的 `policy-drop-counter-includes` 选定的丢弃数据包数。</ArgTableRow>
<ArgTableRow arg="custom-drop-packet" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="current-learned" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="not-learned" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rx-unicast" typ="multi { counter: num
 }">接收的单播帧总数。</ArgTableRow>
<ArgTableRow arg="tx-unicast" typ="multi { counter: num
 }">发送的单播帧总数。</ArgTableRow>
<ArgTableRow arg="rx-error-events" typ="multi { counter: num
 }">接收到的带有活动错误事件的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-rx-1024-max" typ="multi { counter: num
 }">发送和接收的 1024 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="rx-1024-max" typ="multi { counter: num
 }">接收到的 1024 字节或更大帧的总数。</ArgTableRow>
<ArgTableRow arg="tx-1024-max" typ="multi { counter: num
 }">传输的 1024 字节及以上帧的总数。</ArgTableRow>
<ArgTableRow arg="rs-fec-codewords" typ="multi { counter: num
 }"></ArgTableRow>
<ArgTableRow arg="rs-fec-corrected" typ="multi { counter: num
 }">RS-FEC 已纠正码字的总数。仅在使用 `fec91` 时可用。</ArgTableRow>
<ArgTableRow arg="rs-fec-uncorrected" typ="multi { counter: num
 }">RS-FEC 未纠正码字的总数。仅在使用 `fec91` 时可用。</ArgTableRow>
<ArgTableRow arg="rs-fec-symbol-error" typ="multi { counter: num
 }">RS-FEC 符号错误的总数。仅在使用 `fec91` 时可用。</ArgTableRow>
<ArgTableRow arg="fc-fec-rx-block" typ="multi { counter: num
 }">FC-FEC 接收块总数。仅适用于 `fec74`。</ArgTableRow>
<ArgTableRow arg="fc-fec-block-corrected" typ="multi { counter: num
 }">FC-FEC 已纠正块总数。仅适用于 `fec74`。</ArgTableRow>
<ArgTableRow arg="fc-fec-block-uncorrected" typ="multi { counter: num
 }">FC-FEC 未纠正块总数。仅适用于 `fec74`。</ArgTableRow>
<ArgTableRow arg="tx-queue0-packet" typ="multi { counter: num
 }">队列 0 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue0-byte" typ="multi { counter: num
 }">队列 0 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue1-packet" typ="multi { counter: num
 }">队列 1 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue1-byte" typ="multi { counter: num
 }">队列 1 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue2-packet" typ="multi { counter: num
 }">队列 2 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue2-byte" typ="multi { counter: num
 }">队列 2 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue3-packet" typ="multi { counter: num
 }">队列 3 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue3-byte" typ="multi { counter: num
 }">队列 3 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue4-packet" typ="multi { counter: num
 }">队列 4 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue4-byte" typ="multi { counter: num
 }">队列 4 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue5-packet" typ="multi { counter: num
 }">队列 5 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue5-byte" typ="multi { counter: num
 }">队列 5 上传输的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-queue6-packet" typ="multi { counter: num
 }">队列 6 上传输的帧总数。</ArgTableRow>
<ArgTableRow arg="tx-queue6-byte" typ="multi { counter: num
 }">队列 6 上传输的总字节数。</ArgTableRow>
<ArgTableRow arg="tx-queue7-packet" typ="multi { counter: num
 }">队列 7 上传输的总帧数。</ArgTableRow>
<ArgTableRow arg="tx-queue7-byte" typ="multi { counter: num
 }">队列 7 上传输的总字节数。</ArgTableRow>
<ArgTableRow arg="tx-drop-packet" typ="multi { counter: num
 }">传输过程中丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-byte" typ="multi { counter: num
 }">传输过程中丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue0-packet" typ="multi { counter: num
 }">发送队列 0 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue0-byte" typ="multi { counter: num
 }">发送队列 0 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue1-packet" typ="multi { counter: num
 }">发送队列 1 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue1-byte" typ="multi { counter: num
 }">发送队列 1 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue2-packet" typ="multi { counter: num
 }">发送队列 2 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue2-byte" typ="multi { counter: num
 }">发送队列 2 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue3-packet" typ="multi { counter: num
 }">发送队列 3 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue3-byte" typ="multi { counter: num
 }">发送队列 3 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue4-packet" typ="multi { counter: num
 }">发送队列 4 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue4-byte" typ="multi { counter: num
 }">发送队列 4 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue5-packet" typ="multi { counter: num
 }">发送队列 5 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue5-byte" typ="multi { counter: num
 }">发送队列 5 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue6-packet" typ="multi { counter: num
 }">发送队列 6 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue6-byte" typ="multi { counter: num
 }">发送队列 6 上丢弃的字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue7-packet" typ="multi { counter: num
 }">发送队列 7 上丢弃的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue7-byte" typ="multi { counter: num
 }">发送队列 7 上丢弃的字节总数。</ArgTableRow>
</ArgTable>
