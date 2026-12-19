---
sidebar_key: "user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target"
sidebar_position: 9
title: "路由区分符和路由目标"
description: "路由区分符使相同的客户前缀成为唯一的 VPN 路由，路由目标决定哪个 VRF 或 VPN 实例导入路由。格式、编码和 L3VPN 示例。"
tags:
  - 'bgp'
  - 'routing'
  - 'vrf'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/route-distinguisher-and-route-target
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T11:12:45.709Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "路由区分符和路由目标"
---

BGP VPN 服务使用两个值来区分不同客户的路由：

- 路由区分符（RD）使客户前缀在 BGP 中保持唯一，从而让不同客户可以使用相同的地址范围。
- 路由目标（RT）决定由哪个 VRF 或 VPN 实例导入路由。

RouterOS 在 [L3VPN](/docs/user-guides/routing-and-networking-protocols/vrf)（[`/routing/bgp/vpn`](/docs/cli-reference/routing/bgp/vpn)）、[EVPN](/docs/user-guides/routing-and-networking-protocols/unicast/evpn)（[`/routing/bgp/evpn`](/docs/user-guides/routing-and-networking-protocols/unicast/evpn)）和 [BGP VPLS](/docs/user-guides/routing-and-networking-protocols/mpls/vpls)（[`/routing/bgp/vpls`](/docs/user-guides/routing-and-networking-protocols/mpls/vpls)）中使用这两个值：

| Menu | Route distinguisher | Route targets |
| :-- | :-- | :-- |
| `/routing/bgp/vpn` | `route-distinguisher` | `import.route-targets`, `export.route-targets` |
| `/routing/bgp/evpn` | `rd` | `import.route-targets`, `export.route-targets` |
| `/routing/bgp/vpls` | `rd` | `import-route-targets`, `export-route-targets` |

## Route distinguisher

路由区分符是一个 64 位（8 字节）的值，添加在客户前缀之前。其结果是一条 VPN 路由，例如 VPNv4 路由。当两个客户的 VRF 具有不同的路由区分符时，即使他们使用相同的子网，也会导出两条不同的 VPN 路由。RouterOS 将 VPN 路由显示为 `<prefix>&<RD>`，例如 `192.168.10.0/24&65000:1`。

路由区分符仅用于使路由唯一，它不决定哪个 VRF 导入路由：路由目标才决定这一点。
当一台 PE 上的两个 VRF 使用相同的路由区分符导出相同的前缀时，会产生相同的 VPN 路由，BGP 对等体只能收到其中一条：另一个 VRF 的前缀将丢失。请为 PE 上的每个 VRF 使用单独的路由区分符。

RD 由三部分组成（RFC 4364）：

- 类型（2 字节）。
- 管理子字段：AS 号或 IPv4 地址。
- 分配编号子字段：由管理员选择的值。

定义了三种 RD 类型：

| Type | Administrator | Assigned number | Written in RouterOS | Examples |
| :-- | :-- | :-- | :-- | :-- |
| 0 | 2-byte AS number | 4-byte number | `<AS>:<number>`, AS 0-65535 | `65000:1`, `65000:70000` |
| 1 | IPv4 address | 2-byte number | `<IPv4 address>:<number>` | `192.0.2.1:5` |
| 2 | 4-byte AS number | 2-byte number | `<AS>:<number>`, AS above 65535, or `<AS>L:<number>` | `4200000001:1`, `65000L:1` |

RouterOS 根据管理员子字段选择类型：

- 不超过 65535 的 AS 号会生成类型 0 RD。`65000:1` 为类型 0，其分配编号为 4 字节，因此 `65000:70000` 有效。
- 大于 65535 的 AS 号会生成类型 2 RD。`70000:1` 为类型 2，其分配编号为 2 字节（0-65535），因此 `70000:65536` 不是有效的 RD。
- 要将类型 2 RD 与不超过 65535 的 AS 号配合使用，请在 AS 号后添加 `L`：`65000L:1`。对于带有此类 AS 号的已接收类型 2 RD，RouterOS 会以相同形式显示。`65000:1` 和 `65000L:1` 是两个不同的路由区分符。
- IPv4 地址会生成类型 1 RD，其分配编号为 2 字节。

## Route targets

路由目标是用于控制路由实例之间路由信息导入和导出的 BGP 扩展团体。VRF 或 VPN 实例会将其导出路由目标添加到导出的路由中。它会导入路由目标位于其导入列表中的路由，无论这些路由的路由区分符是什么。没有路由目标的 EVPN 条目会自动设置路由目标，请参阅 [EVPN](/docs/user-guides/routing-and-networking-protocols/unicast/evpn)。

路由目标的写法与路由区分符相同，并由相同的规则决定扩展团体类型（RFC 4360、RFC 5668）。三种类型的路由目标子类型均为 0x02：

| Written in RouterOS | Extended community | Examples |
| :-- | :-- | :-- |
| `<AS>:<number>`, AS 0-65535 | 2-octet AS-specific, 4-byte number | `65000:100`, `65000:70000` |
| `<IPv4 address>:<number>` | IPv4-address-specific, 2-byte number | `192.0.2.1:100` |
| `<AS>:<number>`, AS above 65535, or `<AS>L:<number>` | 4-octet AS-specific, 2-byte number | `4200000001:100`, `65000L:100` |

无效的路由目标（例如 `70000:65536`）会被拒绝，并返回错误 `invalid prefix route distinguisher value`。

路由表会在 `bgp.ext-communities` 中显示路由的路由目标，并带有 `rt:` 前缀，例如 `rt:65000:100`。即使路由器上没有任何 VRF 导入它们的路由目标，RouterOS 也会保留接收到的 VPN 路由（`afi=vpnv4`）。

## 示例：两个使用相同子网的客户 {#example-two-customers-with-the-same-subnet}

PE1 连接两个都使用 192.168.10.0/24 的客户：客户 A 位于 `ether5`，客户 B 位于 `ether6`。每个客户都会获得一个 VRF，并拥有各自的路由区分符和路由目标。PE1 已有 BGP 实例 `bgp1`（AS 65000）以及与 PE2 的 VPNv4 会话。有关完整的 L3VPN 配置（包括 MPLS），请参阅 [VRF](/docs/user-guides/routing-and-networking-protocols/vrf)。

在 PE1 上，添加客户 A 的 VRF：

```ros
/ip/vrf
add name=cust-a interfaces=ether5
/ip/address
add address=192.168.10.1/24 interface=ether5
/routing/bgp/vpn
add name=cust-a instance=bgp1 vrf=cust-a \
    route-distinguisher=65000:1 label-allocation-policy=per-vrf \
    export.redistribute=connected export.route-targets=65000:100 \
    import.route-targets=65000:100
```

然后添加客户 B 的 VRF，子网相同：

```ros
/ip/vrf
add name=cust-b interfaces=ether6
/ip/address
add address=192.168.10.1/24 interface=ether6
/routing/bgp/vpn
add name=cust-b instance=bgp1 vrf=cust-b \
    route-distinguisher=65000:2 label-allocation-policy=per-vrf \
    export.redistribute=connected export.route-targets=65000:200 \
    import.route-targets=65000:200
```

PE2 会收到针对同一子网的两条 VPNv4 路由，每条路由对应一个路由标识符：

```text
[admin@MikroTik] > /routing/route/print where afi=vpnv4
Flags: A - ACTIVE; b - BGP
Columns: DST-ADDRESS, GATEWAY, AFI, ROUTING-TABLE, DISTANCE, SCOPE,
         TARGET-SCOPE, IMMEDIATE-GW
   DST-ADDRESS              GATEWAY   AFI    ROUT  DIS  SC  TA  IMMEDIATE-GW
Ab 192.168.10.0/24&65000:1  10.0.0.1  vpnv4  main  200  40  30  10.0.0.1%ether2
Ab 192.168.10.0/24&65000:2  10.0.0.1  vpnv4  main  200  40  30  10.0.0.1%ether2
```

详细视图在 `.ext-communities` 中显示每条路由的路由目标：

```text
[admin@MikroTik] > /routing/route/print detail where afi=vpnv4
Flags: A - ACTIVE; b - BGP
Ab afi=vpnv4 contribution=active dst-address=192.168.10.0/24&65000:1
   routing-table=main label=16 gateway=10.0.0.1 immediate-gw=10.0.0.1%ether2
   distance=200 scope=40 target-scope=30 belongs-to="bgp-VPNv4-10.0.0.1"
   bgp.session=to-pe1-1 .ext-communities=rt:65000:100 .local-pref=100
   .origin=incomplete debug.fwp-ptr=0x20282300

Ab afi=vpnv4 contribution=active dst-address=192.168.10.0/24&65000:2
   routing-table=main label=17 gateway=10.0.0.1 immediate-gw=10.0.0.1%ether2
   distance=200 scope=40 target-scope=30 belongs-to="bgp-VPNv4-10.0.0.1"
   bgp.session=to-pe1-1 .ext-communities=rt:65000:200 .local-pref=100
   .origin=incomplete debug.fwp-ptr=0x20282300
```

如果 PE1 上的两个 VRF 都使用路由区分符 65000:1，它们将导出相同的 VPN 路由，而 PE2 只会收到一条 192.168.10.0/24 的路由。

对于连接到多个 PE 的客户网络，请参阅 VRF 页面上的[按站点或按客户设置路由区分符](/docs/user-guides/routing-and-networking-protocols/vrf#route-distinguisher-per-site-or-per-customer)。
