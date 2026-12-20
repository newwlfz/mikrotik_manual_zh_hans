---
title: "文档更新 - 2026 年 7 月 7 日"
date: 2026-07-07T00:00:00.000Z
slug: /changelog-2026-07-07
source: https://manual.mikrotik.com/changelog/changelog-2026-07-07
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 7 月 7 日"
---

2026 年 7 月 7 日文档变更摘要。

## 入门 {#getting-started}

-   **[默认配置密码](/docs/getting-started/configuration-management/default-configuration-passwords/)**：新页面，说明在哪里找到设备唯一的出厂默认密码（序列号标签、包装、快速指南、部分室内无线设备的产品信息隔间），以及无法找到时的处理方法。
-   **[RouterOS 配置重置](/docs/getting-started/configuration-management/routeros-configuration-reset/)**：补充了从知识库中抢救出的内容。
-   **[升级服务器](/docs/getting-started/installation-and-upgrade/upgrade/#standard-upgrade)** 和 **[AWS 上的 CHR](/docs/getting-started/installation-and-upgrade/install/chr-installation/aws/)**：新增页面。

## 诊断与监控 {#diagnostics--monitoring}

-   **[降级 RouterOS](/docs/diagnostics-monitoring-and-troubleshooting/downgrading-routeros/)**：新页面，介绍 `factory-software` 下限、降级前检查清单（二进制备份加导出），以及使用 `/system/package/downgrade` 的分步降级步骤。

## 硬件 {#hardware}

-   **[申请 RMA 前先尝试](/docs/hardware/try-before-rma/)**：从知识库抢救内容新增的页面。

## 无线 {#wireless}

-   **[WiFi](/docs/wireless/wifi/)**：新增“Network”章节，说明 `/interface/wifi/network` 菜单。该菜单将 SSID、安全、datapath 和 radio 设置整合为一个配置实体，应用于与其 `labels` 匹配的接口，并提供包括多链路操作（MLO）在内的配置示例。

## Site-wide

-   **属性表**：修复了 Confluence→Docusaurus 迁移过程中被合并为单个表格单元格（显示为原始 ` ```ros<br/> ` 文本）的围栏代码块，共涉及 11 个页面，包括 Disks、Scripting、Log、LTE/5G、NTP、L2TP、PPPoE 和 WiFi interworking。这些代码块现在以行内代码形式呈现。
