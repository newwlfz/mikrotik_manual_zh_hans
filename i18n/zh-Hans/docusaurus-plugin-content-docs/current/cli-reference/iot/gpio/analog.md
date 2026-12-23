---
sidebar_key: "cli-reference/iot/gpio/analog"
sidebar_position: 1
title: "analog"
source: https://manual.mikrotik.com/docs/cli-reference/iot/gpio/analog
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/gpio/analog
**系统能力：** gpio
**软件包：** iot
**类型：** 目录

模拟输入引脚及其测量电压。请参阅 [GPIO](../../../internet-of-things.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="offset" typ="num">以毫伏为单位的值，叠加到测量电压上，用于补偿导线上的电压降。可为负值。默认值：0mV。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">引脚名称。</ArgTableRow>
<ArgTableRow arg="value" typ="num">引脚上的测量电压加上 `offset`，以毫伏为单位。</ArgTableRow>
</ArgTable>
