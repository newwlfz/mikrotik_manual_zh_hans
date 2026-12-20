---
title: "文档更新 - 2026 年 6 月 16 日"
date: 2026-06-16T00:00:00.000Z
slug: /changelog-2026-06-16
source: https://manual.mikrotik.com/changelog/changelog-2026-06-16
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 6 月 16 日"
---

2026 年 6 月 16 日文档变更摘要。

## 无线 {#wireless}

-   **[Wi-Fi 6 / 7 (802.11ax/be)](/docs/wireless/wifi/)**：将 WiFi 页面的标题从“Wi-Fi 6 / 6E”改为“Wi-Fi 6 / 7 (802.11ax/be)”，并将“这是正确的章节吗？”提示重构为驱动包表格，在 `wifi-qcom` 之外记录了新的 `wifi-qcom-be`（Wi-Fi 7，例如 hAP be3 media）和 `wifi-mediatek`（例如 hAP ax S、hAP be lite）软件包。同时更新了侧边栏标签和指向该页面的交叉引用，使其保持一致。
-   **[Wireless overview](/docs/wireless/)**：在软件包选择表格中新增了即将推出的 Wi-Fi 7 驱动类型 `wifi-qcom-be` 和 `wifi-mediatek`，以及一个 WiFi 7 系列条目，并将 hAP be lite 加入型号命名示例。
-   **[Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac/)**：明确说明 `wifi-qcom-ac` _取代_ `wireless` 软件包，而不是与其一同安装，并弱化了驱动兼容性警告。
-   **[Wireless station modes](/docs/wireless/user-guides/wireless-station-modes/)**：在站点模式适用性矩阵中新增了 `wifi-qcom` 列，并说明可用的站点模式取决于已安装的驱动和无线协议。
-   **[802.11 a/b/g/n](/docs/wireless/abgn/)**：对旧版 `/interface/wireless`、CAPsMAN、W60G 和 WiFi 配置指南进行了复核修正——包括 CAPsMAN `upgrade-policy` 和 `rates.basic` 的说明以及证书有效期示例。

## 物联网 {#internet-of-things}

-   **[ChirpStack](/docs/internet-of-things/lora/user-guides/chirpstack/)**：新增指南，介绍如何将 MikroTik LoRaWAN 网关注册到开源 ChirpStack 服务器。

## Firewall & QoS

-   **[Connection tracking](/docs/firewall-and-quality-of-service/connection-tracking/)**：对该章节进行了复核修正——扩展了 `untracked` 连接状态和 RAW 规则的说明，记录了 `loose-tcp-tracking` 和 `udp-timeout`，并对 NAT、过滤规则、队列（CAKE、HTB、FIFO）以及 DDoS 防护和端口敲门案例研究进行了澄清。

## 用户指南 {#user-guides}

-   **[路由决策](/docs/user-guides/routing-and-networking-protocols/routing-decision/)**：路由文档审校修正：明确了下一跳查找以及通过路由过滤器进行路由重分发，并修复了 BGP、OSPF、MPLS/VPLS、组播、VRF 和 ROSv6→v7 迁移页面中的问题。

## 入门 {#getting-started}

-   **[Backup](/docs/getting-started/configuration-management/backup/)**：记录了备份的 `encryption` 属性（`aes-sha256` / `rc4`）和密码加密行为，并对 installation/upgrade、networking-fundamentals（IPv6）和 securing-your-router 页面进行了复核，进一步澄清了相关内容。
-   **[首次配置](/docs/getting-started/first-time-configuration/)**：重新组织了本指南，更新了内容并加入了新的 WinBox4 截图——更清晰的逐步操作流程（物理连接、下载 WinBox、通过 Neighbor Discovery 查找路由器、加固路由器以及用户密码管理），并将无线设置分为三代：传统 `/interface wireless`、现代 `/interface wifi`，以及高级 MLD / 多射频 / WiFi 6E 类设置。

## 硬件 {#hardware}

-   **[磁盘](/docs/hardware/disks/)**：对硬件页面进行了复核更正——新增了磁盘共享属性（`auto-media-sharing`、SMB/NFS 共享）和支持的格式化文件系统，并修正了接地、LED、LCD 触摸屏、PoE-out、端口、产品命名和 RouterBOOT 的措辞。

## 诊断与监控 {#diagnostics--monitoring}

-   **[Detect Internet](/docs/diagnostics-monitoring-and-troubleshooting/detect-internet/)**：审阅修订——明确了 WAN 可达性检查（通过 UDP 端口 30000 访问 cloud.mikrotik.com，每 2 分钟检查一次），并修复了日志记录、Netwatch、SNMP、traffic-flow、torch 及其他诊断工具中的问题。

## 高可用性解决方案 {#high-availability-solutions}

-   **[Bonding](/docs/high-availability-solutions/bonding/)**：对 Bonding 和负载均衡指南进行了审阅修订，包括修正后的 EoIP 隧道示例。

## 开发者指南 {#developer-guides}

-   **[API](/docs/developer-guides/api/)**：审阅校对修正——明确了 API 协议长度编码（最高 0xFFFFFFFF 的四字节长度），更新了 Python 3 TLS 示例，并修正了 REST API 和脚本页面。

## CLI Reference

-   **[CLI Reference](/docs/cli-reference/)**：记录了 `m` 地址标志（多播地址）。

## 其他章节 {#other-sections}

-   **第二轮文档审阅**：对其余章节进行了拼写、语法、措辞和事实性修正——[System](/docs/system-information-and-utilities/fetch/)（Fetch、电子邮件、时钟、Device-mode、IP packing）、[Storage](/docs/storage/nvme-over-tcp/)（更清晰的 NVMe-over-TCP 设置、BTRFS、RAID、SMB、加密存储）、[Network Management](/docs/network-management/dhcp/)（DHCP、DNS、Cloud Back To Home（远程回家） / 文件共享、Web/反向代理、SOCKS）、[Mobile Networking](/docs/mobile-networking/lte-5g/)（LTE/5G、GPS、双 SIM 卡、SMS）、[Management Tools](/docs/management-tools/tr-069/)（TR-069、CLI、Quick Set、SSH、WinBox）、[Internet of Things](/docs/internet-of-things/mqtt/)（MQTT、蓝牙、LoRa、GPIO、Wiliot）、[Wired Connections](/docs/wired-connections/ethernet/)（以太网、接口兼容性、PWR-Line）和 [VPN](/docs/virtual-private-networks/ipsec/)（IPsec、L2TP、SSTP、OpenVPN、WireGuard、PPPoE 以及隧道指南）。
-   **[Wireless](/docs/wireless/wifi/)**：格式修正——表格内的警告消息现已正确渲染，hAP ac² 等硬件型号名称使用正确的上标。
