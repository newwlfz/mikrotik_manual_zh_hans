---
title: "文档更新 - 2026年9月23日"
date: 2026-09-23T00:00:00.000Z
slug: /changelog-2026-09-23
source: https://manual.mikrotik.com/changelog/changelog-2026-09-23
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026年9月23日"
---

2026 年 9 月 23 日文档变更摘要。

## 网络管理 {#network-management}

-   **[DHCP](/docs/network-management/dhcp/)**：将原单一的 DHCP 页面拆分为一个章节，其中包含独立页面：[DHCP Client](/docs/network-management/dhcp/client/)、[DHCP Server](/docs/network-management/dhcp/server/)、[DHCP Relay](/docs/network-management/dhcp/relay/)、[DHCPv6 Client](/docs/network-management/dhcp/dhcpv6-client/) 和 [DHCPv6 Server](/docs/network-management/dhcp/dhcpv6-server/)。章节页面现在说明 DHCP 的工作原理：DISCOVER/OFFER/REQUEST/ACK 交互和广播标志、租约续期（在租约时间的 50% 时续订、87.5% 时重新绑定）、地址冲突检测、客户端标识、常用选项以及为何选项 121 会使客户端忽略选项 3、中继和 `giaddr`，以及 DHCPv6 有何不同。所有 DHCP 页面上的行为均在 RouterOS 7.25 上核对，并且每个页面现在都以配置示例开头，而属性表已移至 CLI Reference。
-   **[DHCP Client](/docs/network-management/dhcp/client/)**：新增简介，说明客户端从租约中应用哪些内容；新增“租约生成的路由”一节，涵盖 `add-default-route` 的各模式、路由距离以及与其他默认路由形成 ECMP 的情形，以及 VRF 表中的路由。更正了 `disabled`（`no`）和 `default-route-distance`（`1`）的默认值，记录了 `dhcp-options`，并移除了 RouterOS v6 的 `client-id` 和 `host-name` 属性。修复了两个无法工作的脚本示例：子网外网关脚本现设置为客户端自身的脚本（作为独立的系统脚本时无法访问租约变量），`WAN1` 租约脚本现在会创建其路由表。
-   **[DHCP Server](/docs/network-management/dhcp/server/)**：重写了租约分配说明（通过 ARP 和 ICMP 检查地址，正在使用的地址会保留为 `conflict` 租约，静态地址不做检查），并精确解释了 `authoritative`：`no` 仅忽略针对未知地址的广播请求，而单播续订始终会被应答。删除了关于 DNS 条目需要已有 DNS 区域的错误说明，将 `setup` 引导流程更新为当前提示（包括新增的 `send dns` 问题），把手动配置改为编号步骤，并修复了 `force` 示例（原示例未指定任何选项）。
-   **[DHCP Relay](/docs/network-management/dhcp/relay/)**：根据使用两台路由器进行的测试重写。新增关于中继代理信息（选项 82）以及 DHCP 服务器如何将其用于租约和静态租约匹配的一节，指出新建的 IPv4 中继默认处于禁用状态，解释了 VRF 示例为何需要其 dst-nat 规则和跨 VRF 路由，并更正了 DHCPv6 中继的说明：它发送 Relay-Forward 消息（而非 Hop-by-Hop 选项），默认防火墙必须允许客户端侧接口上的 UDP 端口 547，另有一节介绍 `store-relayed-bindings`。
-   **[DHCPv6 Client](/docs/network-management/dhcp/dhcpv6-client/)**、**[DHCPv6 Server](/docs/network-management/dhcp/dhcpv6-server/)**：新增简介，涵盖请求类型、动态池、DUID 和 IAID，以及服务器发起的续期（设置发生变化时，服务器会自行发送 Reconfigure 消息）。说明 DNS 条目仅为地址绑定创建为 AAAA 记录，修正了示例中无效的 IPv6 前缀，并将所有示例输出更新为 RouterOS 7 格式。
-   **[反向代理](/docs/network-management/proxy/reverse-proxy/)**：重写了该页面，包含配置示例（导入证书、添加规则并在防火墙中允许 HTTPS），以及若干新章节：规则如何根据 TLS 服务器名称选择（SNI，仅精确匹配）、路由器出示哪个证书、Web 服务器收到什么（纯 HTTP/1.1，带 `X-Forwarded-For`、`X-Forwarded-Proto`、`Forwarded` 及相关标头）、服务端口、Container 应用的动态规则，以及使用 `rproxy` 日志进行故障排查。新增警告说明当两个服务都使用 443 端口时，`www-ssl` 会在重启后占用 443 端口。更正了菜单路径（`/ip/reverse-proxy`）和默认值：新规则默认启用，且 `sni`、`ip-address` 和 `port` 为必填项。属性表已移至 CLI Reference。

## CLI Reference

-   **[/ip/dhcp-client](/docs/cli-reference/ip/dhcp-client/)**、**[/ip/dhcp-server](/docs/cli-reference/ip/dhcp-server/)**、**[/ip/dhcp-relay](/docs/cli-reference/ip/dhcp-relay/)**、**[/ipv6/dhcp-client](/docs/cli-reference/ipv6/dhcp-client/)**、**[/ipv6/dhcp-server](/docs/cli-reference/ipv6/dhcp-server/)**、**[/ipv6/dhcp-relay](/docs/cli-reference/ipv6/dhcp-relay/)**：为 DHCP 和 DHCPv6 客户端、服务器、租约、绑定、网络、选项、匹配器、警报和中继中约 180 个原先为空的参数、标志和命令编写了说明（包括默认值），全部在 RouterOS 7.25 上核对。其中涵盖此前任何地方都未记录的参数，例如 `ipv6-only-preferred`（选项 108）、`accept-prefix-without-address`、`rapid-commit`、中继 `monitor` 计数器以及 DHCPv6 中继 `routes` 菜单，并更正了错误细节，例如静态 DHCPv6 绑定的默认 `life-time`（`1w`）以及 `server-address` 的含义。
-   **[/ip/reverse-proxy](/docs/cli-reference/ip/reverse-proxy/)**：说明了规则标志以及 `sni`、`ip-address`、`port` 和 `certificate` 参数，在 RouterOS 7.25 上核对，包括回退到 `/ip/service` 证书，以及名称未匹配和证书缺失时的日志消息。

## 系统 {#system}

-   **[服务](/docs/system-information-and-utilities/services/)**：`reverse-proxy` 服务链接到“反向代理”页面，`certificate` 属性说明未配置独立证书的反向代理规则将使用该服务证书。

## 存储 {#storage}

-   **[加密存储](/docs/storage/encrypted-storage/)**：从 RAID1 示例中移除了 `crypt-mode=encryption-and-integrity` 设置。
