---
title: "eoip"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/eoip
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/eoip 
**类型：** Directory

[Ethernet over IP (EoIP)](/docs/virtual-private-networks/eoip) 隧道是一种 MikroTik RouterOS 协议，用于通过 IP 网络在两台路由器之间创建以太网隧道。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">接口是否正在运行。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">第 3 层最大传输单元。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">接口的媒体访问控制编号。地址编号管理机构 IANA 允许自由使用 00:00:5E:80:00:00 - 00:00:5E:FF:FF:FF 范围内的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="local-address" typ="ipAddr">隧道数据包的源地址，对路由器而言是本地地址。</ArgTableRow>
<ArgTableRow arg="remote-address" typ="address (flags=4Dv)" mandatory="1">EoIP 隧道远端的 IP 地址。</ArgTableRow>
<ArgTableRow arg="tunnel-id" typ="num" mandatory="1">唯一的隧道标识符，必须与隧道另一端保持一致。</ArgTableRow>
<ArgTableRow arg="keepalive" typ="super { keepalive-interval: time [1 .. ]
, [keepalive-retries] [ ,num [1 .. ]]
 }">
keepalive 参数设置隧道运行标志的保持时间间隔，即使隧道远端已失效，该标志仍会保留。如果配置的时间与重试次数内仍未成功，则移除接口运行标志。  
参数按以下格式填写：`KeepaliveInterval,KeepaliveRetries`  
其中 KeepaliveInterval 为时间间隔，KeepaliveRetries 为重试次数。  
默认情况下，keepalive 设置为 10 秒和 10 次重试。
</ArgTableRow>
<ArgTableRow arg="dscp" typ="num">数据包的 DSCP 值。`Inherited` 表示 DSCP 值继承自待封装的数据包。</ArgTableRow>
<ArgTableRow arg="clamp-tcp-mss" typ="bool">控制是否更改接收到的 TCP SYN 数据包的 MSS 大小。启用后，如果当前 MSS 大小超过隧道接口 MTU（计入 TCP/IP 开销），路由器会更改接收到的 TCP SYN 数据包的 MSS 大小。收到的封装数据包中仍包含原始 MSS，只有在解封装后才会更改 MSS。</ArgTableRow>
<ArgTableRow arg="dont-fragment" typ="bool">
是否在相关数据包中包含 DF 位。
- `no` - 如有需要则进行分片。
- `inherit` - 使用原始数据包的 DF 标志。
</ArgTableRow>
<ArgTableRow arg="ipsec-secret" typ="string" syscap="security">指定密钥时，路由器会向 remote-address 添加一个带预共享密钥和策略的动态 IPsec 对等体（默认情况下，phase2 使用 sha1/aes128cbc）。</ArgTableRow>
<ArgTableRow arg="allow-fast-path" typ="bool">是否允许 FastPath 处理。使用 IPsec 隧道时必须禁用。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">[地址解析协议](/docs/getting-started/networking-fundamentals#arp-and-tying-it-all-together)模式。</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">ARP 条目超时的时间间隔。</ArgTableRow>
<ArgTableRow arg="arp-accept" typ="bool">是否接受免费 ARP 应答。</ArgTableRow>
<ArgTableRow arg="loop-protect" typ="enum (default | off | on) { default:0, off:1, on:2 }">启用或禁用所选接口上的 Loop Protect。`default` 等同于关闭。</ArgTableRow>
<ArgTableRow arg="loop-protect-send-interval" typ="time">设置所选接口上发送 Loop Protect 数据包的频率。</ArgTableRow>
<ArgTableRow arg="loop-protect-disable-time" typ="time">设置检测到环路时禁用所选接口的时长。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="actual-mtu" typ="num">隧道的实际最大传输单元。</ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num">[二层最大传输单元](/docs/hardware/mtu-in-routeros)。EoIP 不可配置。</ArgTableRow>
<ArgTableRow arg="current-remote-address" typ="ipAddr">远程端的当前 IPv4 地址。</ArgTableRow>
<ArgTableRow arg="loop-protect-status" typ="enum (off | on | disabled) { off:1, on:2, disabled:3 }">
Loop Protect 状态：
- `on` - 已启用 Loop Protect，接口正在发送和侦听 Loop Protect 数据包
- `off` - Loop Protect 已禁用
- `disabled` - 已启用 Loop Protect，接口已收到 Loop Protect 数据包并自行禁用接口以防止环路。
</ArgTableRow>
</ArgTable>
