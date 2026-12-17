---
title: "升级到 v7"
description: "本页概述将 MikroTik RouterOS 升级到版本 7 的步骤与注意事项，并详细说明其与 BGP、OSPF、MPLS 及 User Manager 设置等功能的兼容性。文中重点介绍 BGP 连接的必需参数、合并后的 OSPF 菜单，并提示 MPLS 配置备份的相关注意事项。"
tags:
  - 'bgp'
  - 'ospf'
source: https://manual.mikrotik.com/docs/7.25/getting-started/upgrading-to-v7
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T05:43:30.311Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "升级到 v7"
---

## 简介 {#introduction}

本文档介绍将 RouterOS 升级到 v7 大版本的建议步骤，以及升级过程中可能遇到的注意事项。

从 v6 升级到 v7 的方式与在 v6 版本之间升级相同。详细步骤请参阅[升级手册](/docs/getting-started/installation-and-upgrade/upgrade)。如果运行的是 RouterOS 6 或更早版本，请先升级到 v6 最新的 stable 或 long-term 版本。

:::info
对于大多数使用上述 v6 版本运行正常的 RouterOS 环境，无需额外步骤。升级到 v7 会自动转换配置，设备随即即可正常工作。
:::

:::note
请勿在 RAM 不足 64 MB 的硬件上运行 v7。
:::

## 功能列表兼容性 {#feature-list-compatibility}

如前所述，几乎所有 RouterOS 系统都可以使用“Check for updates”功能，只需点击几下即可升级到 v7，但某些功能可能需要额外步骤：

| 功能 | 状态 |
| :-- | :-- |
| CAPsMAN | OK |
| 接口 | OK |
| 无线 | OK |
| 网桥/交换 | OK |
| 隧道/PPP | OK |
| IPv6 | OK |
| BGP | OK，但需注意 <a href="#bgp">*</a><br/> |
| OSPF | OK，但需注意 [\*\*](#ospf) |
| MPLS | OK，但需注意 [\*\*\*](#mpls) |
| 路由过滤器 | OK，但需注意 [\*\*\*\*](#routing-filters) |
| PIM-SM | 参见[说明](#pim-sm) |
| IGMP Proxy | OK |
| 工具 | OK |
| 队列 | OK |
| 防火墙 | OK |
| HotSpot | OK |
| 静态路由 | OK |
| User Manager | 参见[说明](#user-manager) |

:::danger
路由协议配置升级只会触发一次。这意味着，如果路由器被降级到 v6、配置被修改，随后又升级回 v7，那么最终的配置就是降级之前的那份配置。要重新触发 v6 配置转换，请使用 [`force-v6-to-v7-configuration-upgrade=yes`](/docs/cli-reference/system/backup/load) 选项加载 v6 备份。
:::

## BGP

所有已知配置都能从 6.x 成功升级到 7.x。但请记住，配置经过了彻底的重新设计。v7 的 BGP 实现提供 [`connection`](/docs/cli-reference/routing/bgp/connection)、[`template`](/docs/cli-reference/routing/bgp/template) 和 [`session`](/docs/cli-reference/routing/bgp/session) 菜单。

**`Template`** 包含所有与 BGP 协议相关的配置选项。它可用作动态对等体的模板，也可将类似配置应用到一组对等体。大多数参数与之前的实现类似，不同之处在于部分参数分组到 output 和 input 部分，使配置更易读，也更容易理解该选项应用于 input 还是 output。

BGP **`connection`** 的最小参数集为 [`remote.address`](/docs/cli-reference/routing/bgp/connection#remote.address)、[`template`](/docs/cli-reference/routing/bgp/template)、[`connect`](/docs/cli-reference/routing/bgp/connection#connect)、[`listen`](/docs/cli-reference/routing/bgp/connection#listen) 和 [`local.role`](/docs/cli-reference/routing/bgp/connection#local.role)。  
Connect 和 listen 参数指定对等体是尝试连接并侦听远程地址，还是仅连接或仅侦听。在对等体使用多跳连接的部署中，还必须配置 [`local.address`](/docs/cli-reference/routing/bgp/connection)。对等体角色现在是必需参数。对于基本配置，只需使用 ibgp、ebgp 即可。

现在可以从 [`/routing/bgp/session`](/docs/cli-reference/routing/bgp/session) 菜单监控所有已连接和未连接对等体的状态。  
有关所有路由进程的其他有用调试信息，也可从 [`/routing/stats`](/docs/cli-reference/routing/stats/process) 菜单监控。

网络会添加到防火墙 address-list，并在 BGP **`connection`** 配置中引用。

## OSPF

从 6.x 升级到 7.x 的所有已知配置都能成功完成。  
OSPFv2 和 OSPFv3 现已合并到单一菜单 [`/routing/ospf`](/docs/cli-reference/routing/ospf/instance) 中。不再有默认实例和区域。要启动 OSPF，需要先创建实例，然后向该实例添加区域。

RouterOS v7 使用模板将接口与模板匹配，并应用匹配模板中的配置。OSPF 菜单 [`interface`](/docs/cli-reference/routing/ospf/interface) 和 [`neighbor`](/docs/cli-reference/routing/ospf/neighbor) 包含用于状态监控的只读条目。

## MPLS

升级 MPLS 配置时需谨慎，并在升级前备份配置。

## 路由过滤器 {#routing-filters}

所有受支持的选项均可顺利升级；对于不支持的选项，将创建一个空条目。路由过滤器配置将更改为类似脚本的配置。

规则现在可以使用 “if .. then” 语法，根据 “if” 语句中的条件设置参数或执行操作。

多条不带 action 的规则会堆叠到同一条规则中，并像防火墙一样按顺序执行，因为 “set” 参数的顺序很重要，而每行写一个 “set” 更便于自上而下理解所执行的操作。

更多 RouterOS v7 路由过滤器示例见[此处](/docs/user-guides/routing-and-networking-protocols/moving-from-rosv6-to-rosv7#routing-filters)。

## PIM-SM

将 RouterOS 升级到 v7 不会保留 PIM 相关配置。升级后，组播路由配置位于 [`/routing/pimsm`](/docs/cli-reference/routing/pimsm) 菜单下，不再需要额外的 “multicast” 软件包。更多信息见[此处](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm)。

## User Manager

RouterOS v7 提供了经过全新设计的 User Manager 实现，配置现已集成到 RouterOS WinBox 和控制台中（WEB 管理配置界面不可用），更多信息见[此处](/docs/authentication-authorization-accounting/user-manager)。无法直接从旧版 User Manager 迁移，您可以使用 [`/user-manager/database/migrate-legacy-db`](/docs/cli-reference/user-manager/database/migrate-legacy-db) 迁移旧数据库。不过，您可能需要从头开始配置。

## 新功能 {#new-features}

RouterOS v7 采用了新内核，因此路由缓存会带来性能变化；此外，某些任务在不同进程中可能占用更高的 CPU 和 RAM。

- 全新的 NTP 客户端和服务器实现。
- 合并了各个独立软件包，仅保留 bundle 和少数额外软件包 *（已放弃对 LCD 和 KVM 软件包的支持）*。
- 全新的命令行界面（CLI）风格（仍支持 RouterOS v6 命令）。
- 支持生成 Let's Encrypt 证书。
- 支持 REST API。
- 支持 x86 上的 UEFI 启动模式。
- CHR FastPath 支持“vmxnet3”和“virtio-net”驱动程序。
- 支持“Cake”和“FQ\_Codel”类型的队列。
- 支持 IPv6 NAT。
- 在配备 Marvell Prestera 交换机的 MikroTik 设备上支持三层硬件加速、QoS 和 MLAG。
- 支持 MBIM 驱动程序，并为所有使用 MBIM 模式的调制解调器提供基本功能支持。
- 支持 VRRP 分组以及节点之间的连接跟踪数据同步。
- 支持虚拟可扩展局域网（VXLAN）。
- 支持 L2TPv3。
- 支持 OpenVPN UDP 传输协议。
- 支持 WireGuard。
- 在 RTL8367（RB4011、RB100AHx4）和 MT7621（hEX、hEX S、RBM33G）交换机上支持硬件卸载的 VLAN 过滤。
- 在 ARM 和 ARM64 设备上支持 ZeroTier。
- 支持 x86 设备的 CPU 频率调节。

## 停止支持 {#dropped-support}

在 RouterOS v7 中，已不再支持以下内容：

- LCD 软件包
- KVM 软件包
