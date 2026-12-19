---
sidebar_key: "firewall-and-quality-of-service/queues/queue-types/codel-fq-codel"
sidebar_position: 2
title: "CoDel 和 FQ-CoDel"
description: "CoDel 和 FQ-CoDel 是 RouterOS 队列类型，用于控制数据包在队列中的等待时长。本页介绍在限速的 Internet 连接上，如何配合 simple queue 或 queue tree 使用 FQ-CoDel，以及如何对单个设备的速率限制使用 CoDel。"
tags:
  - 'codel'
  - 'fq-codel'
  - 'queues'
  - 'queue-types'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-types/codel-fq-codel
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CoDel 和 FQ-CoDel"
---

Controlled Delay（CoDel）控制的是数据包在队列中等待的时间，而不是队列中数据包的数量。当数据包在整个时间区间内等待的时间超过目标时间时，CoDel 就会开始丢弃数据包。随后发送方会降低速度，队列随之变短。

RouterOS 提供两种类型：

- `codel` - 所有流量共用一个 CoDel 队列。所有设备的数据包都在同一个队列中等待。
- `fq-codel` - 公平队列 CoDel（Fair Queuing CoDel）。它将数据包按流分类，为每个流分配独立的 CoDel 队列，并让各流轮流发送。

这两种类型本身都没有速率限制。它们工作在 simple queue 或 queue tree 的速率限制之下，队列正是在该处积累起来的。

这两种设置在两处含义相同：

- `codel-target`、`fq-codel-target` - 队列接受的等待时间。默认值为 5 ms。
- `codel-interval`、`fq-codel-interval` - 队列检查等待时间的间隔。将其设置为约等于连接的往返时间。默认值为 100 ms。

## 使用 FQ-CoDel 限制 Internet 连接 {#limit-an-internet-connection-with-fq-codel}

在多台设备共享的 Internet 连接上，单次上传或下载就会填满 FIFO 限速队列，其他设备的数据包会排在其后等待。使用 FQ-CoDel 时，其他流拥有各自的队列，不会在该传输后等待。在多台设备共享的连接上，应使用 `fq-codel`，而非 `codel`。

此示例将 LAN 的上传限制为 20 Mbps、下载限制为 100 Mbps。设置的限值应略低于 Internet 连接的实际速率，以便队列在路由器中建立。

简单队列不会限制经 FastTrack 处理的连接，而默认配置包含一条针对已建立连接的 FastTrack 规则。示例的前两行会禁用该规则。有关让流量绕过 FastTrack 的其他方法，请参阅 [简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)。

```ros
/ip/firewall/filter
disable [find action=fasttrack-connection]
/queue/type
add name=fq-codel-wan kind=fq-codel
/queue/simple
add name=lan target=192.168.88.0/24 max-limit=20M/100M \
    queue=fq-codel-wan/fq-codel-wan
```

确认队列统计了 LAN 的流量：

```ros
/queue/simple/print bytes where name=lan
Columns: NAME, TARGET, BYTES, TOTAL-BYTES
# NAME  TARGET           BYTES          TOTAL-BYTES
0 lan   192.168.88.0/24  710027/696920            0
```

## 使用队列树限制 Internet 连接 {#limit-an-internet-connection-with-a-queue-tree}

以接口作为父节点的队列树会限制从路由器经该接口发出的流量。上传流量经 WAN 接口发出，下载流量经 LAN 接口发出。`packet-mark=no-mark` 匹配没有数据包标记的数据包，因此本示例无需 Mangle 规则。以接口作为父节点的队列树同样会限制 FastTrack 流量，因此 FastTrack 规则保持不变。

在默认配置中，WAN 接口为 `ether1`，LAN 接口为 `bridge`：

```ros
/queue/type
add name=fq-codel-wan kind=fq-codel
/queue/tree
add name=upload parent=ether1 packet-mark=no-mark max-limit=20M \
    queue=fq-codel-wan
add name=download parent=bridge packet-mark=no-mark max-limit=100M \
    queue=fq-codel-wan
```

`download` 队列限制所有经 `bridge` 发出的数据包，也包括路由器自身发往 LAN 的数据包。它不限制网桥在其自身端口之间转发的流量。

确认两个队列都在统计流量：

```ros
/queue/tree/print stats
0  name="upload" parent=ether1 packet-mark=no-mark rate=891472 packet-rate=102
   queued-bytes=0 queued-packets=0 bytes=710418 packets=605 dropped=0
1  name="download" parent=bridge packet-mark=no-mark rate=947032
   packet-rate=106 queued-bytes=0 queued-packets=0 bytes=717584 packets=608
   dropped=0
```

对于相同的流量，只能使用 simple queue 或 queue tree 中的一种，不要同时使用两者。

## 在速率限制上使用 CoDel {#use-codel-on-a-rate-limit}

`codel` 控制单个队列中所有流量的等待时间。本例将其用于某台服务器的速率限制。与第一个示例相同，前两行禁用 FastTrack 规则：

```ros
/ip/firewall/filter
disable [find action=fasttrack-connection]
/queue/type
add name=codel-server kind=codel
/queue/simple
add name=server target=192.168.88.10/32 max-limit=10M/10M \
    queue=codel-server/codel-server
```

检查队列是否统计了该服务器的流量：

```ros
/queue/simple/print bytes where name=server
Columns: NAME, TARGET, BYTES, TOTAL-BYTES
# NAME    TARGET            BYTES          TOTAL-BYTES
0 server  192.168.88.10/32  178000/178000            0
```

## 阅读更多 {#read-more}

- [CAKE](/docs/firewall-and-quality-of-service/queues/queue-types/cake) - 流和主机公平性，内置整形器。
- [队列类型](/docs/firewall-and-quality-of-service/queues/queue-types) - 所有类型和默认队列类型。
- [`/queue/type` CLI 参考](/docs/cli-reference/queue/type) - 所有属性。
