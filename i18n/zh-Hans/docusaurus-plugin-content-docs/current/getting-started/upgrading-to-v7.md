---
sidebar_key: "getting-started/upgrading-to-v7"
sidebar_position: 9
title: "升级到 v7"
description: "将路由器从 RouterOS v6 升级到 v7：需要做哪些准备、如何执行升级、一次性配置转换会如何处理 BGP、OSPF、MPLS、路由过滤器、PIM-SM 和 User Manager，以及升级后需要检查哪些内容。"
tags:
  - 'upgrade'
  - 'bgp'
  - 'ospf'
source: https://manual.mikrotik.com/docs/getting-started/upgrading-to-v7
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T07:16:23.503Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "升级到 v7"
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

路由过滤器在 v7 中使用类似脚本的语法。[`/routing/filter/rule`](/docs/cli-reference/routing/filter/rule) 中的规则可以采用“if .. then”形式：当条件匹配时，设置路由属性或执行操作。

```ros
/routing/filter/rule
add chain=bgp-in rule="if (dst in 10.0.0.0/8) { accept; }"
```

同一链中的规则自上而下处理，与防火墙规则相同。不带操作的规则会修改路由并将其传递给下一条规则，因此可以每行写一条 `set` 语句。`set` 语句的顺序很重要，每条规则一条语句，可以自上而下看出应用的顺序：

```ros
/routing/filter/rule
add chain=bgp-set rule="set bgp-local-pref 150;"
add chain=bgp-set rule="set distance 77;"
add chain=bgp-set rule="if (dst in 10.0.0.0/8) { accept; }"
```

升级过程会将每条 v6 过滤规则转换为同一链中的一条 v7 规则，并保留注释。升级后请检查以下几点：

- v7 不支持的 v6 选项会从转换后的规则中省略。路由器会在该规则的注释中添加一条以 `upgrade-notes:` 开头的说明，其中指明该选项，例如 `'set-routing-mark to-isp2' not supported`，并禁用该链中的所有规则。在规则被禁用期间，该链不接受任何路由。请检查该链，替换不支持的选项，然后启用这些规则。
- 该链中没有任何规则接受的路由会被拒绝。在 v6 中，未匹配任何规则的路由会被接受。请确保每条链的末尾都带有你期望对剩余路由执行的操作。

[Route Selection and Filtering](/docs/user-guides/routing-and-networking-protocols/route-selection-and-filtering) 页面介绍了规则语法，[Moving from ROSv6 to ROSv7](/docs/user-guides/routing-and-networking-protocols/moving-from-rosv6-to-rosv7#routing-filters) 中还有更多转换后规则的示例。

## PIM-SM

升级不会保留 PIM 配置。组播路由在 [`/routing/pimsm`](/docs/cli-reference/routing/pimsm) 菜单中配置，无需单独的 `multicast` 软件包。升级后请按照 [PIM-SM](/docs/user-guides/routing-and-networking-protocols/multicast/pim-sm) 页面所述重新配置 PIM-SM。

## User Manager

RouterOS v7 采用了新的 [User Manager](/docs/authentication-authorization-accounting/user-manager) 实现。可在 WinBox 和控制台中进行配置；不提供供管理员使用的 Web 界面。

升级不会转换 User Manager 配置：无法直接迁移。v6 数据库会保留在路由器上的原文件夹中，v7 User Manager 则以空数据库启动。找到 v6 数据库时，`database` 菜单会显示其所在文件夹：

```ros
/user-manager/database/print
```

```text
               db-path: /user-manager5
  found-legacy-db-path: user-manager  
               db-size: 148.6KiB      
       free-disk-space: 27.6MiB       
```

要迁移 v6 数据库，请使用该文件夹的路径运行 [`/user-manager/database/migrate-legacy-db`](/docs/cli-reference/user-manager/database/migrate-legacy-db)：

```ros
/user-manager/database/migrate-legacy-db database-path=user-manager
```

该命令会迁移用户、配置文件、限制、它们之间的关联以及路由器。当 v7 数据库已包含数据时，命令会报错并停止。添加 `overwrite=yes` 可删除 v7 数据库中的数据并重新迁移。

启用 User Manager 前，检查迁移后的条目，例如每个限制的限制值。或者，从头配置 User Manager。系统[备份](/docs/getting-started/configuration-management/backup)不包含 User Manager 数据库。

## v7 新增功能 {#new-features-in-v7}

RouterOS v7 采用新内核。路由不再使用路由缓存，某些任务比 v6 占用更多 CPU 和 RAM。

- 新的 NTP 客户端和服务器实现。
- 单个软件包已合并：仅保留 `routeros` 软件包和少数额外软件包。
- 新的命令行风格在菜单层级之间使用斜杠，例如 `/ip/address/print`。仍接受 v6 风格的命令。
- Let's Encrypt 证书。
- REST API。
- x86 上支持 UEFI 启动模式。
- CHR 支持 vmxnet3 和 virtio-net 驱动的 FastPath。
- CAKE 和 FQ-CoDel 队列类型。
- IPv6 NAT。
- 在配备 Marvell Prestera 交换芯片的设备上支持三层硬件卸载、QoS 和 MLAG。
- MBIM 驱动，为所有支持 MBIM 模式的调制解调器提供基本支持。
- VRRP 分组，以及 VRRP 节点之间的连接跟踪同步。
- 虚拟可扩展局域网（VXLAN）。
- L2TPv3。
- OpenVPN over UDP。
- WireGuard。
- 在 RTL8367（RB4011、RB1100AHx4）和 MT7621（hEX、hEX S、RBM33G）交换芯片上支持硬件卸载 VLAN 过滤。
- ARM 和 ARM64 设备上的 ZeroTier。
- x86 设备上的 CPU 频率调节。
