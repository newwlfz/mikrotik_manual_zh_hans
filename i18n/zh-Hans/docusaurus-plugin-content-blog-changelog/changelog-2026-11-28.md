---
title: "文档更新 - 2026 年 11 月 28 日"
date: 2026-11-28T00:00:00.000Z
slug: /changelog-2026-11-28
source: https://manual.mikrotik.com/changelog/changelog-2026-11-28
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:52:29.405Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 28 日"
---

2026 年 11 月 28 日的文档变更摘要。

## 入门 {#getting-started}

-   **[保护你的路由器](/docs/getting-started/securing-your-router/)**：示例现在将 WAN 上的 WinBox 和 SSH 接受规则替换为适用于 IPv4 和 IPv6 的 WireGuard 输入规则，并通过隧道管理路由器。该页面说明这些规则仅为示例，未采用默认配置的路由器完全没有防火墙。该页面在删除 `admin` 之前创建账户，强制要求密码长度和类别，更正了 MAC 访问、SMB `auto`、`www-ssl`、`strong-crypto` 和 TLS 服务的说明文本，建议使用 DoH 上游并关闭磁盘和媒体的自动共享。[暴力破解防护](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention/)、[Cloud](/docs/network-management/cloud/) 和 [Services](/docs/system-information-and-utilities/services/) 页面也采用了相同的更正。

## 高可用性解决方案 {#high-availability-solutions}

-   **[故障转移](/docs/high-availability-solutions/load-balancing/failover-wan-backup/)**：打印输出现在使用本文自身的 ISP1 和 ISP2 示例中的地址和接口，而不是其他测试网络。双主机部分为每条链路添加第二台主机并替换默认路由，因此两条 distance 1 路由组成一个 ECMP 条目。切换时间为实测值：三次检查失败，间隔 10 秒，约 20 秒。
-   **[负载均衡](/docs/high-availability-solutions/load-balancing/)、[PCC](/docs/high-availability-solutions/load-balancing/per-connection-classifier/)**：绑定仅在 `balance-rr` 模式下实现逐数据包分发，其他所有模式都会将连接保持在同一条链路上。在 PCC 中，端口字段来自传输层头部，且仅对 TCP、UDP、UDPLITE、SCTP 和 DCCP 计算哈希，种子在每次加载时都会变化。

## 开发者指南 {#developer-guides}

-   **[Scripting](/docs/developer-guides/scripting/)**：修正了类型说明。`nil` 是无数据值的类型，而未赋值的变量报告 `nothing`，与设备行为一致。`transform` 接受 `rot13`，带空格的名称为无效名称。`:pick` 在未指定结束索引时返回单个元素或单个字符。未声明的变量会导致语法错误，包含连字符的变量名会导致解析错误，除非用双引号括起来。
