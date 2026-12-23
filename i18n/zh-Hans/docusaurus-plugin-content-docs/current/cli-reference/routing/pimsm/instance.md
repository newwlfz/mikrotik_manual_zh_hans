---
sidebar_key: "cli-reference/routing/pimsm/instance"
sidebar_position: 3
title: "instance"
source: https://manual.mikrotik.com/docs/cli-reference/routing/pimsm/instance
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/pimsm/instance 
**Conditions:** !smips
**类型：** Directory

instance 菜单定义 PIM-SM 的主要设置。该 instance 随后用于所有其他与 PIM 相关的配置，如 interface-template、static RP 和 Bootstrap Router。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="vrf" typ="enum">用于控制连接的 VRF 名称。</ArgTableRow>
<ArgTableRow arg="name" typ="string">实例名称。</ArgTableRow>
<ArgTableRow arg="afi" typ="enum (ip | ipv6)">
指定 PIM 的地址族。
- `ip`（默认）- IPv4 组播。该实例的 IGMP 查询器使用 IGMPv3。
- `ipv6` - IPv6 组播。该实例的查询器使用 MLDv2。
</ArgTableRow>
<ArgTableRow arg="switch-to-spt" typ="bool">当达到组播数据带宽阈值时，是否切换到最短路径树（SPT）。如果禁用此选项，路由器将不会从协议阶段一（register 封装）进入原生组播流量转发。建议启用此选项。</ArgTableRow>
<ArgTableRow arg="switch-to-spt-interval" typ="time">用于统计组播数据带宽的时间间隔，与 `switch-to-spt-bytes` 配合使用，以确定是否达到切换阈值。</ArgTableRow>
<ArgTableRow arg="switch-to-spt-bytes" typ="num">组播数据带宽阈值。如果在指定的时间间隔内达到该阈值，则切换到最短路径树（SPT）。如果配置为 0，则立即切换。</ArgTableRow>
<ArgTableRow arg="crp-advertise-contained" typ="bool">当前未实现。</ArgTableRow>
<ArgTableRow arg="bsm-forward-back" typ="bool">当前未实现。</ArgTableRow>
<ArgTableRow arg="rp-hash-mask-length" typ="num">哈希掩码允许更改映射到一个匹配 RP 的组数量。</ArgTableRow>
<ArgTableRow arg="rp-static-override" typ="bool">更改静态 RP 的选择优先级。禁用时，bootstrap RP 集具有更高的优先级。启用时，静态 RP 具有更高的优先级。</ArgTableRow>
<ArgTableRow arg="ssm-range" typ="address (flags=46/)">当前未实现。</ArgTableRow>
</ArgTable>
