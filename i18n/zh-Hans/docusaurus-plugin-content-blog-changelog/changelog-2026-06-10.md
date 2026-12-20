---
title: "文档更新 - 2026 年 6 月 10 日"
date: 2026-06-10T00:00:00.000Z
slug: /changelog-2026-06-10
source: https://manual.mikrotik.com/changelog/changelog-2026-06-10
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 6 月 10 日"
---

2026 年 6 月 10 日文档变更摘要。

## 硬件 {#hardware}

-   **[硬件指南](/docs/hardware/)**：在 73 个硬件页面上补充了 MikroTik 官方产品简短描述，内容来自公共 products API 并按产品代码匹配。在描述中添加了指向对应 mikrotik.com 产品页面的链接。
-   **[硬件指南](/docs/hardware/)**：为多型号产品页面添加了 covers-box 和 photo-row 布局，并为每个型号提供产品代码链接。统一了 18 个多产品页面中“本文涵盖”开头的提示框。
-   **[硬件指南](/docs/hardware/)**：为步骤照片序列添加了并排可点击缩略图库——章节内的连续图片现在渲染为小缩略图，并支持灯箱缩放。
-   **[硬件指南](/docs/hardware/)**：大规模清理布局：修复主图，规范章节标题层级，将误作标题的零散句子段落降级，移除 Confluence 遗留标记（裸星号、宏垃圾、损坏的目录），并为未加围栏的代码块重新添加围栏。移除了已迁至物联网章节的过时 KNOT 子页面。
-   重新从 Confluence 导入了 TG-LR 硬件页面，并修复了导出器问题。
-   **[硬件指南](/docs/hardware/)**：使用来自 products API 的 MikroTik 官方产品照片（WebP）替换了另外约 80 个页面的主图，包括统一所有指南页面中的 LtAP 和 LtAP mini 图像。
-   **[硬件指南](/docs/hardware/)**：为另外 70 个页面添加了缺失的 mikrotik.com 产品页面链接，并将 wAP ax LTE7 kit 页面移入 LTE 产品类别。
-   **[硬件指南](/docs/hardware/)**：第二轮 Confluence 清理：移除 120 个页面上的外部链接图标残留，修复 83 个页面上破坏项目符号列表的孤立标题文本，移除不间断空格和 WinBox URL 残留，修复合规表中拼接的 URL、损坏的产品代码以及特定语言帮助 URL 末尾的 `+`，并修复 hAP ax lite LTE6 和 hAP lite TC 页面结构。
-   **[硬件指南](/docs/hardware/)**：将所有 46 个失效的 wiki.mikrotik.com 链接替换为内部手册页面（SFP/有线接口兼容性、LED、GPS、W60G、LTE/5G、LoRa、串行控制台、S+RJ10 指南）或 help.mikrotik.com 上的当前 SwOS 手册。全站链接检查还修复了其他章节中已移动或失效的外部链接（ZeroTier、内核 NAPI、RFC 8092、Vultr、ThingsBoard、wi-fi.org），并取消了从未作为网页存在的占位主机名的链接。

## 物联网 {#internet-of-things}

-   **[Modbus](/docs/internet-of-things/modbus/)**：移除页面 slug（此前错误地指向特定硬件路径）。新增 KNOT 兼容性警告，列出支持 RS-485 端口的型号。修复属性表格式，并重新组织降级/取消章节。
-   **[Bluetooth](/docs/internet-of-things/bluetooth/)**：修复 BLE 标签电子邮件通知指南中的失效链接和图片引用，添加指向 MikroTik 标签广播格式页面以及 iOS/Android beacon manager 指南的链接，并将旧版 `<note>` HTML 替换为正确的 Docusaurus `:::info` 提示块。
-   **[Bluetooth](/docs/internet-of-things/bluetooth/)**：完成并修复 beacon manager 指南（索引、Android、iOS）。移除 IoT Bluetooth 页面中自定义的 `/slug` frontmatter 覆盖，使 URL 结构与文件系统布局一致。
-   **[GPIO](/docs/internet-of-things/gpio/)**：修复脉冲输入指南中的失效图片引用。
-   **[Lora](/docs/internet-of-things/lora/)**：将“设置”章节重命名为“用户指南”，并将 TG-LR 设备文档移入其中，作为 [TG-LR 设置指南](/hardware/tg-lr-setup-guide/)，同时恢复警告提示块和文档风格元数据。
-   **[Bluetooth](/docs/internet-of-things/bluetooth/)**：完成并修复 BLE 标签通知和遥测指南（MQTT 和 Azure、HTTPS POST 和 Azure、MQTT/HTTPS 和 AWS、IFTTT 应用通知、ThingsBoard 温度读数）：将失效的“点击此链接”引用恢复为有效的 Microsoft Learn 和供应商链接，更新截图，并补充缺失的配置步骤。

## CLI Reference

-   **[IP Settings](/docs/cli-reference/ip/settings/)**：为 `ipv4-high-fragment-thresh` 参数（分片重组队列的内存上限，并说明按 RAM 大小设置的默认值）和 `ipv4-fragment-time` 参数（分片生存时间，单位为秒）添加描述。

## 入门 {#getting-started}

-   **[Packages](/docs/getting-started/installation-and-upgrade/packages/)**：将 `wifi-qcom-be` 的架构支持列表从 `arm, arm64` 更正为仅 `arm64`，与实际 WiFi-7 802.11be 驱动要求保持一致。
