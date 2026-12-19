---
sidebar_key: "firewall-and-quality-of-service/queues/simple-queue"
sidebar_position: 1
title: "简单队列"
description: "RouterOS 中的简单队列可限制目标的上传和下载速率：地址、网络或接口。本页介绍如何限制设备或网络、调整队列顺序、保证速率，以及按一天中的时段和目标进行限制。"
tags:
  - 'queues'
  - 'simple-queue'
  - 'qos'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/simple-queue
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "简单队列"
---

简单队列通过一条条目限制目标在两个方向上的流量。目标可以是 IP 地址、网络或接口。简单队列位于 `/queue/simple`。

上传和下载均从目标的角度来看：上传是目标发送的流量，下载是目标接收的流量。具有两个值的属性（例如 `max-limit=5M/25M`）第一个值为上传值，第二个值为下载值。

路由器按顺序从列表顶部开始检查简单队列。数据包会进入其目标与之匹配的第一个队列，并跳过所有后续队列。

:::warning
简单队列必须按数据包的源或目的之一进行匹配，不能同时按两者匹配。如果一条连接的源和目的都位于目标内部，该队列会将这条连接的所有数据包都计为下载并对其进行限制，上传限制不会生效。不要将流量的两端都放入同一个队列的目标中。
:::

## 开始之前：FastTrack {#before-you-start-fasttrack}

默认配置中包含一条针对已建立连接的 FastTrack 规则，而简单队列不会限制已被 FastTrack 的连接。若不执行此步骤，本页中的示例将无法限制已建立的 TCP 和 UDP 连接。

禁用 FastTrack 规则：

```ros
/ip/firewall/filter
disable [find action=fasttrack-connection]
```

确认该规则已禁用。以下命令统计已禁用的 FastTrack 规则数量：

```ros
/ip/firewall/filter/print count-only \
    where action=fasttrack-connection and disabled
1
```

FastTrack 可加快转发速度，因此在未启用它的情况下，路由器处理相同流量需要更多处理器时间。还有另外两种方式：

- 保留规则启用状态，仅将受队列限制的连接排除在 FastTrack 之外。示例请参阅 [FastTrack](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fasttrack)。
- 使用以接口为父级的[队列树](/docs/firewall-and-quality-of-service/queues/queue-tree)，它同样会限制经 FastTrack 处理的流量。

## 限制单个设备 {#limit-one-device}

本例将设备 192.168.88.10 的上传限制为 5 Mbps、下载限制为 25 Mbps：

```ros
/queue/simple
add name=tv target=192.168.88.10/32 max-limit=5M/25M
```

检查队列是否统计了该设备的流量。设备发送和接收数据时，计数器会增长：

```ros
/queue/simple/print bytes where name=tv
Columns: NAME, TARGET, BYTES, TOTAL-BYTES
# NAME  TARGET            BYTES          TOTAL-BYTES
0 tv    192.168.88.10/32  185000/185000            0
```

## 限制网络 {#limit-a-network}

以网络为目标时，该网络中的所有设备共享同一个限制。此示例将整个 LAN 的上传限制为 20 Mbps，下载限制为 100 Mbps：

```ros
/queue/simple
add name=lan target=192.168.88.0/24 max-limit=20M/100M
```

检查队列是否统计了 LAN 的流量：

```ros
/queue/simple/print bytes where name=lan
Columns: NAME, TARGET, BYTES, TOTAL-BYTES
# NAME  TARGET           BYTES          TOTAL-BYTES
0 lan   192.168.88.0/24  189000/189000            0
```

目标也可以是接口，例如 `target=bridge`。此时该队列会限制此接口后面所有设备的流量。

若要使用一个队列为网络中的每台设备分别设置限制，或在各设备之间平均分配速率，请使用 [PCQ](/docs/firewall-and-quality-of-service/queues/queue-types/pcq) 队列类型。

## 为单台设备设置不同的限制 {#give-one-device-a-different-limit}

由于数据包会进入第一个与之匹配的队列，为单台设备设置的队列必须位于该设备所属网络的队列之前。`place-before` 用于将队列添加到另一个队列之前。本示例限制 LAN，并为服务器 192.168.88.10 设置独立的更高限制：

```ros
/queue/simple
add name=lan target=192.168.88.0/24 max-limit=20M/100M
add name=server target=192.168.88.10/32 max-limit=50M/50M \
    place-before=lan
```

检查顺序和计数器。`server` 队列排在第一位，统计服务器的流量；`lan` 队列统计其他设备的流量：

```ros
/queue/simple/print bytes
Columns: NAME, TARGET, BYTES, TOTAL-BYTES
# NAME    TARGET            BYTES          TOTAL-BYTES
0 server  192.168.88.10/32  210000/210000            0
1 lan     192.168.88.0/24   208000/208000            0
```

## 为单个设备保障速率 {#guarantee-a-rate-for-one-device}

`limit-at` 是当各设备合计请求的速率超过父队列的限制时，队列所获得的速率。`limit-at` 仅在具有相同父队列的队列之间生效。

在本示例中，LAN 的上传带宽为 20 Mbps，下载带宽为 100 Mbps。服务器始终至少获得 5 Mbps 上传和 20 Mbps 下载。当另一个子队列未使用全部速率时，每个子队列都可以使用全部速率：

```ros
/queue/simple
add name=lan target=192.168.88.0/24 max-limit=20M/100M
add name=server parent=lan target=192.168.88.10/32 \
    limit-at=5M/20M max-limit=20M/100M
add name=others parent=lan target=192.168.88.0/24 \
    limit-at=15M/80M max-limit=20M/100M
```

子队列的 `limit-at` 值之和不得超过父队列的 `max-limit`。

检查每个队列是否统计其流量。父队列统计两个子队列的流量：

```ros
/queue/simple/print bytes
Columns: NAME, TARGET, BYTES, TOTAL-BYTES
# NAME    TARGET            BYTES          TOTAL-BYTES
0 lan     192.168.88.0/24   421000/421000            0
1 server  192.168.88.10/32  210000/210000            0
2 others  192.168.88.0/24   211000/211000            0
```

有关父队列和子队列之间 `limit-at`、`max-limit` 和 `priority` 的工作方式，请参阅 [HTB](/docs/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket)。

## 在特定时间段限制 {#limit-at-certain-hours}

`time` 使队列仅在指定时间段和选定的日期内生效。路由器使用自身时钟，因此请检查 `/system/clock` 中的时间和时区是否正确。此示例在工作日 8:00 至 18:00 限制 LAN：

```ros
/queue/simple
add name=work-hours target=192.168.88.0/24 max-limit=10M/50M \
    time=8h-18h,mon,tue,wed,thu,fri
```

检查队列。此输出是在时间段内获取的。在时间段之外，名称前会有标志 `I`，此时队列不限制任何流量：

```ros
/queue/simple/print where name=work-hours
0  name="work-hours" target=192.168.88.0/24 parent=none packet-marks=""
   priority=8/8 queue=default-small/default-small limit-at=0/0
   max-limit=10M/50M burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s
   bucket-size=0.1/0.1 time=8h-18h,mon,tue,wed,thu,fri
```

## 限制到单一目的地的流量 {#limit-the-traffic-to-one-destination}

`dst` 将队列限制在目标与一个目的地址或网络之间的流量。目标的其他流量不会进入此队列。此示例将设备 192.168.88.10 与位于 203.0.113.10 的备份服务器之间的流量限制为 5 Mbps：

```ros
/queue/simple
add name=backup target=192.168.88.10/32 dst=203.0.113.10/32 \
    max-limit=5M/5M
```

确认队列会统计发往备份服务器的流量：

```ros
/queue/simple/print bytes where name=backup
Columns: NAME, TARGET, BYTES, TOTAL-BYTES
# NAME    TARGET            BYTES          TOTAL-BYTES
0 backup  192.168.88.10/32  215000/215000            0
```

## 同时限制上传和下载 {#limit-upload-and-download-together}

`total-` 属性为上传和下载设置一个合计限制。本示例将 LAN 的双向流量总和限制为 50 Mbps：

```ros
/queue/simple
add name=lan target=192.168.88.0/24 total-max-limit=50M
```

检查队列。使用 total 限制时，`total-` 计数器会统计流量：

```ros
/queue/simple/print stats where name=lan
0  name="lan" target=192.168.88.0/24 rate=0bps/0bps total-rate=472.0kbps
   packet-rate=0/0 total-packet-rate=59 queued-bytes=0/0 total-queued-bytes=0
   queued-packets=0/0 total-queued-packets=0 bytes=0/0 total-bytes=390000
   packets=0/0 total-packets=390 dropped=0/0 total-dropped=0
```

## 更多属性 {#more-properties}

- `queue` 选择上传和下载使用的[队列类型](/docs/firewall-and-quality-of-service/queues/queue-types)。新建的简单队列使用 `default-small`。
- `burst-limit`、`burst-threshold` 和 `burst-time` 允许在短时间内使用更高的速率。详情请参阅[队列突发](/docs/firewall-and-quality-of-service/queues/queue-burst)。
- `packet-marks` 将队列限制为带有指定数据包标记之一的数据包。请在 [mangle](/docs/firewall-and-quality-of-service/firewall/mangle) 的 `prerouting` 或 `forward` 链中标记数据包。
- `priority` 和 `bucket-size` 控制子队列如何共享其父队列的速率。详情请参阅 [HTB](/docs/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket)。

:::note
CAKE 队列类型在简单队列中缓冲的流量可能比在等效的队列树中更多。请在 CAKE 队列类型上设置 [`cake-memlimit`](/docs/firewall-and-quality-of-service/queues/queue-types/cake#memory-limit) 以限制其内存使用。
:::

## 阅读更多 {#read-more}

- [队列树](/docs/firewall-and-quality-of-service/queues/queue-tree) - 按数据包标记和按接口限制。
- [队列类型](/docs/firewall-and-quality-of-service/queues/queue-types) - 队列算法及其示例。
- [`/queue/simple` CLI 参考](/docs/cli-reference/queue/simple) - 所有属性。
