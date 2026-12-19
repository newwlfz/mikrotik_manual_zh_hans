---
sidebar_key: "firewall-and-quality-of-service/queues/pcq-example"
sidebar_position: 4
title: "PCQ 示例"
description: "Per Connection Queue（PCQ）是一种 RouterOS 队列方法，用于在用户之间均衡带宽，并附有使用 Queue Tree 和 Simple Queues 设置下载/上传限制的示例。"
tags:
  - 'pcq'
  - 'queue-tree'
  - 'simple-queues'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/pcq-example
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:45:58.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "PCQ 示例"
---

Per Connection Queue（PCQ）只需一个队列即可为网络中的每台设备提供各自的速度限制，而无需为每台设备分别建立一个队列。PCQ 通过分类器将流量划分为多个子流，例如为每个目标地址划分一个子流，并将每个子流限制为 `pcq-rate`。

## 限制 LAN 上每台设备的速率 {#limit-every-device-on-a-lan}

本示例将 LAN 192.168.88.0/24 中每台设备的下载速率限制为 10 Mbit/s，上传速率限制为 5 Mbit/s。

:::warning
本示例中的队列不适用于经过 FastTrack 的流量，而默认配置会对已建立的连接进行 FastTrack。请先禁用 FastTrack 规则，参见 [开始之前：FastTrack](/docs/firewall-and-quality-of-service/queues/simple-queue#before-you-start-fasttrack)。
:::

### 步骤 1：在 Queue Types 中添加 PCQ {#step-1-add-pcq-in-queue-types}

为下载和上传各添加一个队列类型。`pcq-classifier=dst-address` 可为每个设备的下载流量分配独立的子流，上传流量则使用 `src-address`。`pcq-rate` 是每个子流的限速，即每个设备的限速，单位为比特每秒；支持 `k` 和 `M` 后缀：

```ros
/queue/type
add name=PCQ_download kind=pcq pcq-rate=10M \
    pcq-classifier=dst-address
add name=PCQ_upload kind=pcq pcq-rate=5M pcq-classifier=src-address
```

`pcq-limit` 不是速度：它是每个子流的队列大小，单位为 KiB（默认为 `50KiB`）。

### 第 2 步：部署 PCQ {#step-2-deploy-the-pcq}

#### Simple Queues 选项 {#simple-queues-option}

整个局域网使用一个 simple queue 即可同时应用这两种类型。`queue` 先指定上传类型，再指定下载类型：

```ros
/queue/simple
add name=lan-pcq target=192.168.88.0/24 \
    queue=PCQ_upload/PCQ_download
```

`/queue/simple/print stats` 会在 `pcq-queues` 中显示该队列有多少个子流（此处指设备数量）。在此输出中，有三台设备同时上传，每台设备获得 5 Mbit/s，队列的 `rate` 为三者之和：

```ros
[admin@MikroTik] > /queue/simple/print stats
0  name="lan-pcq" target=192.168.88.0/24 rate=14.9Mbps/2.4kbps total-rate=0bps
   packet-rate=1254/5 total-packet-rate=0 queued-bytes=150000/0
   total-queued-bytes=0 queued-packets=100/0 total-queued-packets=0
   bytes=38369640/26830 total-bytes=0 packets=25695/166 total-packets=0
   dropped=24029/0 total-dropped=0 pcq-queues=3/3
```

#### Queue Tree 选项 {#queue-tree-option}

使用 queue tree 代替 simple queue，不要将两者同时使用。如果已添加 simple queue，请先用 `/queue/simple/remove lan-pcq` 将其删除。根据数据包到达的接口列表对其进行标记。在默认配置中，`LAN` 列表包含客户端所连接的接口，`WAN` 列表包含通往 Internet 的接口：

```ros
/ip/firewall/mangle
add chain=prerouting action=mark-packet \
    new-packet-mark=client_upload in-interface-list=LAN
add chain=prerouting action=mark-packet \
    new-packet-mark=client_download in-interface-list=WAN
```

然后添加两个队列，一个用于下载，一个用于上传：

```ros
/queue/tree
add name=pcq-download parent=global queue=PCQ_download \
    packet-mark=client_download
add name=pcq-upload parent=global queue=PCQ_upload \
    packet-mark=client_upload
```

`/queue/tree/print stats` 以相同方式显示每个队列的 `pcq-queues`。
