---
sidebar_key: "cli-reference/ipv6/neighbor"
sidebar_position: 7
title: "neighbor"
source: https://manual.mikrotik.com/docs/cli-reference/ipv6/neighbor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ipv6/neighbor 
**类型：** Directory

列出通过 IPv6 [Neighbor Discovery](https://tools.ietf.org/html/rfc4861) 协议发现的所有节点，或通过配置手动添加的节点。

邻居条目的默认最大数量取决于已安装的 RAM。可使用 `/ipv6/settings/set max-neighbor-entries=x` 调整。详情请参阅 [IPv6 设置](/docs/cli-reference/ipv6/docs/cli-reference/ipv6/settings)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="R" typ="router">router</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="ip6Addr">邻居的 IPv6 地址。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">此邻居所连接的接口名称。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">要添加设备的 MAC 地址。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">
缓存条目的状态：
- **noarp** - 邻居条目有效。RouterOS 不会验证此条目，但在其生命周期到期时可以将其删除。
- **incomplete** - 地址解析正在进行，尚未确定邻居的链路层地址。
- **reachable** - 最近（数十秒内）可以访问到该邻居。
- **stale** - 已不再确定可以访问到该邻居。在尝试进行可达性验证之前，仍会继续向该邻居发送流量。
- **delay** - 已不再确定可以访问到该邻居，且最近已向该邻居发送过流量。RouterOS 会短暂延迟探测，以便上层协议确认可达性。
- **probe** - 已不再确定可以访问到该邻居，正在发送单播 Neighbor Solicitation 探测以验证可达性。
- **failed** - RouterOS 无法使用 Neighbor Discovery 协议解析该邻居的 MAC 地址。
</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">表示与此邻居条目关联的 VRF。</ArgTableRow>
</ArgTable>
