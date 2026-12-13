---
title: "Upgrading to v7"
description: 'This page outlines the steps and considerations for upgrading MikroTik RouterOS to version 7, detailing compatibility with features like BGP, OSPF, MPLS, and user manager settings. It highlights mandatory parameters for BGP connections, merged OSPF menus, and cautions about MPLS configuration backups.'
tags:
  - 'bgp'
  - 'ospf'
source: https://manual.mikrotik.com/docs/7.24/getting-started/upgrading-to-v7
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T12:09:50.128Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

### 简介 {#introduction}

本文档介绍将 RouterOS 升级到 v7 大版本的建议步骤，以及升级过程中可能遇到的注意事项。

从 v6 升级到 v7 的方式与在 v6 各版本之间升级相同。详细步骤请参阅[升级手册](/docs/getting-started/installation-and-upgrade/upgrade)。如果当前运行的是 RouterOS v6 或更早版本，建议先升级到 v6 的最新稳定版或长期支持版。

:::info
在大多数使用上述 v6 版本可正常运行的 RouterOS 环境中，无需额外步骤。升级到 v7 会自动转换配置，设备将立即正常工作。
:::

:::note
**注意：** 不建议在内存不足 64 MB 的硬件上运行 v7。
:::

### 功能列表兼容性 {#feature-list-compatibility}

如前所述，几乎所有 RouterOS 系统都可以使用“Check for updates”功能，只需点击几下即可升级到 v7，但部分功能可能需要额外步骤：

| 功能 | 状态 |
| :-- | :-- |
| CAPsMAN | 正常 |
| 接口 | 正常 |
| 无线 | 正常 |
| 网桥/交换 | 正常 |
| 隧道/PPP | 正常 |
| IPv6 | 正常 |
| BGP | 正常，但需注意 <a href="#bgp">*</a><br/> |
| OSPF | 正常，但需注意 [\*\*](#ospf) |
| MPLS | 正常，但需注意 [\*\*\*](#mpls) |
| 路由过滤器 | 正常，但需注意 [\*\*\*\*](#routing-filters) |
| PIM-SM | 请参阅[说明](#notes) |
| IGMP Proxy | 正常 |
| 工具 | 正常 |
| 队列 | 正常 |
| 防火墙 | 正常 |
| HotSpot | 正常 |
| 静态路由 | 正常 |
| User Manager | 请参阅[说明](#notes) |

### 备注 {#notes}

:::danger
路由协议配置升级仅触发一次。这意味着，如果路由器降级到 ROSv6，修改了配置，然后又升级回 ROSv7，那么最终得到的配置就是降级前的配置。要重新触发 v6 配置转换，请使用 `force-v6-to-v7-configuration-upgrade=yes` 选项加载 ROSv6 备份。
:::

### **BGP**

所有已知配置都将成功从 6.x 升级到 7.x。但请注意，配置已完全重新设计。v7 BGP 实现提供 **`connection`**、**`template`** 和 **`session`** 菜单。

**`Template`** 包含所有与 BGP 协议相关的配置选项。它可用作动态对等体的模板，也可将类似配置应用到一组对等体。大多数参数与之前的实现类似，不同之处在于部分参数分组到 output 和 input 部分，使配置更易读，也更容易理解该选项应用于 input 还是 output。

BGP **`connection`** 的最小参数集为 `remote.address`、`template, connect`、`listen` 和 `local.role`  
Connect 和 listen 参数指定对等体是尝试连接并监听远程地址，还是仅连接或仅监听。在对等体使用多跳连接的场景中，可能还必须配置 `local.address`。对等体角色现在是必填参数。对于基本设置，直接使用 ibgp、ebgp 即可。

现在，可以从 `/routing/bgp/session` 菜单监控所有已连接和未连接的对等体的状态。  
所有路由进程的其他有用调试信息也可从 `/routing/stats` 菜单监控。

网络会添加到防火墙 address-list，并在 BGP **`connection`** 配置中引用。

### OSPF

所有已知配置都将成功从 6.x 升级到 7.x。  
OSPFv2 和 OSPFv3 现已合并到单个菜单 `/routing/ospf` 中。目前没有默认实例和区域。要启动 OSPF，需要创建实例，然后向该实例添加区域。

RouterOSv7 使用模板将接口与模板进行匹配，并应用所匹配模板中的配置。OSPF 的 `interface` 和 `neighbor` 菜单包含用于状态监控的只读条目。

### MPLS

Upgrade MPLS setups with caution, and make sure to back up the configuration before the upgrade.

### Routing filters

All supported options are upgraded without any issue, in the case of an unsupported option - an empty entry is created. The routing filter configuration is changed to a script-like configuration.

The rule now can have "if .. then" syntax to set parameters or apply actions based on conditions from the "if" statement.

Multiple rules without action are stacked in a single rule and executed in order like a firewall, the reason is that the "set" parameter order is important, and writing one "set" per line allows for an easier understanding from top to bottom on what actions were applied.

More RouterOSv7 routing filter examples are [here](/docs/user-guides/routing-and-networking-protocols/moving-from-rosv6-to-rosv7#routing-filters).

### PIM-SM

Upgrading RouterOS to v7 will not preserve PIM-related configuration. After the upgrade, multicast routing configuration will be available under the `/routing/pimsm` menu and an additional "multicast" package is not required anymore. More information is available [here](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm).

### User Manager

RouterOSv7 provides the new and redesigned implementation of User Manager, configuration is now integrated into RouterOS WinBox and console (WEB admin configuration interface is not available), more information is available [here](/docs/authentication-authorization-accounting/user-manager). Direct migration from the older User Manager is not possible, it is possible to migrate the older database from `/user-manager/database/migrate-legacy-db`. However, it might be a good idea to start configuration from scratch.

### New features

A New Kernel is implemented in RouterOSv7, which leads to performance changes due to route cache, as well as some tasks might require higher CPU and RAM usage for different processes.

- Completely new NTP client and server implementation.
- Merged individual packages, only bundle and a few extra packages remain *(dropped support for LCD and KVM packages)*.
- New Command Line Interface (CLI) style (RouterOS v6 commands are still supported).
- Support for Let's Encrypt certificate generation.
- Support for REST API.
- Support for UEFI boot mode on x86.
- CHR FastPath support for "vmxnet3" and "virtio-net" drivers.
- Support for "Cake" and "FQ\_Codel" type queues.
- Support for IPv6 NAT.
- Support for Layer 3 hardware acceleration, QoS, and MLAG on MikroTik devices with Marvell Prestera switch.
- Support for MBIM driver with basic functionality support for all modems with MBIM mode.
- Support for VRRP grouping and connection tracking data synchronization between nodes.
- Support for Virtual eXtensible Local Area Network (VXLAN).
- Support for L2TPv3.
- Support for OpenVPN UDP transport protocol.
- Support for WireGuard.
- Support for hardware offloaded VLAN filtering on RTL8367 (RB4011, RB100AHx4) and MT7621 (hEX, hEX S, RBM33G) switches.
- Support for ZeroTier on ARM and ARM64 devices.
- Support for CPU frequency scaling for x86 devices.

### Dropped support

In RouterOS v7, support has been dropped for:

- LCD package
- KVM package
