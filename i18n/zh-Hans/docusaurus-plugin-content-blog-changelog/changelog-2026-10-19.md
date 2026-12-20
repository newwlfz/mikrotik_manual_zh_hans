---
title: "文档更新 - 2026 年 10 月 19 日"
date: 2026-10-19T00:00:00.000Z
slug: /changelog-2026-10-19
source: https://manual.mikrotik.com/changelog/changelog-2026-10-19
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:51:29.089Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 19 日"
---

2026 年 10 月 19 日完成的文档变更摘要。

## CLI Reference

-   **[CLI 参考版本比较](/docs/cli-reference/compare-versions/)**：新增页面，在顶部导航中链接为“CLI 比较”。选择两个 RouterOS 版本，查看它们的 CLI 参考之间新增或移除了哪些命令和参数。
-   **[CLI 参考](/docs/cli-reference/#standard-list-entry-properties)**：**索引**说明了每个列表菜单共有的内容，这些内容不会在各菜单页面上重复：`comment`、`disabled`（包含 `enable` 和 `disable` 命令）、`copy-from` 和 `place-before` 属性，以及 `detail` 和 `as-value` 打印修饰符。参数类型列表新增了 `script`：`/system script` 条目的名称或内联脚本源代码。`script` 也已添加到 7.25 和 7.24 参考中。
-   **[7.24 CLI 参考](https://manual.mikrotik.com/docs/7.24/cli-reference/)**：已根据 RouterOS 7.24.5 控制台数据重新生成，与 7.25 和 7.26 参考一样，每条命令对应一个页面：约 900 个新页面替换了 84 个合并菜单页面。BGP 和 VPLS 描述中的失效锚点已修复。

## 硬件 {#hardware}

-   **[CCR1016-12G](/hardware/ccr1016-12g/)**、**[CCR2004-16G-2S+](/hardware/ccr2004-16g-2s-plus/)**、**[CCR2216-1G-12XS-2XQ](/hardware/ccr2216-1g-12xs-2xq/)** 以及另外 11 个 CCR 页面：已按硬件页面模板调整：标题链接至产品页面并附简短说明，安全警告以列表形式呈现，重置按钮说明已重写，并在仍有旧版“First use”章节的页面中以 Quickstart 章节替代该章节。
-   **[Cube 60G ac](/hardware/cube-60g-ac/)**、**[LHG Lite60](/hardware/lhg-lite60/)**、**[wAP 60G series](/hardware/wap-60g-series/)** 以及另外 5 个 60 GHz 页面：标题链接至产品页面，并修复了标题与上一行连在一起、RF 暴露警告中缺少空格以及产品图片位置错误的问题。
