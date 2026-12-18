---
sidebar_key: "cli-reference/ip/arp"
sidebar_position: 2
title: "arp"
source: https://manual.mikrotik.com/docs/cli-reference/ip/arp
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T07:17:48.443Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/arp
**类型：** 目录

尽管 IP 数据包使用 IP 地址寻址，仍必须使用硬件地址在主机之间传输数据。地址解析协议（ARP）用于将 OSI 第 3 层 IP 地址映射到 OSI 第 2 层 MAC 地址。路由器维护一张当前使用的 ARP 条目表。该表通常动态生成；为提高网络安全性，可通过添加静态条目部分或全部静态构建该表。如需了解 ARP 的工作原理，请参阅[网络基础](/docs/getting-started/networking-fundamentals#arp-and-tying-it-all-together)。

:::info
ARP 条目的默认最大数量取决于设备中安装的 RAM 大小。可使用命令 “`/ip/settings/set max-neighbor-entries=`x” 调整该值，详情请参阅 [IPv4 设置](/docs/cli-reference/ip/docs/cli-reference/ip/settings)。
:::

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">Whether the ARP entry is disabled.</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">Whether the entry is not valid.</ArgTableRow>
<ArgTableRow arg="H" typ="dhcp">Whether the ARP entry is added by DHCP server.</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">Whether the entry is dynamically created.</ArgTableRow>
<ArgTableRow arg="P" typ="published">published</ArgTableRow>
<ArgTableRow arg="C" typ="complete">Complete flag is included in ARP entries when the ARP `status` is permanent, reachable, stale, probe, or delay.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="ipAddr">IP address to be mapped.</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">MAC address to be mapped to.</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">Interface name the IP address is assigned to.</ArgTableRow>
<ArgTableRow arg="published" typ="bool">Static proxy-arp entry for individual IP addresses. When an ARP query is received for the specific IP address, the device will respond with its own MAC address. No need to set proxy-arp on the interface itself for all the MAC addresses to be proxied. The interface will respond to an ARP request only when the device has an active route towards the destination.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">
Shows the ARP entry state.
- `delay` - neighbor entry validation is currently delayed.
- `failed` - ARP resolution has failed.
- `incomplete` - system does not have the MAC address information for the IP address.
- `permanent` - ARP entry is considered permanent and will not be removed.
- `probe` - neighbor is being probed.
- `reachable` - ARP resolution is successful, the MAC address is known.
- `stale` - entry is still valid but aged.
</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">Indicates which VRF this ARP entry is associated with.</ArgTableRow>
</ArgTable>
