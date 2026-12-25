---
sidebar_key: "cli-reference/tool/traffic-generator/start"
sidebar_position: 7
title: "start"
source: https://manual.mikrotik.com/docs/cli-reference/tool/traffic-generator/start
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## tool/traffic-generator/start 
**类型：** 命令
在后台启动流量生成器。所有参数都会覆盖 stream 和 packet template 中配置的值（与 quick command 中相同）。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="test-id" typ="num">测试会话 ID（参见 traffic-generator 的通用菜单）。</ArgTableRow>
<ArgTableRow arg="measure-out-of-order" typ="bool">本次测试是否对接收到的乱序数据包进行测量和报告。</ArgTableRow>
<ArgTableRow arg="cpu-core" typ="multi { array-id, array-id, cpu-core: range [0 .. 255]
 }">在多核测试中，流所绑定到的 CPU 核心或核心范围（0-255）。</ArgTableRow>
<ArgTableRow arg="stream" typ="multi { stream: enum
 }">要启动的流的名称。</ArgTableRow>
<ArgTableRow arg="port" typ="multi { port: enum
 }">开始发送的端口。</ArgTableRow>
<ArgTableRow arg="interface" typ="multi { port: iface_enum
 }">开始发送的接口；每个接口隐含一个端口。</ArgTableRow>
<ArgTableRow arg="id" typ="multi { id: num [0 .. 255]
 }">要启动的流 ID。</ArgTableRow>
<ArgTableRow arg="packet-size" typ="multi { array-id, array-id, packet-size: range [1 .. 65535]
 }">覆盖生成的数据包大小（字节）；使用范围将生成随机大小。</ArgTableRow>
<ArgTableRow arg="pps" typ="multi { pps: num
 }">覆盖每秒数据包数速率。</ArgTableRow>
<ArgTableRow arg="mbps" typ="multi { mbps: num
 }">覆盖每秒兆比特速率。</ArgTableRow>
<ArgTableRow arg="tx-template" typ="multi { tx-template: enum
 }">覆盖用作数据包内容来源的数据包模板（最多 16 个）。</ArgTableRow>
<ArgTableRow arg="packet-count" typ="multi { packet-count: num
 }">覆盖要发送的数据包数量。</ArgTableRow>
</ArgTable>
