---
sidebar_key: "cli-reference/interface/wifi/frequency-scan"
sidebar_position: 12
title: "frequency-scan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/frequency-scan
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wifi/frequency-scan
**类型：** 命令

测量接口各信道的射频状况：每个信道的网络数量、负载、噪声底和信号范围，用于寻找较为空闲的频段。与其他监控命令一样，第一个参数为接口，并接受 `duration` 和 `freeze-frame-interval`（默认 1s）。扫描过程会断开该接口的全部客户端，或将一个 station 与其 AP 断开。请参阅 [WiFi](../wireless.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="R" typ="radar">radar</ArgTableRow>
<ArgTableRow arg="P" typ="primary">该信道已被用作 AP 的主（控制）信道。</ArgTableRow>
<ArgTableRow arg="S" typ="secondary">该信道已被用作 AP 的辅助（扩展）信道。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="rounds" typ="num">命令退出前对扫描频率的遍历次数。</ArgTableRow>
<ArgTableRow arg="save-file" typ="string">用于保存输出内容的文件名。</ArgTableRow>
<ArgTableRow arg="frequency" typ="object" unset="1">要扫描的频率，格式与[信道配置](./channel.md)中的 `frequency` 相同。默认值：所有支持的频率。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="channel" typ="string">被扫描信道的频率（MHz）。</ArgTableRow>
<ArgTableRow arg="networks" typ="num">该信道上发现的 AP 数量。</ArgTableRow>
<ArgTableRow arg="load" typ="num">扫描期间该信道处于忙碌状态的时间百分比。</ArgTableRow>
<ArgTableRow arg="nf" typ="num">信道底噪，单位为 dBm。</ArgTableRow>
<ArgTableRow arg="max-signal" typ="num">信道上 AP 的最强信号（dBm）。</ArgTableRow>
<ArgTableRow arg="min-signal" typ="num">信道上 AP 的最弱信号（dBm）。</ArgTableRow>
<ArgTableRow arg="srp-networks" typ="num"></ArgTableRow>
<ArgTableRow arg="srp-load" typ="num"></ArgTableRow>
</ArgTable>
