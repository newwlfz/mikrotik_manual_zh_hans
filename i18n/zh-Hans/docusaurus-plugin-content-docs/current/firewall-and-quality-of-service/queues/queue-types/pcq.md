---
sidebar_key: "firewall-and-quality-of-service/queues/queue-types/pcq"
sidebar_position: 3
title: "PCQ"
description: "Per Connection Queue (PCQ) 是一种 RouterOS 队列类型，可为每个地址或端口分配独立的队列和速率限制。本页介绍如何在设备之间平均分配速率，以及如何限制整个网络而非单个地址。"
tags:
  - 'pcq'
  - 'queues'
  - 'queue-types'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-types/pcq
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Per Connection Queue (PCQ) 将流量划分为多个子流，并为每个子流分配独立的 FIFO 队列。一个 PCQ 类型的队列即可替代为每台设备单独配置的队列。

PCQ 的工作方式由两个属性决定：

- `pcq-classifier` 决定子流的划分依据：`src-address`、`dst-address`、`src-port`、`dst-port` 或其组合。使用 `src-address` 时，每台发送设备为一个子流；使用 `dst-address` 时，每台接收设备为一个子流。
- `pcq-rate` 是每个子流的速率限制。当 `pcq-rate=0` 时，各子流没有各自的限制，每个活动子流发送相同数量的数据包。

![PCQ operation: a classifier groups the incoming packets into the FIFO queues 1 to n, each with the size of the PCQ limit, and one total FIFO queue with the size of the PCQ total limit sends them out.](/img/9063cae055390196.webp)

对于 LAN 流量，上传使用 `src-address`，下载使用 `dst-address`。即使路由器通过 NAT 转换了设备地址，PCQ 仍按该设备的地址进行分类。

默认队列类型 `pcq-upload-default` 和 `pcq-download-default` 使用这两个分类器，并设置 `pcq-rate=0`。

## 在设备之间平均分配速率 {#share-a-rate-equally-between-devices}

此示例将 LAN 的上传限制为 20 Mbps，下载限制为 100 Mbps。同时活动的设备共享该速率。只有一台设备活动时，该设备获得全部速率。

PCQ 按数据包而不是按字节分配：每台活动设备发送相同数量的数据包。发送相同大小数据包的设备获得相同的速率。发送较大数据包的设备会获得更大份额的速率。

简单队列不会限制经过 FastTrack 的连接，而默认配置中包含一条针对已建立连接的 FastTrack 规则。示例的前两行用于禁用该规则。如要通过其他方式让流量脱离 FastTrack，请参阅[简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)。

```ros
/ip/firewall/filter
disable [find action=fasttrack-connection]
/queue/simple
add name=lan target=192.168.88.0/24 max-limit=20M/100M \
    queue=pcq-upload-default/pcq-download-default
```

检查队列。`pcq-queues` 显示上传和下载的子流数量。在此输出中，有三个设备处于活动状态：

```ros
/queue/simple/print stats where name=lan
0  name="lan" target=192.168.88.0/24 rate=650.0kbps/626.0kbps total-rate=0bps
   packet-rate=81/78 total-packet-rate=0 queued-bytes=0/0 total-queued-bytes=0
   queued-packets=0/0 total-queued-packets=0 bytes=611000/611000 total-bytes=0
   packets=611/611 total-packets=0 dropped=0/0 total-dropped=0 pcq-queues=3/3
```

## 将每个设备限制为固定速率 {#limit-each-device-to-a-fixed-rate}

设置 `pcq-rate`，为每个设备分配单独的速率限制。包含简单队列和队列树的完整配置请参阅 [PCQ 示例](/docs/firewall-and-quality-of-service/queues/pcq-example)。

## 按网络而非地址限制 {#limit-networks-instead-of-addresses}

地址掩码将整个网络划分为一个子流。`pcq-src-address-mask` 和 `pcq-dst-address-mask` 用于 IPv4。`pcq-src-address6-mask` 和 `pcq-dst-address6-mask` 用于 IPv6。默认掩码为 32 和 128：每个地址对应一个子流。

在本例中，每个客户在 192.168.88.0/24 内拥有一个 /30 网络。每个客户的所有地址共享 5 Mbps 上传带宽和 10 Mbps 下载带宽：

```ros
/ip/firewall/filter
disable [find action=fasttrack-connection]
/queue/type
add name=pcq-up-net kind=pcq pcq-classifier=src-address \
    pcq-rate=5M pcq-src-address-mask=30
add name=pcq-down-net kind=pcq pcq-classifier=dst-address \
    pcq-rate=10M pcq-dst-address-mask=30
/queue/simple
add name=customers target=192.168.88.0/24 \
    queue=pcq-up-net/pcq-down-net
```

检查队列。在以下输出中，来自两个 /30 网络的三个设备处于活动状态，该队列有两个子流：

```ros
/queue/simple/print stats where name=customers
0  name="customers" target=192.168.88.0/24 rate=610.0kbps/610.0kbps
   total-rate=0bps packet-rate=76/76 total-packet-rate=0 queued-bytes=0/0
   total-queued-bytes=0 queued-packets=0/0 total-queued-packets=0
   bytes=597000/597000 total-bytes=0 packets=597/597 total-packets=0
   dropped=0/0 total-dropped=0 pcq-queues=2/2
```

## 队列大小 {#queue-sizes}

`pcq-limit` 是单个子流的队列大小。`pcq-total-limit` 是所有子流合计的队列大小。两者均按字节计数，而非数据包，并以千字节为单位设置：默认的 `pcq-limit` 为单个子流保存约 50 千字节的数据包。两者都不是速率限制。

## 阅读更多 {#read-more}

- [PCQ 示例](/docs/firewall-and-quality-of-service/queues/pcq-example) - 为每个设备设置固定速率限制。
- [队列突发](/docs/firewall-and-quality-of-service/queues/queue-burst) - 突发的工作方式。PCQ 为每个子流使用相同的突发设置：`pcq-burst-rate`、`pcq-burst-threshold` 和 `pcq-burst-time`。
- [队列类型](/docs/firewall-and-quality-of-service/queues/queue-types) - 所有类型及默认队列类型。
- [`/queue/type` CLI 参考](/docs/cli-reference/queue/type) - 所有属性。
