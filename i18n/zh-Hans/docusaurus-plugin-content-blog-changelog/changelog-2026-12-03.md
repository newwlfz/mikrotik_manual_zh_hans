---
title: "文档更新 - 2026 年 12 月 3 日"
date: 2026-12-03T00:00:00.000Z
slug: /changelog-2026-12-03
source: https://manual.mikrotik.com/changelog/changelog-2026-12-03
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 12 月 3 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 12 月 3 日的文档变更摘要。

## 入门 {#getting-started}

-   **[入门指南](/docs/getting-started)**更新了 WAN 设置、端口转发和配置重置的示例，并修订了 x86 安装和 Netinstall 说明。
-   **[CHR 安装](/docs/getting-started/installation-and-upgrade/install/chr-installation)**将最低内存要求列为 256 MB，并推荐 512 MB。**[CHR 许可操作指南](/docs/getting-started/routeros-licensing/chr/chr-licensing)**说明如何通过 `/system/license/renew` 应用购买或转移。

## 无线 {#wireless}

-   **[Wi-Fi](/docs/wireless/wifi)** 已更新独立接入点、中继器和室外链路的示例。**[旧版无线指南](/docs/wireless/abgn)** 更正了 HWMP+ 网状网络的默认值和 Nv2 同步示例。

## 桥接与交换 {#bridging--switching}

-   **[L3 硬件卸载](/docs/bridging-and-switching/l3-hardware-offloading)** 说明 `fasttrack-hw=no` 如何使 FastTrack 保持在软件中处理，并释放交换机内存以容纳规则。

## 高可用性解决方案 {#high-availability-solutions}

-   **[MLAG](/docs/high-availability-solutions/multi-chassis-link-aggregation-group)** 介绍对等设备如何宣告计划内重启，以及会话在[三次未收到心跳](/docs/cli-reference/interface/bridge#mlag-heartbeat)后如何重新连接。

## 诊断和监控 {#diagnostics--monitoring}

-   **[流量生成器](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator)** 介绍如何回放数据包捕获文件、读取进度计数器，并找出导致回放中断的超大帧。

## 用户指南 {#user-guides}

-   **[路由](/docs/user-guides/routing-and-networking-protocols)和[单播](/docs/user-guides/routing-and-networking-protocols/unicast)**：这两个章节的索引页现在提供任务表，可直接跳转到各个页面和菜单。
-   **[路由决策](/docs/user-guides/routing-and-networking-protocols/routing-decision)**：多跳 eBGP 路由本身已携带目标 scope 30，因此无需借助路由过滤器通过 IGP 解析其下一跳。
-   **[多核支持](/docs/user-guides/routing-and-networking-protocols/routing-protocol-multi-core-support)**：在核心数较少的设备上，主进程是更好的选择。

## 防火墙和 QoS {#firewall--qos}

-   **[地址列表](/docs/firewall-and-quality-of-service/firewall/address-lists)**：手册中涵盖了对 IPv6 地址池的引用。

## 认证和 AAA {#authentication--aaa}

-   **[证书](/docs/authentication-authorization-accounting/certificates)和[备份](/docs/getting-started/configuration-management/backup)**：备份用于同一设备上的灾难恢复，因为证书私钥与硬件绑定。将 CA 迁移到另一台路由器，需要导出密钥并在新路由器上导入。若设备丢失，备份流程会执行恢复、重新导入证书、生成新的 SSH 主机密钥（因为备份中携带的是旧密钥），并重置 MAC 地址。

## 开发者指南 {#developer-guides}

-   **[Console inspect](/docs/developer-guides/scripting/console-inspect)**：删除了该命令不会返回的错误消息。

## 硬件 {#hardware}

-   **[以太网路由器指南](/hardware/ethernet-routers/)** 现已为全部 36 个产品页面提供可下载的 PDF，并补充了更多 CCR 和 RB1100 型号的规格。
-   **硬件分类**：配件、天线和电力线通信部分均已按硬件模板重做：产品图片配带链接的标题、一段描述、安全警告列表、Quickstart、供电和 PoE 信息、配置、端口、配件、规格表以及操作系统支持。配件页面根据产品数据重建，MQS 和 Woobm-USB 标记为已停产，这三个部分中的每个页面都新增了可下载的 PDF。
-   **[天线](/hardware/mant-series/)**：mANT 系列页面围绕 15 dBi 和 19 dBi 型号重建，包含各型号的编号安装步骤、接地以及随附部件。
-   **[电力线通信](/hardware/pwr-line/)**：PWR-LINE 页面标明了 EU 和 US 版本，新增安全警告、Quickstart、规格表和操作系统支持，并在正文中说明了 100 Mbit/s 的限制和相位要求。删除了重复已被取代标准的墨西哥电力线条款。
-   **[UP1302C-12](/hardware/up1302c-12/)**：安全提示现在采用标准的环境和处置说明，不再重复触电警告。
