---
title: "文档更新 - 2026 年 10 月 9 日"
date: 2026-10-09T00:00:00.000Z
slug: /changelog-2026-10-09
source: https://manual.mikrotik.com/changelog/changelog-2026-10-09
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 9 日"
---

2026 年 10 月 9 日的文档变更摘要。

## 诊断和监控 {#diagnostics--monitoring}

-   **[Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch/)**：已重写并在 RouterOS 7.26beta1 上测试。每种探测类型（simple、ICMP、TCP-conn、HTTP-GET、HTTPS-GET、DNS）都有独立章节，包含可运行示例，并解释阈值如何决定判定结果——包括未设置时阈值也有默认值，以及 `early-success-detection` 和 `early-failure-detection` 如何与 `thr-loss-count` 配合工作。Scripts 章节介绍探测变量、内部 `*sys` 用户和四种允许的脚本策略。
-   **[Neighbor discovery](/docs/system-information-and-utilities/neighbor-discovery/)**：已重写。新增“选择参与的接口”章节（`discover-interface-list`、`mode=rx-only`、主接口和从接口的行为），以及一个 LLDP-MED Network Policy 示例，用于配置带标记语音 VLAN 和未标记 PC 数据的 VoIP 电话端口。LLDP TLV、老化时间和 SNMP 行为记录在“技术细节”中。
-   **[Profiler](/docs/diagnostics-monitoring-and-troubleshooting/profiler/)**：已重写。记录 `cpu=total`、`cpu=all` 和单核视图，`duration` 和 `freeze-frame-interval`，首批帧显示的内容，“查找繁忙进程”操作步骤，以及完整分类器表，包括系统行和 `unclassified` 回退项。
-   **[Health](/docs/diagnostics-monitoring-and-troubleshooting/health/)**：已扩充，包含完整读数表（名称、单位、编号）、电压和温度详情、电源状态表、旧设备说明、风扇控制行为（包括 PoE-out 负载表和手动风扇控制），以及监控选项：SNMP trap 和 OID、REST API 和电子邮件警报示例。
-   **[Traffic Flow](/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow/)**：已重写。涵盖启用服务和选择接口、数据包采样、导出目标、流计数器监控器、IPFIX 字段选择、最小端到端示例，以及关于统计哪些流量的说明（仅限经 CPU 路由的流量，镜像帧不会到达 input 链）。
-   **[Resource](/docs/diagnostics-monitoring-and-troubleshooting/resource/)**：已重写。实时监控、逐核 CPU 明细、中断（IRQ）绑定及示例、Receive Packet Steering 及其适用场景、PCI/USB/SCSI 硬件映射，以及 USB 设备授权和电源重置。
-   **[Interface stats and monitor-traffic](/docs/diagnostics-monitoring-and-troubleshooting/interface-stats-and-monitor-traffic/)**：已重写。解释 `stats` 和 `stats-detail` 计数器（包括 Fast Path 计数器、队列丢弃和链路断开计数），以及 `monitor-traffic` 中的实时每秒速率和 `/tool/traffic-monitor` 的脚本触发器。

## 管理工具 {#management-tools}

-   **[RoMON](/docs/management-tools/romon/)**：已重写。涵盖启用并选择参与端口（默认通配符条目，仅限物理接口）、使用密钥保护覆盖网络——包括可直接通过 RoMON 本身执行的逐步密钥轮换——发现路由器、RoMON Ping、通过 RoMON 使用 SSH 以及 WinBox 访问。在“技术细节”中说明了 RB5009 交换芯片限制以及 EtherType 和组播 MAC 详情。

## 系统 {#system}

-   **[Precision Time Protocol](/docs/system-information-and-utilities/precision-time-protocol/)**: 已重写。配置（配置文件和端口、按配置文件预设）、VLAN 端口上的 PTP（网桥 VLAN 表要求以及 tagged trunk 替代方案）、IGMP 侦听静态 MDB 条目、使用 `/system/ptp/status` 和 `/system/ptp/monitor` 进行同步监控，以及支持的设备列表。

## 硬件 {#hardware}

-   **[PoE](/docs/hardware/poe-out/)**：由 PoE-Out 页面改写为通用 PoE 指南，涵盖 PoE 输出（PSE）和 PoE 输入（PD）。新增 802.3af/at/bt 功率等级表、如何从设备规格判断其支持哪种无源 PoE、PoE 输入配置与供电要求、双向示例、日志记录与警告，以及故障排查。

## CLI Reference

-   **[`/tool/netwatch`](/docs/cli-reference/tool/netwatch/)**、**[`/tool/profile`](/docs/cli-reference/tool/profile/)**、**[`/tool/romon`](/docs/cli-reference/tool/romon/)**、**[`/tool/traffic-monitor`](/docs/cli-reference/tool/traffic-monitor/)**：参数说明已补全并修正：netwatch 探测默认值（包括简单探测的 60s `interval`）、VRF 和链路本地 `host` 语法，以及已修正的早期检测说明；Profiler 视图；RoMON 端口限制和密钥；traffic-monitor 触发单位。
-   **[`/system/health`](/docs/cli-reference/system/health/)**、**[`/system/ptp`](/docs/cli-reference/system/ptp/)**、**[`/system/resource`](/docs/cli-reference/system/resource/)**、**[`/ip/traffic-flow`](/docs/cli-reference/ip/traffic-flow/)**、**[`/interface`](/docs/cli-reference/interface/)**、**[`/interface/monitor-traffic`](/docs/cli-reference/interface/monitor-traffic/)**：已改版页面的说明：健康读数与风扇设置、PTP 配置文件预设与端口、资源计数器与 IRQ/RPS、Traffic Flow 和 IPFIX 字段，以及接口计数器与速率行。
