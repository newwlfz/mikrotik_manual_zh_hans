---
sidebar_key: "cli-reference/queue/simple"
title: "simple"
source: https://manual.mikrotik.com/docs/cli-reference/queue/simple
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## queue/simple 
**类型：** 目录

简单队列：对目标地址、网络或接口的上传和下载进行速率限制。请参阅[简单队列](../../firewall-and-quality-of-service/queues/simple-queue.md)指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">队列已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="invalid">队列未在使用中，例如超出其 `time` 范围或队列类型不存在时。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该队列由其他 RouterOS 服务创建，而非用户创建。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">队列名称。</ArgTableRow>
<ArgTableRow arg="target" typ="object { target: alt { target-interface: iface_enum
, target-address: alt { ip-address: ipPrefix
, ipv6-address: ip6Prefix
 }
 }
 }" mandatory="1">队列限制其流量的地址、网络或接口。上传是目标发送的流量，下载是目标接收的流量。简单队列必须按源或按目的匹配数据包：如果连接的两端都位于目标内，则其所有数据包都计为下载。</ArgTableRow>
<ArgTableRow arg="dst" typ="alt { ip-address: ipPrefix
, ipv6-address: ip6Prefix
, interface: iface_enum
 }">目的地址、网络或接口。该队列仅处理目标与此目的之间的流量。</ArgTableRow>
<ArgTableRow arg="parent" typ="enum (none) { none:0 }">父简单队列，或 `none`。子队列共享其父队列的速率。默认：`none`。</ArgTableRow>
<ArgTableRow arg="packet-marks" typ="multi { array-id, packet-mark: enum
 }">该队列采用的数据包标记。留空表示队列不检查数据包标记。默认：留空。</ArgTableRow>
<ArgTableRow arg="priority" typ="composite { upload-priority: num [1 .. 8]
, download-priority: num [1 .. 8]
 }">子队列的上传和下载优先级，从 `1`（最高）到 `8`（最低）。默认值：`8/8`。</ArgTableRow>
<ArgTableRow arg="queue" typ="composite { upload-queue: enum
, download-queue: enum
 }">上传和下载的队列类型。默认值：`default-small/default-small`。</ArgTableRow>
<ArgTableRow arg="limit-at" typ="composite { upload-limit-at: num
, download-limit-at: num
 }">当同一父队列下的各队列合计请求量超过父队列允许的值时，该队列获得的速率。请参阅 [HTB](../../firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket.md)。默认值：`0`。该值以比特每秒为单位；支持后缀 `k` 和 `M`。</ArgTableRow>
<ArgTableRow arg="max-limit" typ="composite { upload-max-limit: num
, download-max-limit: num
 }">队列允许的最高速率。`0` 表示无限制。默认值：`0`。该值以比特每秒为单位；支持后缀 `k` 和 `M`。</ArgTableRow>
<ArgTableRow arg="burst-limit" typ="composite { upload-burst-limit: num
, download-burst-limit: num
 }">Highest rate that the queue allows while burst is active. See [队列突发](../../firewall-and-quality-of-service/queues/queue-burst.md). Default: `0`. The value is in bits per second; the suffixes `k` and `M` are accepted.</ArgTableRow>
<ArgTableRow arg="burst-threshold" typ="composite { upload-threshold: num
, download-threshold: num
 }">允许突发流量的平均速率上限。默认值：`0`。该值以比特每秒为单位；接受后缀 `k` 和 `M`。</ArgTableRow>
<ArgTableRow arg="burst-time" typ="composite { upload-burst-time: time
, download-burst-time: time
 }">计算突发流量平均速率的时间范围。默认值：`0s`。</ArgTableRow>
<ArgTableRow arg="bucket-size" typ="composite { upload-bucket-size: num [ .. 10000]
, download-bucket-size: num [ .. 10000]
 }">HTB 令牌桶大小，为 `max-limit` 的倍数。请参阅 [HTB](../../firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket.md)。默认值：`0.1`。</ArgTableRow>
<ArgTableRow arg="total-priority" typ="num">上传和下载合计限制的优先级。默认值：未设置。</ArgTableRow>
<ArgTableRow arg="total-queue" typ="enum">上传和下载合计的队列类型。默认：未设置。</ArgTableRow>
<ArgTableRow arg="total-limit-at" typ="num">`limit-at` 用于上传和下载合计。默认：未设置。</ArgTableRow>
<ArgTableRow arg="total-max-limit" typ="num">上传和下载合计的最高速率。默认：未设置。</ArgTableRow>
<ArgTableRow arg="total-burst-limit" typ="num">`burst-limit` 用于上传和下载合计。默认：未设置。</ArgTableRow>
<ArgTableRow arg="total-burst-threshold" typ="num">`burst-threshold` 同时适用于上传和下载。默认：未设置。</ArgTableRow>
<ArgTableRow arg="total-burst-time" typ="time">`burst-time` 同时适用于上传和下载。默认：未设置。</ArgTableRow>
<ArgTableRow arg="total-bucket-size" typ="num">`bucket-size` 同时适用于上传和下载。默认：未设置。</ArgTableRow>
<ArgTableRow arg="time" typ="super { !
, start: time
, [end] -time
, [day] ,ubit (sun, mon, tue, wed, thu, fri, sat)
 }">队列处于活动状态的时间范围和星期。在该时间之外，队列带有 `I` 标志且不限制任何流量。默认：未设置，始终活动。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="bytes" typ="composite { upload: num
, download: num
 }">通过队列的字节数。</ArgTableRow>
<ArgTableRow arg="total-bytes" typ="num">按上传和下载合计限制统计的字节数。</ArgTableRow>
<ArgTableRow arg="packets" typ="composite { upload: num
, download: num
 }">通过队列的数据包数。</ArgTableRow>
<ArgTableRow arg="total-packets" typ="num">按上传和下载合计限制统计的数据包数。</ArgTableRow>
<ArgTableRow arg="dropped" typ="composite { upload: num
, download: num
 }">队列丢弃的数据包数量。</ArgTableRow>
<ArgTableRow arg="total-dropped" typ="num">因上传和下载合计限制而丢弃的数据包数量。</ArgTableRow>
<ArgTableRow arg="rate" typ="composite { upload: num
, download: num
 }">通过队列的流量平均速率（上传和下载），单位为 bit/s。</ArgTableRow>
<ArgTableRow arg="total-rate" typ="num">按上传和下载合计限制计算的平均速率，单位为 bit/s。</ArgTableRow>
<ArgTableRow arg="packet-rate" typ="composite { upload: num
, download: num
 }">通过队列的流量平均速率，单位为每秒数据包数。</ArgTableRow>
<ArgTableRow arg="total-packet-rate" typ="num">按上传和下载合计限制计算的平均速率，单位为每秒数据包数。</ArgTableRow>
<ArgTableRow arg="queued-packets" typ="composite { upload: num
, download: num
 }">在队列中等待的数据包数量。</ArgTableRow>
<ArgTableRow arg="total-queued-packets" typ="num">在上传和下载合计的队列中等待的数据包数量。</ArgTableRow>
<ArgTableRow arg="queued-bytes" typ="composite { upload: num
, download: num
 }">队列中等待的字节数。</ArgTableRow>
<ArgTableRow arg="total-queued-bytes" typ="num">上传和下载合计在队列中等待的字节数。</ArgTableRow>
<ArgTableRow arg="pcq-queues" typ="composite { upload: num
, download: num
 }">当队列类型为 PCQ 类型时，PCQ 子流的数量。</ArgTableRow>
<ArgTableRow arg="total-pcq-queues" typ="num">上传和下载合计的队列 PCQ 子流数量。</ArgTableRow>
</ArgTable>
