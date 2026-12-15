---
title: "neighbor"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ipv6/neighbor
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T16:54:16.866Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ipv6/neighbor 
**类型：** 目录

列出通过 IPv6 [Neighbor Discovery](https://tools.ietf.org/html/rfc4861) 协议发现的所有节点，或通过配置手动添加的节点。

默认最大邻居条目数取决于已安装 RAM 的容量。通过 `/ipv6/settings/set max-neighbor-entries=x` 调整该值。详情请参阅 [IPv6 设置](/docs/cli-reference/ipv6/settings)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="R" typ="router">router</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="ip6Addr">IPv6 address of the neighbor.</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">Interface name to which this neighbor is attached.</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">MAC address of the device to add.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">
Status of the cached entry:
- **noarp** - the neighbor entry is valid. RouterOS does not validate this entry, but it can be removed when its lifetime expires.
- **incomplete** - address resolution is in progress and the neighbor's link-layer address is not yet determined.
- **reachable** - the neighbor was reachable recently (within tens of seconds).
- **stale** - the neighbor is no longer known to be reachable. Will continue sending traffic to the neighbor before attempting reachability verification.
- **delay** - the neighbor is no longer known to be reachable, and traffic has recently been sent to the neighbor. RouterOS delays probes briefly to allow the upper-layer protocol to confirm reachability.
- **probe** - the neighbor is no longer known to be reachable and unicast Neighbor Solicitation probes are being sent to verify reachability.
- **failed** - RouterOS could not resolve the neighbor's MAC address using the Neighbor Discovery protocol.
</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">Indicates the VRF associated with this neighbor entry.</ArgTableRow>
</ArgTable>
