---
sidebar_key: "cli-reference/iot/gpio/digital"
sidebar_position: 2
title: "digital"
source: https://manual.mikrotik.com/docs/cli-reference/iot/gpio/digital
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## iot/gpio/digital
**系统能力：** gpio
**软件包：** iot
**类型：** 目录

数字输入和输出引脚。参见 [GPIO](../../../internet-of-things.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该引脚已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="direction" typ="enum (input | output)">`input` 读取引脚上的信号，`output` 驱动该引脚。某些引脚具有固定方向：RouterOS 会拒绝更改，并提示 `direction cannot be changed for this pin`。</ArgTableRow>
<ArgTableRow arg="output" typ="enum (0 | 1) { 0:0, 1:1 }">输出引脚发送的信号，`0` 或 `1`。</ArgTableRow>
<ArgTableRow arg="script" typ="alt { script: string
 }">当引脚的 `input` 或 `output` 值发生变化时要运行的命令，或来自 `/system/script` 的脚本名称。按名称引用的脚本需要 `dont-require-permissions=yes`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">引脚名称。</ArgTableRow>
<ArgTableRow arg="input" typ="enum (0 | 1) { 0:0, 1:1 }">输入引脚接收的信号，`0` 或 `1`。</ArgTableRow>
</ArgTable>
