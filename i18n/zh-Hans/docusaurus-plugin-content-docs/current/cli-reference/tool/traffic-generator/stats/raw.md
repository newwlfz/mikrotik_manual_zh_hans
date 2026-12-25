---
sidebar_key: "cli-reference/tool/traffic-generator/stats/raw"
sidebar_position: 3
title: "raw"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/stats/raw
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## tool/traffic-generator/stats/raw 
**类型：** Directory
已完成或正在运行的测试的原始统计数据，按测量序列、端口和数据流分别列出。请参阅 [Traffic Generator](../../../../diagnostics-monitoring-and-troubleshooting.md) 指南。

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="seq" typ="enum (TOT) { TOT:0xffffffff }">测量序列号，或 TOT 表示总计。</ArgTableRow>
<ArgTableRow arg="port" typ="composite { p: enum (TOT) { TOT:0xffffffff }
, interface: iface_enum
 }">发送/接收端口及其接口，或 TOT。</ArgTableRow>
<ArgTableRow arg="id" typ="enum (TOT) { TOT:0xffffffff }">流 ID，或 TOT 表示跨流的总计。</ArgTableRow>
<ArgTableRow arg="tx-packet" typ="num">传输的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-byte" typ="num">传输的总字节数。</ArgTableRow>
<ArgTableRow arg="tx-rate" typ="num">当前传输速率，单位为 bps。</ArgTableRow>
<ArgTableRow arg="rx-packet" typ="num">接收的总数据包数。</ArgTableRow>
<ArgTableRow arg="rx-byte" typ="num">接收的总字节数。</ArgTableRow>
<ArgTableRow arg="rx-rate" typ="num">当前接收速率，单位为 bps。</ArgTableRow>
<ArgTableRow arg="rx-ooo" typ="num">接收到的乱序数据包。</ArgTableRow>
<ArgTableRow arg="rx-bad-csum" typ="num">接收到的校验和错误的数据包。</ArgTableRow>
<ArgTableRow arg="lost-packet" typ="num">丢失的数据包总数（发送数减去接收数）。</ArgTableRow>
<ArgTableRow arg="lost-byte" typ="num">丢失的总字节数。</ArgTableRow>
<ArgTableRow arg="lost-rate" typ="num">当前丢包率，单位为 bps。</ArgTableRow>
<ArgTableRow arg="lost-ratio" typ="string">丢包占已发送数据包的百分比。</ArgTableRow>
<ArgTableRow arg="lat-min" typ="string">测得的最小延迟。</ArgTableRow>
<ArgTableRow arg="lat-avg" typ="string">平均实测延迟。</ArgTableRow>
<ArgTableRow arg="lat-max" typ="string">最大实测延迟。</ArgTableRow>
<ArgTableRow arg="jitter" typ="string">实测延迟变化（抖动）。</ArgTableRow>
</ArgTable>
