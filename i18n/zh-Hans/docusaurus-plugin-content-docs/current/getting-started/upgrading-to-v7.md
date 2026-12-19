---
sidebar_key: "getting-started/upgrading-to-v7"
sidebar_position: 9
title: "Upgrading to v7"
description: 'Upgrade a router from RouterOS v6 to v7: what to prepare, how to run the upgrade, what the one-time configuration conversion does with BGP, OSPF, MPLS, routing filters, PIM-SM and User Manager, and what to check afterwards.'
tags:
  - 'upgrade'
  - 'bgp'
  - 'ospf'
source: https://manual.mikrotik.com/docs/getting-started/upgrading-to-v7
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:46:58.961Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

从 RouterOS v6 升级到 v7 的方式与在 v6 内升级相同：路由器安装新软件包并重新启动。在 v7 上首次启动期间，RouterOS 会将 v6 配置转换为 v7 格式。大多数路由器无需进一步操作，重新启动后即可正常工作。

路由是两个大版本之间变化最大的部分。在升级运行 BGP、OSPF、MPLS 和路由过滤器的路由器之前，请先阅读相关章节，并在升级后检查结果。PIM-SM 配置不会转换，User Manager 数据库需使用单独的命令进行迁移。

## 前提条件 {#prerequisites}

- 如果路由器运行的是较旧的版本，请先将其升级到最新的 long-term 或 stable v6 版本。[Upgrade](/docs/getting-started/installation-and-upgrade/upgrade) 页面介绍了操作步骤。
- 使用内存至少为 64 MB 的硬件。不要在内存不足的设备上运行 v7。`/system resource print` 会显示内存（`total-memory`）和架构（`architecture-name`）。
- 保存备份和配置导出文件，并将这两个文件从路由器复制到您的计算机：

  ```ros
  /system backup save name=before-v7 password=StrongPassword
  /export file=before-v7
  ```

  将 `StrongPassword` 替换为您自己的密码。如果之后需要再次转换 v6 配置，应加载该备份文件。导出文件是一份可读副本，可用于与转换后的配置进行比对。
- 规划不依赖路由协议的访问方式，例如直连的管理网络。升级后如果路由会话无法建立，可能会导致远程路由器不可达。

## 软件包 {#packages}

RouterOS v7 只有一个 `routeros` 软件包，其中包含在 v6 中作为独立软件包的大多数功能。部分功能在 v7 中属于额外的软件包，只有在安装相应软件包后，路由器才具备该功能：

- `user-manager` 对应 User Manager。
- `wireless` 对应 `/interface/wireless` 和 `/caps-man` 菜单。仅当安装该软件包时，路由器才会保留这些菜单的配置。

使用软件包文件进行升级时，将这些软件包与 `routeros` 软件包一同上传。

[Packages](/docs/getting-started/installation-and-upgrade/packages) 页面列出了所有额外软件包。

v6 的 `multicast` 软件包在 v7 中没有对应项：组播路由是 `routeros` 软件包的一部分。安装 `multicast` 软件包后，“Check for updates”的 `install` 命令可能会停止并报告缺少 v7 软件包。此时请使用软件包文件进行升级。RouterOS v7 没有 `lcd` 和 `kvm` 软件包。

## 升级路由器 {#upgrade-the-router}

### 使用 Check for updates 进行升级 {#upgrade-with-check-for-updates}

在 v6 上选择 `upgrade` 通道，该通道提供下一个大版本，然后安装所提供的版本：

```ros
/system package update set channel=upgrade
/system package update check-for-updates
/system package update install
```

路由器下载已安装软件包的 v7 版本（例如 `user-manager`），然后重启。

`upgrade` 频道可能会提供 v7 的中间版本，而不是最新版本。路由器以 v7 启动后，请在要跟踪的频道中再次检查更新，并安装最新版本。v7 中的命令在各菜单层级之间使用斜杠分隔：

```ros
/system/package/update/set channel=stable
/system/package/update/check-for-updates
/system/package/update/install
```

### 使用软件包文件升级 {#upgrade-with-package-files}

1. 从[下载页面](https://mikrotik.com/download)下载适用于路由器架构的 `routeros` 软件包，以及所需的各个额外软件包（需为相同版本）。
2. 将文件上传到路由器文件列表的根目录。
3. 重启路由器：

   ```ros
   /system reboot
   ```

[升级](/docs/getting-started/installation-and-upgrade/upgrade)页面详细介绍了这两种方法。

## 升级后检查路由器 {#check-the-router-after-the-upgrade}

确认所需的所有软件包均已安装，并查看日志中是否有错误：

```ros
/system/package/print
/log/print where topics~"error|critical"
```

在运行路由协议的路由器上，检查会话、过滤规则和路由：

```ros
/routing/bgp/session/print
/routing/ospf/neighbor/print
/mpls/ldp/neighbor/print
/routing/filter/rule/print where disabled
/routing/route/print where filtered
```

- 已建立的 BGP 会话带有 `E` 标志。
- 完全邻接的 OSPF 邻居显示 `state="Full"`。
- 第三条命令列出 LDP 邻居。正常工作的会话带有 `O`（operational）标志。
- 第四条命令列出已禁用的过滤规则。有关路由过滤器的章节说明了升级何时会禁用规则。
- 最后一条命令列出被过滤器拒绝的路由。检查其中每条是否都是你希望拒绝的路由。

## 升级转换的内容 {#what-the-upgrade-converts}

| 功能 | 升级结果 |
| :-- | :-- |
| 接口 | 已转换。 |
| 网桥和交换 | 已转换。 |
| 无线 | 已转换。需要 `wireless` 软件包。 |
| CAPsMAN | 已转换。需要 `wireless` 软件包。 |
| 隧道和 PPP | 已转换。 |
| IP 地址、DHCP、DNS | 已转换。 |
| IPv6 | 已转换。 |
| 防火墙、NAT 和 mangle | 已转换。 |
| 队列 | 已转换。 |
| HotSpot | 已转换。 |
| 静态路由、路由标记和路由规则 | 已转换。路由标记会变为 `/routing/table` 中的路由表。 |
| BGP | 已转换为新的菜单结构。请检查转换结果。 |
| OSPF | 已转换为新的菜单结构。请检查转换结果。 |
| MPLS | 已转换。请检查转换结果。 |
| 路由过滤器 | 已转换为新的规则语法。请检查转换结果。 |
| IGMP proxy | 已转换。 |
| PIM-SM | 未转换。请重新配置。 |
| User Manager | 未转换。请使用命令迁移数据库。 |
| 工具、脚本和计划任务 | 已转换。 |

## 转换仅执行一次 {#the-conversion-runs-only-once}

:::warning
路由协议配置仅在首次启动 v7 时转换一次。如果将路由器降级到 v6、在那里更改配置后再次升级，则路由器不会转换更改后的配置：它会以降级前已有的 v7 配置启动。
:::

要再次转换 v6 配置，请在 v6 上保存包含该配置的备份，升级路由器，然后在 v7 上使用 [`/system/backup/load`](/docs/cli-reference/system/backup/load) 的 `force-v6-to-v7-configuration-upgrade=yes` 选项加载该备份：

```ros
/system/backup/load name=before-v7 password=StrongPassword \
    force-v6-to-v7-configuration-upgrade=yes
```

路由器会要求确认，随后恢复 v6 配置、重启并进行转换。加载的配置会替换升级后在 v7 上所做的全部配置。如果没有此类备份，请改为在 v7 配置中执行更改。[Backup](/docs/getting-started/configuration-management/backup) 页面介绍了如何保存和恢复备份。

## BGP

BGP 配置采用了新的结构。v6 的 `instance` 和 `peer` 菜单被以下菜单取代：

- [`/routing/bgp/instance`](/docs/cli-reference/routing/bgp/instance) 保存 BGP 实例的 AS 号和路由器 ID。
- [`/routing/bgp/connection`](/docs/cli-reference/routing/bgp/connection) 定义对等体：连接或侦听的位置，以及该对等体属于哪个实例。
- [`/routing/bgp/template`](/docs/cli-reference/routing/bgp/template) 保存多个连接可共享的 BGP 协议选项。模板也用于动态对等体。大多数选项与 v6 中的类似。适用于接收或发送路由的选项分别归入 `input.` 和 `output.` 下，以表明该选项生效的方向。
- [`/routing/bgp/session`](/docs/cli-reference/routing/bgp/session) 显示所有已连接和已断开对等体的状态。

连接需要 `instance` 和 `local.role`。对等体角色是必填项：在基本配置中，使用 `ebgp` 或 `ibgp`。将 `remote.address` 设置为对等体的地址。

```ros
/routing/bgp/instance
add name=bgp1 as=65001 router-id=10.0.0.1
/routing/bgp/connection
add name=peer1 instance=bgp1 local.role=ebgp \
    remote.address=10.255.0.2 remote.as=65002
```

`connect` 和 `listen` 选项用于设置路由器是主动向对等体发起连接、等待对等体连接，还是两者皆可。对于多跳对等体，还需设置 `local.address`。

升级会按如下方式转换 v6 配置：

- 每个 v6 对等体都会变成一个同名的连接。角色根据 v6 对等体设置：`ebgp` 或 `ibgp`；若对等体带有 `route-reflect=yes`，则设为 `ibgp-rr`。
- `in-filter` 和 `out-filter` 分别变为 `input.filter` 和 `output.filter-chain`。
- `update-source` 变为 `local.address`。
- v6 中的 `/routing bgp network` 菜单在 v7 中不存在。在 v7 中，需要将网络添加到 `/ip/firewall/address-list` 中的地址列表，并在 `output.network` 选项中设置该列表的名称。升级过程会将 v6 网络放入 `bgp-networks` 列表。仅当存在匹配的 IGP 路由时，路由器才会通告该网络。

升级后，检查每个连接是否引用了具有正确 AS 号和 router ID 的实例，并确认会话已建立：

```ros
/routing/bgp/instance/print
/routing/bgp/connection/print
/routing/bgp/session/print
```

[`/routing/stats`](/docs/cli-reference/routing/stats/process) 菜单显示所有路由进程的调试信息，例如内存使用情况。

[BGP](/docs/user-guides/routing-and-networking-protocols/unicast/bgp) 页面详细介绍配置。

## OSPF

OSPFv2 和 OSPFv3 在同一个菜单 [`/routing/ospf`](/docs/cli-reference/routing/ospf/instance) 中配置。新的 v7 路由器没有默认实例和默认区域：要启动 OSPF，请创建实例、向其中添加区域，并添加接口模板。

```ros
/routing/ospf/instance
add name=ospf-v2 version=2 router-id=10.0.0.1
/routing/ospf/area
add name=backbone-v2 area-id=0.0.0.0 instance=ospf-v2
/routing/ospf/interface-template
add area=backbone-v2 networks=10.255.0.0/30
```

RouterOS v7 将接口与 [`/routing/ospf/interface-template`](/docs/cli-reference/routing/ospf/interface-template) 的条目进行匹配，并使用模板中的设置在每一个匹配的接口上运行 OSPF。[`interface`](/docs/cli-reference/routing/ospf/interface) 和 [`neighbor`](/docs/cli-reference/routing/ospf/neighbor) 菜单显示匹配的接口和已发现的邻居，用于监控。

升级会按如下方式转换 v6 配置：

- v6 的 `default` 实例变为 `default-v2` 实例，OSPFv3 实例变为 `default-v3`。
- 每个区域都会获得其所在实例的后缀：v6 的 `backbone` 区域在 OSPFv2 中变为 `backbone-v2`，在 OSPFv3 中变为 `backbone-v3`。
- v6 的 `network` 和 `interface` 条目变为接口模板。网络类型、开销和认证等接口设置会被保留。
- 实例的 `in-filter` 和 `out-filter` 链变为 `in-filter-chain` 和 `out-filter-chain`。

[OSPF](/docs/user-guides/routing-and-networking-protocols/unicast/ospf) 页面详细介绍了配置方法。

## MPLS

谨慎升级 MPLS 配置，并在升级前保存备份。

升级会将 LDP 设置转换为 [`/mpls/ldp`](/docs/cli-reference/mpls/ldp) 中的一个条目，该条目具有相同的 LSR ID 和传输地址，并保留 LDP 接口、accept 和 advertise 过滤器以及 VPLS 接口。

LDP 需要到每个邻居传输地址的路由。如果路由来自路由协议，则 LDP 会话仅在该协议正常工作后才会建立：请先检查 OSPF 和路由过滤器，然后运行 `/mpls/ldp/neighbor/print`。

[MPLS](/docs/user-guides/routing-and-networking-protocols/mpls) 页面详细介绍了相关配置。

## 路由过滤器 {#routing-filters}

Routing filters use a script-like syntax in v7. A rule in [`/routing/filter/rule`](/docs/cli-reference/routing/filter/rule) can have the form "if .. then": it sets route attributes or applies an action when the condition matches.

```ros
/routing/filter/rule
add chain=bgp-in rule="if (dst in 10.0.0.0/8) { accept; }"
```

Rules of one chain are processed from the top, like firewall rules. A rule without an action changes the route and passes it to the next rule, so several `set` statements can be written one per line. The order of `set` statements matters, and one statement per rule shows from top to bottom what is applied:

```ros
/routing/filter/rule
add chain=bgp-set rule="set bgp-local-pref 150;"
add chain=bgp-set rule="set distance 77;"
add chain=bgp-set rule="if (dst in 10.0.0.0/8) { accept; }"
```

The upgrade converts each v6 filter rule to one v7 rule in the same chain, and keeps the comment. Check these points after the upgrade:

- A v6 option that v7 does not support is left out of the converted rule. The router adds a note to the comment of the rule that starts with `upgrade-notes:` and names the option, for example `'set-routing-mark to-isp2' not supported`, and disables all rules of that chain. While its rules are disabled, the chain accepts no routes. Review the chain, replace the unsupported option, and enable the rules.
- A route that no rule of the chain accepts is rejected. In v6, a route that matched no rule was accepted. Make sure that each chain ends with the action that you expect for the remaining routes.

The [Route Selection and Filtering](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering) page describes the rule syntax, and [Moving from ROSv6 to ROSv7](/docs/user-guides/routing-and-networking-protocols/moving-from-rosv6-to-rosv7#routing-filters) has more examples of converted rules.

## PIM-SM

The upgrade does not preserve the PIM configuration. Multicast routing is configured in the [`/routing/pimsm`](/docs/cli-reference/routing/pimsm) menu, and the separate `multicast` package is not required. Configure PIM-SM again after the upgrade as described on the [PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm) page.

## User Manager

RouterOS v7 has a new implementation of [User Manager](/docs/authentication-authorization-accounting/user-manager). It is configured in WinBox and in the console; the web interface for administrators is not available.

The upgrade does not convert the User Manager configuration: a direct migration is not possible. The v6 database stays in its folder on the router, and the v7 User Manager starts with an empty database. The `database` menu shows the folder of the v6 database when it finds one:

```ros
/user-manager/database/print
```

```text
               db-path: /user-manager5
  found-legacy-db-path: user-manager  
               db-size: 148.6KiB      
       free-disk-space: 27.6MiB       
```

To migrate the v6 database, run [`/user-manager/database/migrate-legacy-db`](/docs/cli-reference/user-manager/database/migrate-legacy-db) with the path of that folder:

```ros
/user-manager/database/migrate-legacy-db database-path=user-manager
```

The command migrates users, profiles, limitations, the links between them, and routers. When the v7 database already contains data, the command stops with an error. Add `overwrite=yes` to delete the data of the v7 database and migrate again.

Check the migrated entries, for example the limits of each limitation, before you enable User Manager. Alternatively, configure User Manager from scratch. The system [backup](/docs/getting-started/configuration-management/backup) does not contain the User Manager database.

## New features in v7

RouterOS v7 has a new kernel. Routing no longer uses a route cache, and some tasks use more CPU and RAM than on v6.

- New NTP client and server implementation.
- Individual packages are merged: only the `routeros` package and a few extra packages remain.
- New command line style with slashes between menu levels, for example `/ip/address/print`. Commands in the v6 style are still accepted.
- Let's Encrypt certificates.
- REST API.
- UEFI boot mode on x86.
- CHR FastPath support for the vmxnet3 and virtio-net drivers.
- CAKE and FQ-CoDel queue types.
- IPv6 NAT.
- Layer 3 hardware offloading, QoS and MLAG on devices with Marvell Prestera switch chips.
- MBIM driver with basic support for all modems that have an MBIM mode.
- VRRP grouping, and connection tracking synchronization between VRRP nodes.
- Virtual eXtensible Local Area Network (VXLAN).
- L2TPv3.
- OpenVPN over UDP.
- WireGuard.
- Hardware offloaded VLAN filtering on RTL8367 (RB4011, RB1100AHx4) and MT7621 (hEX, hEX S, RBM33G) switch chips.
- ZeroTier on ARM and ARM64 devices.
- CPU frequency scaling on x86 devices.
