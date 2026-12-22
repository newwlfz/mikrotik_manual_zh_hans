---
sidebar_key: "cli-reference/tool/traffic-generator/stats/port"
sidebar_position: 2
title: "port"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/stats/port
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## tool/traffic-generator/stats/port 
**类型：** Directory
已完成或正在运行的测试的统计信息，按发送/接收端口排序。请参阅 [Traffic Generator](../../../../diagnostics-monitoring-and-troubleshooting.md) 指南。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="seq" typ="enum (TOT) { TOT:0xffffffff }">测量序列号，或使用 TOT 表示总计。</ArgTableRow>
<ArgTableRow arg="port" typ="composite { p: enum (TOT) { TOT:0xffffffff }
, interface: iface_enum
 }">发送/接收端口及其接口，或 TOT。</ArgTableRow>
<ArgTableRow arg="rx-unk-packet" typ="num">收到的、不属于任何已知流的数据包（不匹配数据包模板）。</ArgTableRow>
<ArgTableRow arg="rx-unk-byte" typ="num">收到的、不属于任何已知流的字节数。</ArgTableRow>
<ArgTableRow arg="rx-unk-rate" typ="num">未知数据包的当前接收速率，单位为 bps。</ArgTableRow>
<ArgTableRow arg="tx-packet" typ="num">已发送数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-byte" typ="num">已发送字节总数。</ArgTableRow>
<ArgTableRow arg="tx-rate" typ="num">当前发送速率，单位为 bps。</ArgTableRow>
<ArgTableRow arg="rx-packet" typ="num">接收的数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-byte" typ="num">接收的字节总数。</ArgTableRow>
<ArgTableRow arg="rx-rate" typ="num">当前接收速率，单位为 bps。</ArgTableRow>
<ArgTableRow arg="rx-ooo" typ="num">接收到的乱序数据包。</ArgTableRow>
<ArgTableRow arg="rx-bad-csum" typ="num">接收到校验和错误的数据包。</ArgTableRow>
<ArgTableRow arg="lost-packet" typ="num">丢失数据包总数（已发送减去已接收）。</ArgTableRow>
<ArgTableRow arg="lost-byte" typ="num">丢失字节总数。</ArgTableRow>
<ArgTableRow arg="lost-rate" typ="num">当前丢失速率，单位为 bps。</ArgTableRow>
<ArgTableRow arg="lost-ratio" typ="string">以已发送数据包百分比表示的丢失率。</ArgTableRow>
<ArgTableRow arg="lat-min" typ="string">测得的最小延迟。</ArgTableRow>
<ArgTableRow arg="lat-avg" typ="string">测得的平均延迟。</ArgTableRow>
<ArgTableRow arg="lat-max" typ="string">测得的最大延迟。</ArgTableRow>
<ArgTableRow arg="jitter" typ="string">测量到的延迟变化（抖动）。</ArgTableRow>
</ArgTable>
