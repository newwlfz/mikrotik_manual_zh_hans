---
sidebar_key: "cli-reference/interface/wifi/frequency-scan"
sidebar_position: 12
title: "frequency-scan"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/frequency-scan
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T02:49:18.593Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/wifi/frequency-scan
**类型：** 命令

测量接口各信道的射频状况：每个信道的网络数量、负载、噪声底和信号范围，用于寻找较为空闲的频段。与其他监控命令一样，第一个参数为接口，并接受 `duration` 和 `freeze-frame-interval`（默认 1s）。扫描过程会断开该接口的全部客户端，或将一个 station 与其 AP 断开。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="R" typ="radar">radar</ArgTableRow>
<ArgTableRow arg="P" typ="primary">The channel is in use as the primary (control) channel of an AP.</ArgTableRow>
<ArgTableRow arg="S" typ="secondary">The channel is in use as a secondary (extension) channel of an AP.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="rounds" typ="num">Number of passes over the scanned frequencies before the command exits.</ArgTableRow>
<ArgTableRow arg="save-file" typ="string">Name of a file to save the output to.</ArgTableRow>
<ArgTableRow arg="frequency" typ="object" unset="1">Frequencies to scan, in the same format as `frequency` of the [channel profile](/docs/cli-reference/interface/wifi/channel). Default: all supported frequencies.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="channel" typ="string">Frequency (MHz) of the scanned channel.</ArgTableRow>
<ArgTableRow arg="networks" typ="num">Number of APs found on the channel.</ArgTableRow>
<ArgTableRow arg="load" typ="num">Percentage of time the channel was busy during the scan.</ArgTableRow>
<ArgTableRow arg="nf" typ="num">Noise floor of the channel in dBm.</ArgTableRow>
<ArgTableRow arg="max-signal" typ="num">Strongest signal (dBm) of the APs on the channel.</ArgTableRow>
<ArgTableRow arg="min-signal" typ="num">Weakest signal (dBm) of the APs on the channel.</ArgTableRow>
<ArgTableRow arg="srp-networks" typ="num"></ArgTableRow>
<ArgTableRow arg="srp-load" typ="num"></ArgTableRow>
</ArgTable>
