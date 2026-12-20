---
title: "文档更新 - 2026 年 11 月 5 日"
date: 2026-11-05T00:00:00.000Z
slug: /changelog-2026-11-05
source: https://manual.mikrotik.com/changelog/changelog-2026-11-05
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:22:06.209Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 5 日"
---

2026 年 11 月 5 日文档变更摘要。

## 容器 {#containers}

-   **[Apps](/docs/containers/apps/)**：重写了应用文档，并移除了现已拥有独立参考页面的命令。[app CLI 参考](/docs/cli-reference/app/)介绍了 `settings`、`setup`、`update`、`cleanup`、`network`、`restart` 和 `remove`，包括网络标志和 `allow-outgoing-access`。
-   **[Containers](/docs/containers/)**：添加了在创建第一个容器之前启用 Container 的步骤：安装 `container` 软件包，并在 Device-mode 中开启 Container，该功能默认处于关闭状态。

## 桥接与交换 {#bridging--switching}

-   **[网桥与交换](/docs/bridging-and-switching/)**：桥接流量会绕过 IP/IPv6 防火墙，除非启用 `use-ip-firewall`。`use-ip-firewall` 的说明解释了启用它带来的变化：网桥 Fast Path 会关闭，因此该流量的 FastTrack 会停止工作，额外的链还会消耗 CPU。路由流量和网桥上的 VLAN 接口本身已经通过 IP 防火墙。
-   **[网桥与交换](/docs/bridging-and-switching/)**：默认情况下，DHCP snooping 应用于网桥的所有 VLAN；`dhcp-snooping-vlan-ids` 属性将其限制为列出的 VLAN，其他 VLAN 中的 DHCP 消息会直接转发而不进行 snooping。该示例使用两台位于 VLAN 10 并启用 Option 82 的交换机。
-   **[网桥 VLAN 表](/docs/bridging-and-switching/user-guides/bridge-vlan-table/)**：清晰地命名了交换机芯片部分，并将 VLAN 页面指向 trunk/access 示例。

## Firewall & QoS

-   **[过滤](/docs/firewall-and-quality-of-service/firewall/filter/)**：新增了关于阻止已打开连接的部分。位于接受或 FastTrack 已建立连接的规则之后的 drop 规则只会阻止新连接；要阻止已打开的连接，请将 drop 规则放在这些规则之前。
-   **[PCQ 示例](/docs/firewall-and-quality-of-service/queues/pcq-example/)**：针对整个 LAN 给出了合理的每设备限制（下载 10 Mbit/s，上传 5 Mbit/s），包含 `pcq-classifier` 和 `pcq-rate` 的单位，并说明经 FastTrack 处理的流量会绕过队列。

## 入门 {#getting-started}

-   **[首次配置](/docs/getting-started/first-time-configuration/)**：端口转发示例现在通过 `in-interface-list=WAN` 限制规则，并说明不加此限制时会发生什么：本地设备连接到任意互联网服务器上的该端口时也会被重定向。
-   **[升级](/docs/getting-started/installation-and-upgrade/upgrade/)**：新增命令行升级步骤（`/system/package/update/check-for-updates` 和 `install`）。
-   **[保护路由器安全](/docs/getting-started/securing-your-router/)**：当路由器是网络的 DNS 服务器时，请保留 `allow-remote-requests=yes`；默认防火墙会丢弃来自互联网的 DNS 查询。

## 硬件 {#hardware}

-   **[RouterBOARD 页面](/hardware/rb450gx4/)、[RB911 系列](/hardware/rb911-series/)**：在 RouterBOARD 文档中新增了产品规格表，将规格移至“扩展插槽和端口”章节下，统一了 Reset 按钮章节，为产品名称添加了链接，将安全警告改为项目符号列表，并移除了残留的 Confluence 格式。
-   **硬件页面**：RouterOS 更新说明现已链接到各产品页面的 Downloads 章节。

## 管理工具 {#management-tools}

-   **[WinBox](/docs/management-tools/winbox/)**：记录了 **Set file password** 操作，该操作会加密 `.cdb` 设备列表中已保存的密码（最近使用的密码无法加密），还记录了 TCP 端口 8291 上的 `winbox` 服务，包括如何更改该端口。
-   **[CMR](/docs/management-tools/cmr/)**：CMR 在客户端上所做的更改现在会在客户端日志中记录为 `cmr:<user>@<address>`。**[cmr/vlan](/docs/cli-reference/cmr/vlan/)** 规则要求 `port-labels`，因此 VLAN 规则始终会指明其配置的端口，而不会应用到设备的所有端口。

## 网络管理 {#network-management}

-   **[DHCP server](/docs/network-management/dhcp/server/)**：新增示例：通过静态租约为设备分配固定地址，无需对设备进行任何更改。
-   **DHCP server**：服务器的 `address-lists` 会将每个已绑定租约的地址添加到防火墙地址列表中；静态租约自身的 `address-lists` 会覆盖该租约对应的服务器列表。

## 系统 {#system}

-   **[邻居发现](/docs/system-information-and-utilities/neighbor-discovery/)**：LLDP 邻居位于单独的表（`/ip/neighbor/lldp`）中，现已记录在页面、CLI 参考和 SNMP 中。

## 用户指南 {#user-guides}

-   **[策略路由](/docs/user-guides/routing-and-networking-protocols/policy-routing/)**: 新增示例：通过第二个 WAN 转发一台设备，使用一个路由表、一条 `check-gateway=ping` 路由和一条路由规则。

## VPN

-   **[EoIP](/docs/virtual-private-networks/eoip/)**: 说明了 EoIPv6（`/interface/eoipv6`）作为一种单独的封装（next header 97，带 2 字节隧道 ID，并非 GRE）、`tunnel-id` 要求（不匹配时 running 标志保持关闭；关闭 keepalive 时该标志保持开启），以及 MTU 计算方式：在 1500 字节路径上，IPv4 为 1458 字节，IPv6 为 1444 字节。

## 高可用性解决方案 {#high-availability-solutions}

-   **[Bonding](/docs/high-availability-solutions/bonding/)**：新增 LACP 示例（`mode=802.3ad`），并说明默认模式为 `balance-rr`。
-   **[Failover WAN backup](/docs/high-availability-solutions/load-balancing/failover-wan-backup/)**：主机路由和默认路由现在位于同一个配置块中。

## Authentication & AAA

-   **[User](/docs/authentication-authorization-accounting/user/)**：新增创建只读用户的示例：创建一个具有 `read` 策略和登录工具策略的组，然后在该组中创建用户。
