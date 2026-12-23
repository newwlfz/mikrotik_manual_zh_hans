---
sidebar_key: "cli-reference/lcd/show"
sidebar_position: 6
title: "show"
source: https://manual.mikrotik.com/docs/cli-reference/lcd/show
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## lcd/show
**条件：** !smips
**系统能力：** lcd
**类型：** 命令

将 LCD 切换到指定的屏幕。当 LCD 在 `/lcd` 中被禁用时，操作会失败并提示 `lcd is disabled`。请参阅 [LCD 触摸屏](../../hardware/lcd-touchscreen.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="screen" typ="enum (main-menu | interfaces | stats | stat-slideshow | informative-slideshow | log | stats-all | wireless-info)">
要显示的屏幕：
- `main-menu` - 主菜单。
- `interfaces` - 接口列表。
- `stats` - 通过 `/lcd/interface/display` 选中的接口的图表。
- `stat-slideshow` - 接口图表轮播，逐个显示各接口。
- `informative-slideshow` - 在 `/lcd/screen` 中启用的幻灯片。
- `log` - 日志屏幕。
- `stats-all` - 在 `/lcd/interface/pages` 中配置的页面的柱状图。
- `wireless-info` - 无线信息屏幕。
</ArgTableRow>
</ArgTable>
