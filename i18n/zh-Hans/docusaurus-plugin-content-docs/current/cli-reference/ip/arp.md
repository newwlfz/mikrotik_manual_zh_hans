---
sidebar_key: "cli-reference/ip/arp"
sidebar_position: 2
title: "arp"
source: https://manual.mikrotik.com/docs/cli-reference/ip/arp
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/arp 
**类型：** Directory

尽管 IP 数据包使用 IP 地址寻址，仍必须使用硬件地址在主机之间传输数据。地址解析协议（ARP）用于将 OSI 第 3 层 IP 地址映射到 OSI 第 2 层 MAC 地址。路由器维护一张当前使用的 ARP 条目表。该表通常动态生成；为提高网络安全性，可通过添加静态条目部分或全部静态构建该表。如需了解 ARP 的工作原理，请参阅[网络基础](/docs/getting-started/networking-fundamentals#arp-and-tying-it-all-together)。

:::info
ARP 条目的默认最大数量取决于设备中安装的 RAM 大小。可使用命令 “`/ip/settings/set max-neighbor-entries=`x” 调整该值，详情请参阅 [IPv4 设置](/docs/cli-reference/ip/docs/cli-reference/ip/settings)。
:::

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">ARP 条目是否已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">条目是否无效。</ArgTableRow>
<ArgTableRow arg="H" typ="dhcp">ARP 条目是否由 DHCP Server 添加。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">条目是否为动态创建。</ArgTableRow>
<ArgTableRow arg="P" typ="published">published</ArgTableRow>
<ArgTableRow arg="C" typ="complete">当 ARP 的 `status` 为 permanent、reachable、stale、probe 或 delay 时，ARP 条目中包含 complete 标志。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="ipAddr">要映射的 IP 地址。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">要映射到的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">IP 地址所分配到的接口名称。</ArgTableRow>
<ArgTableRow arg="published" typ="bool">针对单个 IP 地址的静态 proxy-arp 条目。当收到针对该特定 IP 地址的 ARP 查询时，设备将使用自己的 MAC 地址进行响应。无需在接口本身上设置 proxy-arp 来代理所有 MAC 地址。只有当设备具有通往目标的活动路由时，接口才会响应 ARP 请求。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">
显示 ARP 条目的状态。
- `delay` - 邻居条目验证当前被延迟。
- `failed` - ARP 解析失败。
- `incomplete` - 系统没有该 IP 地址的 MAC 地址信息。
- `permanent` - ARP 条目被视为永久条目，不会被删除。
- `probe` - 正在探测邻居。
- `reachable` - ARP 解析成功，MAC 地址已知。
- `stale` - 条目仍然有效，但已老化。
</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">指示此 ARP 条目关联的 VRF。</ArgTableRow>
</ArgTable>
