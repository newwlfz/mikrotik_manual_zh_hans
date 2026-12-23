---
sidebar_key: "cli-reference/lcd/pin"
sidebar_position: 3
title: "pin"
source: https://manual.mikrotik.com/docs/cli-reference/lcd/pin
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## lcd/pin 
**条件：** !smips
**系统能力：** lcd
**类型：** 设置目录

用于保护可更改路由器的 LCD 菜单的 PIN。参见 [LCD 触摸屏](../../hardware/lcd-touchscreen.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="pin-number" typ="string">LCD 在重启路由器、重置配置或添加地址前要求输入的 PIN。必须为四位数字。默认值：1234。</ArgTableRow>
<ArgTableRow arg="hide-pin-number" typ="bool">LCD 是否使用星号隐藏输入的 PIN 数字。默认值：否。</ArgTableRow>
</ArgTable>
