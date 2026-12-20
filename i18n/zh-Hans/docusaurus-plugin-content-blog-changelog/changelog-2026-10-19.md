---
title: "Documentation updates - October 19, 2026"
date: 2026-10-19T00:00:00.000Z
slug: /changelog-2026-10-19
source: https://manual.mikrotik.com/changelog/changelog-2026-10-19
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 10 月 19 日完成的文档变更摘要。

## CLI Reference

-   **[CLI 参考版本比较](/docs/cli-reference/compare-versions/)**：新增页面，在顶部导航中链接为“CLI 比较”。选择两个 RouterOS 版本，查看它们的 CLI 参考之间新增或移除了哪些命令和参数。
-   **[CLI 参考](/docs/cli-reference/#standard-list-entry-properties)**：**索引**说明了每个列表菜单共有的内容，这些内容不会在各菜单页面上重复：`comment`、`disabled`（包含 `enable` 和 `disable` 命令）、`copy-from` 和 `place-before` 属性，以及 `detail` 和 `as-value` 打印修饰符。参数类型列表新增了 `script`：`/system script` 条目的名称或内联脚本源代码。`script` 也已添加到 7.25 和 7.24 参考中。
-   **[7.24 CLI 参考](https://manual.mikrotik.com/docs/7.24/cli-reference/)**：已根据 RouterOS 7.24.5 控制台数据重新生成，与 7.25 和 7.26 参考一样，每条命令对应一个页面：约 900 个新页面替换了 84 个合并菜单页面。BGP 和 VPLS 描述中的失效锚点已修复。

## 硬件 {#hardware}

-   **[CCR1016-12G](/hardware/ccr1016-12g/)**, **[CCR2004-16G-2S+](/hardware/ccr2004-16g-2s-plus/)**, **[CCR2216-1G-12XS-2XQ](/hardware/ccr2216-1g-12xs-2xq/)** and 11 other CCR pages: Aligned with the hardware page template: a heading linked to the product page with a short description, the safety warnings as a list, rewritten reset button instructions, and a Quickstart section in place of the older "First use" section where a page still had one.
-   **[Cube 60G ac](/hardware/cube-60g-ac/)**, **[LHG Lite60](/hardware/lhg-lite60/)**, **[wAP 60G series](/hardware/wap-60g-series/)** and 5 other 60 GHz pages: Headings link to the product pages, and formatting fixes for headings run into the previous line, a missing space in the RF exposure warning, and misplaced product images.
