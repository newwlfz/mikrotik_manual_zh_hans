---
sidebar_key: "cli-reference/queue/tree"
title: "tree"
source: https://manual.mikrotik.com/docs/cli-reference/queue/tree
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## queue/tree 
**类型：** 目录

队列树：对按数据包标记选择的单向流量进行速率限制，可作用于接口或全局。请参阅[队列树](../../firewall-and-quality-of-service/queues/queue-tree.md)指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">队列已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">队列无效且未在使用中。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">队列的名称。</ArgTableRow>
<ArgTableRow arg="parent" typ="enum (global) { global:0xfffff4 }" mandatory="1">队列附加的位置：接口、`global` 或其他队列树条目。</ArgTableRow>
<ArgTableRow arg="packet-mark" typ="multi { array-id, packet-mark: enum
 }">队列使用的数据包标记。`no-mark` 匹配没有数据包标记的数据包。对于具有子队列的队列，请将其留空。默认值：空。</ArgTableRow>
<ArgTableRow arg="limit-at" typ="num">当同一父队列下的各个队列合计请求的速率超过父队列允许的速率时，该队列获得的速率。请参阅 [HTB](../../firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket.md)。默认值：`0`。该值的单位为比特每秒；可使用后缀 `k` 和 `M`。</ArgTableRow>
<ArgTableRow arg="queue" typ="enum">队列类型。默认值：`default-small`。</ArgTableRow>
<ArgTableRow arg="priority" typ="num">子队列的优先级，从 `1`（最高）到 `8`（最低）。默认值：`8`。</ArgTableRow>
<ArgTableRow arg="max-limit" typ="num">队列允许的最高速率。`0` 表示不限制。默认：`0`。单位为比特每秒，支持后缀 `k` 和 `M`。</ArgTableRow>
<ArgTableRow arg="burst-limit" typ="num">Highest rate that the queue allows while burst is active. See [队列突发](../../firewall-and-quality-of-service/queues/queue-burst.md). Default: `0`. The value is in bits per second; the suffixes `k` and `M` are accepted.</ArgTableRow>
<ArgTableRow arg="burst-threshold" typ="num">允许突发流量的平均速率上限。默认：`0`。单位为比特每秒，支持后缀 `k` 和 `M`。</ArgTableRow>
<ArgTableRow arg="burst-time" typ="time">计算突发流量平均速率的时间。默认：`0s`。</ArgTableRow>
<ArgTableRow arg="bucket-size" typ="num">HTB 令牌桶的大小，以 `max-limit` 的倍数表示。请参阅 [HTB](../../firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket.md)。默认：`0.1`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="bytes" typ="num">通过该队列的字节数。</ArgTableRow>
<ArgTableRow arg="packets" typ="num">通过该队列的数据包数。</ArgTableRow>
<ArgTableRow arg="dropped" typ="num">该队列丢弃的数据包数。</ArgTableRow>
<ArgTableRow arg="rate" typ="num">通过该队列的流量平均速率，单位为 bit/s。</ArgTableRow>
<ArgTableRow arg="packet-rate" typ="num">通过队列的流量平均速率，单位为数据包/秒。</ArgTableRow>
<ArgTableRow arg="queued-packets" typ="num">在队列中等待的数据包数量。</ArgTableRow>
<ArgTableRow arg="queued-bytes" typ="num">在队列中等待的字节数。</ArgTableRow>
<ArgTableRow arg="pcq-queues" typ="num">当队列类型为 PCQ 类型时，PCQ 子流的数量。</ArgTableRow>
</ArgTable>
