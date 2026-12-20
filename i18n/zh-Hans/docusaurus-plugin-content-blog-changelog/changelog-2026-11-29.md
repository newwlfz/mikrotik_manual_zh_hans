---
title: "文档更新 - 2026 年 11 月 29 日"
date: 2026-11-29T00:00:00.000Z
slug: /changelog-2026-11-29
source: https://manual.mikrotik.com/changelog/changelog-2026-11-29
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:52:29.405Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 29 日"
---

2026年11月29日所做文档更改的摘要。

## 诊断和监控 {#diagnostics--monitoring}

-   **[IP scan](/docs/diagnostics-monitoring-and-troubleshooting/ip-scan/), [Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch/), [Flood ping](/docs/diagnostics-monitoring-and-troubleshooting/flood-ping/), [Health](/docs/diagnostics-monitoring-and-troubleshooting/health/), [Log](/docs/diagnostics-monitoring-and-troubleshooting/log/)**: 已更正与设备实际情况不符的说法。接口模式下的 IP scan 会取首个数据包的 `/24` 并进行扫描，因此并非被动。Netwatch simple 探测的默认间隔也为 10 秒。Flood Ping 将 `interval` 报告为显示刷新，其大小下限为 38。Ping 的 `dscp` 仅适用于 IPv4。流量生成器没有快速路径，因此其数据包永远不会到达嗅探器。CPU 负载和 Profiler 的 `cpu=total` 会对各核心取平均值，而不是求和。日志主题和 `monitor-traffic` 行也已更正。
-   **[SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp/), [Downgrading](/docs/diagnostics-monitoring-and-troubleshooting/downgrading-routeros/), [NetFlow analysis](/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow/netflow-analysis-with-elasticsearch/)**: SNMP run OID 中的脚本索引是脚本的内部 ID，community 列表包括 `AES256` 和 `start-trap`。设备模式的 `allowed-versions` 列表是 `minimum-version` 之外的第二个限制。NetFlow 版本 1 确实携带协议和 ToS，但缺少 AS 号和子网掩码长度。
