---
title: "Documentation updates - November 5, 2026"
date: 2026-11-05T00:00:00.000Z
slug: /changelog-2026-11-05
source: https://manual.mikrotik.com/changelog/changelog-2026-11-05
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:51:29.089Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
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

-   **[First time configuration](/docs/getting-started/first-time-configuration/)**: The port-forward example now limits the rule with `in-interface-list=WAN` and explains what happens without it: local devices connecting to that port on any internet server would be redirected too.
-   **[Upgrade](/docs/getting-started/installation-and-upgrade/upgrade/)**: Added the command-line upgrade steps (`/system/package/update/check-for-updates` and `install`).
-   **[Securing your router](/docs/getting-started/securing-your-router/)**: When the router is the DNS server for the network, keep `allow-remote-requests=yes`; the default firewall drops DNS queries from the internet.

## Hardware

-   **[RouterBOARD pages](/hardware/rb450gx4/), [RB911 series](/hardware/rb911-series/)**: Added product specification tables to the RouterBOARD documentation, moved the specifications under the Extension slots and ports section, standardized the Reset button sections, linked the product names, bulleted the safety warnings, and removed the leftover Confluence formatting.
-   **Hardware pages**: The RouterOS update instructions now link the Downloads section of each product page.

## Management Tools

-   **[WinBox](/docs/management-tools/winbox/)**: Documented the **Set file password** action, which encrypts the saved passwords in the `.cdb` device list (the most recently used password cannot be encrypted), and the `winbox` service on TCP port 8291, including how to change the port.
-   **[CMR](/docs/management-tools/cmr/)**: Changes that CMR makes on a client are now documented as `cmr:<user>@<address>` in the client log. The **[cmr/vlan](/docs/cli-reference/cmr/vlan/)** rule requires `port-labels`, so a VLAN rule always names the ports it configures instead of applying to every port of a device.

## Network Management

-   **[DHCP server](/docs/network-management/dhcp/server/)**: New example for giving a device a fixed address with a static lease, without changing anything on the device.
-   **DHCP server**: The server's `address-lists` add the address of each bound lease to firewall address lists; a static lease's own `address-lists` override the server's lists for that lease.

## System

-   **[Neighbor discovery](/docs/system-information-and-utilities/neighbor-discovery/)**: LLDP neighbors are in a separate table (`/ip/neighbor/lldp`), now documented on the page, in the CLI reference and for SNMP.

## User Guides

-   **[Policy routing](/docs/user-guides/routing-and-networking-protocols/policy-routing/)**: New example that sends one device through a second WAN, with a routing table, a `check-gateway=ping` route and a routing rule.

## VPN

-   **[EoIP](/docs/virtual-private-networks/eoip/)**: Documented EoIPv6 (`/interface/eoipv6`) as a separate encapsulation (next header 97 with a 2-byte tunnel ID, not GRE), the `tunnel-id` requirement (a mismatch keeps the running flag off; with keepalive off the flag stays up), and the MTU arithmetic: 1458 bytes over IPv4 and 1444 over IPv6 on a 1500-byte path.

## High Availability Solutions

-   **[Bonding](/docs/high-availability-solutions/bonding/)**: Added an LACP example (`mode=802.3ad`) and stated that the default mode is `balance-rr`.
-   **[Failover WAN backup](/docs/high-availability-solutions/load-balancing/failover-wan-backup/)**: The host routes and default routes now appear in one configuration block.

## Authentication & AAA

-   **[User](/docs/authentication-authorization-accounting/user/)**: New example for creating a read-only user: a group with the `read` policy and the policies of the login tools, then a user in that group.
