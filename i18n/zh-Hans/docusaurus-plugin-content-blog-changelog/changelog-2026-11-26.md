---
title: "Documentation updates - November 26, 2026"
date: 2026-11-26T00:00:00.000Z
slug: /changelog-2026-11-26
source: https://manual.mikrotik.com/changelog/changelog-2026-11-26
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:22:06.209Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 11 月 26 日文档更改摘要。

## 无线 {#wireless}

-   **[CAPsMAN 网络的引导](/docs/wireless/wifi/configuring-steering/)**：新增的 Wi-Fi 指南。`/interface/wifi/steering` 在手册中没有任何配置示例。该指南创建一个 CAPsMAN 配置文件，其中 `transition-threshold` 为 −65 并启用 802.11r；每个频段一条预配置规则，使用 `name-format=%I-5g` 和 `%I-2g`；CAP 端固定为 CAPsMAN 地址并关闭发现。文中展示了注册表、动态邻居组、漫游日志以及需要删除的调试日志规则，并解释了 `transition-time`，该参数会断开不移动的客户端。
-   **[设备专属密码短语和 VLAN](/docs/wireless/wifi/configuring-ppsk/)**：新增的 Wi-Fi 指南。`/interface/wifi/security/multi-passphrase` 此前只有属性表。该指南设置一个 SSID，并为员工、IoT 和访客设置密码短语组，然后对其进行预配置；在注册表中显示每个客户端的密码短语注释；为 IoT 和访客 VLAN 分配各自的地址、DHCP 和 forward 链丢弃规则，使访客无法进入办公 LAN，也无法访问 IoT。禁用密码短语会撤销该密码短语。
-   **[企业级 Wi-Fi 与 MAC 认证](/docs/wireless/wifi/configuring-enterprise-and-mac-authentication/)**：新增的 Wi-Fi 指南。`/interface/wifi/aaa` 以及使用 `query-radius` 的 MAC 认证此前没有示例；现有的企业级指南介绍的是使用 `/radius` 的独立接入点，而非 CAPsMAN。该指南创建证书，为员工创建使用 PEAP/MSCHAPv2 的 User Manager 组，为设备创建使用 PAP 的组；创建一个 Staff SSID，启用 WPA2-Enterprise 和带 FT 的 WPA3-Enterprise，以及一个使用 PSK 的 IoT SSID，并添加一条访问列表规则，通过 `username-format=aaaaaaaaaaaa` 将 MAC 地址发送到 RADIUS。该指南链接自 [User Manager](/docs/authentication-authorization-accounting/user-manager/) 页面。
-   **[hAP be3 Media 快速入门](/docs/wireless/wifi/first-steps-hap-be3-media/) 和 [多链路操作](/docs/wireless/wifi/multi-link-operation/)**：新增的 Wi-Fi 页面。第一篇介绍连接、默认配置的作用、互联网连接检查、使用 `/interface/wifi/network` 创建自有 Wi-Fi 网络，以及独立的 2.4 GHz IoT 网络。第二篇介绍支持 MLO 的射频、通过 network 菜单配置 MLO、`mlo=no`、WPA3 要求、不使用 network 菜单的 MLD、在 CAPsMAN 中使用 MLO，以及如何检查客户端。

## Firewall & QoS

-   **[数据包流程](/docs/firewall-and-quality-of-service/packet-flow-in-routeros/)**：四个交换芯片示意图已按页面其他示意图的风格重绘为 SVG，提供浅色和深色版本，菱形更宽，并高亮显示了每个操作步骤的路径。

## 入门 {#getting-started}

-   **[升级](/docs/getting-started/installation-and-upgrade/upgrade/)，[软件包](/docs/getting-started/installation-and-upgrade/packages/)**：截图已在 WinBox 4.5 中重新拍摄，文中使用 192.168.88.1 和 192.168.88.2 替代内部实验环境地址，页面中明确标注 Upload 按钮。镜像仅获取版本高于自身的软件包。新增一个针对本地软件包源和镜像的 CLI 示例，用于替换仅介绍 WinBox 的章节：在主路由器上配置 read、winbox 和 ftp 用户，可选配置带 `packs` 和 `force-check` 的镜像，然后在执行升级的路由器上刷新并运行 `download-all`。最短检查间隔为 5 分钟。
-   **[IPv6 邻居发现](/docs/getting-started/networking-fundamentals/ipv6-neighbor-discovery/)**：记录了由地址池派生的前缀生存时间及其他路由器通告选项。

## 诊断和监控 {#diagnostics--monitoring}

-   **[Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch/) 和 [VRF](/docs/user-guides/routing-and-networking-protocols/vrf/)**：说明了 DNS 探测在 VRF 中的行为。

## VPN

-   **[GRE](/docs/virtual-private-networks/gre/) 和 [EoIP](/docs/virtual-private-networks/eoip/)**：纯 IPv6 站点示例：桥接的 EoIPv6 隧道和 IPv4-over-GRE6 隧道，两者均运行在采用默认防火墙的纯 IPv6 链路上，无需添加规则。`remote-address` 在 `gre`、`gre6`、`eoip` 和 `eoipv6` 上接受 DNS 名称，解析后的地址会显示在 `current-remote-address` 中。修正了 GRE 故障排除中声称其仅接受 IP 地址的表述。

## Authentication & AAA

-   **[User Manager](/docs/authentication-authorization-accounting/user-manager/) 和 [RADIUS](/docs/authentication-authorization-accounting/radius/)**：新增“在用户连接期间更改套餐”一节，说明如何通过 CoA 使用 `activate-user-profile` 更改限制，并提供一张表格，列出哪些更改会发送 CoA、哪些会发送 Disconnect，以及 NAS 无响应时会发生什么。另有新增：“带域名的用户名”和“将另一个 realm 的用户发送到另一台服务器”。RADIUS 现在说明：传入请求使用地址与源地址匹配的条目的密钥进行校验；通过 `Acct-Session-Id` 查找 DHCP 租约；路由器登录会返回 NAK。所有示例均使用中性的用户名。

## 桥接与交换 {#bridging--switching}

-   **[QoS](/docs/bridging-and-switching/quality-of-service/)**：PFC 部分和 pause-threshold 参考说明了全局 XOFF 是按端口阈值应力求避免的最后手段；在没有 Dynamic Buffers 的芯片上，应将阈值保持在 25% 或以下；指出同时发生拥塞的端口的缓冲区使用量会累加；并将 `auto` 描述为通用默认值。恢复阈值表示低于暂停阈值的距离。

## 开发者指南 {#developer-guides}

-   **[API](/docs/developer-guides/api/) 和 [REST API](/docs/developer-guides/rest-api/)**：记录了 API 的 JSON 响应和 REST API 的值类型。

## 管理工具 {#management-tools}

-   **[WinBox](/docs/management-tools/winbox/)**: Documented launching WinBox 4 from the command line, and added the GUI settings panel screenshot, the reset configuration dialog and the FastTrack dummy rules.

## Hardware

-   **Hardware quick guides**: A quick guide batch was published with its PDFs.
