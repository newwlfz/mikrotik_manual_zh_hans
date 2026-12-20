---
title: "文档更新 - 2026 年 10 月 5 日"
date: 2026-10-05T00:00:00.000Z
slug: /changelog-2026-10-05
source: https://manual.mikrotik.com/changelog/changelog-2026-10-05
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 5 日"
---

2026 年 10 月 5 日文档更改摘要。

## Site

-   **文档版本管理**：RouterOS 7.25 的文档已冻结为版本 **7.25**，可从版本下拉列表中选择。当前文档现已描述 RouterOS 7.26。

## 管理工具 {#management-tools}

-   **[CMR](/docs/management-tools/cmr/)**: CMR 新指南：`cmr` 软件包中的服务器，用于监控和管理 RouterOS 设备群，自 RouterOS 7.26beta1 起可用。内容涵盖：
    -   CMR 能做什么、不能做什么，服务器与其客户端如何连接，以及新用户从何处开始。
    -   启用服务器及其设置，以及配对设备，包括典型场景和双方所需的密码与确认要求。
    -   管理设备：设备属性、标签和标签选择语法（`+` 表示 AND，`-` 表示 AND NOT），以及同时在多台设备上执行命令。
    -   实时仪表板（`/cmr/device/dashboard`），包含屏幕截图及其八个部分的说明。
    -   设备群升级：升级规则，使用 `trigger`、`run-next` 或 `device/upgrade` 提前启动升级，升级源与本地 `packages-directory`，任务状态和结果（设备显示 `no upgrade available` 计为升级失败），以及 `strategy` 和 `fail-policy` 设置。
    -   告警规则：条件，日志、脚本和 webhook 操作，设备组、事件组和告警组中操作文本的占位符，以及规则的触发方式。
    -   网络拓扑：布局、节点和链接，`add-devices` 和 `rebuild-links`，并附经过验证的示例和屏幕截图。
    -   应用流量、集中式 WiFi 配置（网络、射频、设置的应用方式、网桥和 VLAN 行为），以及 VLAN 预配，包含经过验证的示例和导致无法访问控制器的风险。
-   **[CMR-Client](/docs/management-tools/cmr/client/)**: 设备端的新页面，该部分属于主 RouterOS 软件包：使用 `controller-addresses` 启用客户端，从客户端发起配对并使用其自身的 `pairing-requirement`（`none`、`password` 或 `confirm`），断开连接，以及故障排除。

## CLI Reference

-   **[`/cmr`](/docs/cli-reference/cmr/)**, **[`/cmr/client`](/docs/cli-reference/cmr/client/)**: CMR 服务器和客户端的新增参考文档，逐一说明每个参数：告警规则（`alert`、`show-devices`、`test`），设备（`apptraffic`、`dashboard`、`pair`、`reboot`、`run-script`、`upgrade`、`wifi-logs`），拓扑（`layout`、`node`、`link`、`add-devices`、`rebuild-links`），升级（`upgrade`、`job`、`run-next`、`show-devices`、`trigger`、`version-check`），以及 `vlan` 和 `wifi` 预配菜单。
-   **[`/interface/ethernet/pon`](/docs/cli-reference/interface/ethernet/pon/)**, **[`/interface/wifi/dashboard`](/docs/cli-reference/interface/wifi/dashboard/show/)**, **[`/system/dashboard`](/docs/cli-reference/system/dashboard/show/)**, **[`/tool/apptraffic`](/docs/cli-reference/tool/apptraffic/)**: 重新生成 RouterOS 7.26beta1 的参考文档。新命令：带 ONU 标识的 PON 设置（`onu-model`、`onu-registration-id`、`onu-serial-number`、`onu-vendor-id`，也适用于 [`/interface/ethernet`](/docs/cli-reference/interface/ethernet/)），WiFi 和系统仪表板，应用流量统计，[`/interface/wireless/snooper/snoop`](/docs/cli-reference/interface/wireless/snooper/snoop/)，以及用于交换机规则的 `reset-counters-all`。新参数：[网桥](/docs/cli-reference/interface/bridge/)上的 `dhcp-snooping-vlan-ids`，[端口隔离](/docs/cli-reference/interface/ethernet/switch/port-isolation/)中的 `current-forwarding-override`，以及 [LTE 接口](/docs/cli-reference/interface/lte/)上的 `apn-profile`。在 [`/interface/vlan`](/docs/cli-reference/interface/vlan/) 上，`force-mac-address` 现为 `forced-mac-address`，并且 `bandwidth` 已从以太网和[电力线](/docs/cli-reference/interface/pwr-line/)接口中移除。
-   **[`/interface/wifi/configuration`](/docs/cli-reference/interface/wifi/configuration/)**, **[`/interface/wifi/network`](/docs/cli-reference/interface/wifi/network/)**, **[`/caps-man/configuration`](/docs/cli-reference/caps-man/configuration/)**: 子菜单中的设置现在连同其前缀一起列出，与在命令行上设置时一致，例如 `security.authentication-types`。WiFi 使用 `aaa.`、`channel.`、`datapath.`、`interworking.`、`security.` 和 `steering.`；旧版 CAPsMAN 使用 `channel.`、`configuration.`、`datapath.`、`rates.` 和 `security.`。
-   **[CLI 参考](/docs/cli-reference/)**: 地址参数标志解释了 `i`（用仅接口名代替地址，例如将点对点接口用作路由网关）和新的 `%` 标志（地址上的接口后缀，如 `fe80::1%ether1`）。所有接受 IPv6 地址的参数也接受带有 `%interface` 后缀的链路本地地址。

## 入门 {#getting-started}

-   **[软件包](/docs/getting-started/installation-and-upgrade/packages/)**：新增 `cmr` 软件包，支持 arm、arm64 和 x86 架构，并附有 CMR 指南的链接。

## 无线 {#wireless}

-   **[WiFi](/docs/wireless/wifi/)**：`wifi-qcom-ac` 驱动不支持 `ft-preserve-vlanid` 参数。
-   **[Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac/)**：新增警告：`wifi-qcom-ac` 驱动专为室内设备设计。该驱动可安装在室外型号（LDF 5 ac、LHG XL 5 ac、LHG XL 52 ac、NetMetal ac²、mANTBox 52 15s、SXTsq 5 ac）上，但不支持链路长度超过 2 km 所需的 `distance` 设置，因此室外板卡请使用 `wireless` 驱动。
