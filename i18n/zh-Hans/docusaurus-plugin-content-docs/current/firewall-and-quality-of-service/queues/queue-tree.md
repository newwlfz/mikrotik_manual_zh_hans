---
sidebar_key: "firewall-and-quality-of-service/queues/queue-tree"
sidebar_position: 2
title: "队列树"
description: "RouterOS 中的队列树按数据包标记选择流量，在接口上或全局限制单一方向的流量。本页介绍如何在不使用 Mangle 规则的情况下限制 Internet 连接、为语音流量设置优先级，并限制已标记的流量。"
tags:
  - 'queues'
  - 'queue-tree'
  - 'qos'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-tree
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "队列树"
---

队列树条目限制单一方向上的流量。它根据数据包标记而非地址来选择数据包。队列树位于 `/queue/tree`。

队列所限制的内容由以下两个属性定义：

- `parent` 指定队列的挂载位置。以接口为父级时，队列限制经该接口离开路由器的流量。使用 `parent=global` 时，队列限制所有方向上已标记的流量。以另一个队列为父级时，该队列是那个队列的子队列。
- `packet-mark` 用于选择数据包。`no-mark` 选择没有数据包标记的数据包。含有子队列的队列无需数据包标记：它获取其子队列的流量。既没有子队列也没有数据包标记的队列不会获得流量。

数据包标记来自 [mangle](/docs/firewall-and-quality-of-service/firewall/mangle) 规则。队列树没有顺序：每个数据包都会进入与其数据包标记对应的队列。

## 限制 Internet 连接 {#limit-an-internet-connection}

上传流量通过 WAN 接口离开路由器，下载流量通过 LAN 接口离开。在每个接口上各设置一个带 `packet-mark=no-mark` 的队列即可限制所有流量，无需任何 mangle 规则。以接口作为父级的队列同样可以限制被 FastTrack 的流量，因此默认配置中的 FastTrack 规则保持不变。在默认配置中，WAN 接口为 `ether1`，LAN 接口为 `bridge`：

```ros
/queue/tree
add name=upload parent=ether1 packet-mark=no-mark max-limit=20M
add name=download parent=bridge packet-mark=no-mark max-limit=100M
```

`download` 队列限制所有通过 `bridge` 离开的数据包，也包括路由器自身发送到 LAN 的数据包。它不会限制网桥在其自身端口之间转发的流量。

确认两个队列都在统计流量：

```ros
/queue/tree/print stats
0  name="upload" parent=ether1 packet-mark=no-mark rate=244112 packet-rate=30
   queued-bytes=0 queued-packets=0 bytes=201486 packets=203 dropped=0
1  name="download" parent=bridge packet-mark=no-mark rate=241416 packet-rate=30
   queued-bytes=0 queued-packets=0 bytes=200814 packets=199 dropped=0
```

要在连接满载时保持低延迟，请为两个队列都添加队列类型，例如 [FQ-CoDel](/docs/firewall-and-quality-of-service/queues/queue-types/codel-fq-codel) 或 [CAKE](/docs/firewall-and-quality-of-service/queues/queue-types/cake)。

## 数据包标记和 FastTrack {#packet-marks-and-fasttrack}

默认配置中有一条针对已建立连接的 FastTrack 规则。经过 FastTrack 的数据包会跳过 mangle 规则，因此不会获得数据包标记，同时也会跳过 `parent=global` 的队列。依赖数据包标记工作的 queue tree 需要让其流量的连接处于 FastTrack 之外。

以下示例通过连接标记实现这一点。这些示例修改 FastTrack 规则，使其只处理没有连接标记的连接，并为队列所处理的连接添加标记：

```ros
/ip/firewall/filter
set [find action=fasttrack-connection] connection-mark=no-mark
```

所有其他连接保持 FastTracked 状态。

## 为语音流量提供优先级 {#give-priority-to-voice-traffic}

具有不同优先级的子队列共享其父队列的速率。`priority=1` 最高，`priority=8` 最低。当连接已满时，每个子队列会先获得其 `limit-at`，随后优先级更高的队列会优先获得剩余带宽。

此示例为通话提供上传优先级。IP 电话和语音应用会以 DSCP 46 发送语音数据包。第一条 mangle 规则会标记携带此类数据包的连接，这同时也会使这些连接不进入 FastTrack。第二条规则会标记这些连接中经 WAN 接口发出的数据包。所有其他数据包都没有数据包标记，并进入 `upload-other` 队列：

```ros
/ip/firewall/filter
set [find action=fasttrack-connection] connection-mark=no-mark
/ip/firewall/mangle
add chain=forward dscp=46 connection-mark=no-mark \
    action=mark-connection new-connection-mark=voice
add chain=postrouting out-interface-list=WAN connection-mark=voice \
    action=mark-packet new-packet-mark=voice passthrough=no
/queue/tree
add name=upload parent=ether1 max-limit=20M
add name=upload-voice parent=upload packet-mark=voice priority=1 \
    limit-at=2M max-limit=20M
add name=upload-other parent=upload packet-mark=no-mark priority=8 \
    limit-at=18M max-limit=20M
```

检查语音队列是否统计已标记的数据包，父队列是否统计全部上传流量：

```ros
/queue/tree/print stats
0  name="upload" parent=ether1 packet-mark="" rate=464496 packet-rate=57
   queued-bytes=0 queued-packets=0 bytes=436062 packets=431 dropped=0
1  name="upload-voice" parent=upload packet-mark=voice rate=239304
   packet-rate=29 queued-bytes=0 queued-packets=0 bytes=218010 packets=215
   dropped=0
2  name="upload-other" parent=upload packet-mark=no-mark rate=239384
   packet-rate=29 queued-bytes=0 queued-packets=0 bytes=218052 packets=216
   dropped=0
```

关于 `limit-at`、`max-limit` 和 `priority` 在父队列与子队列之间的工作方式，请参阅 [HTB](/docs/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket)。

## 双向限制已标记流量 {#limit-marked-traffic-in-both-directions}

使用 `parent=global` 时，队列无论数据包去往何处都会限制其数据包标记。此示例将地址列表 `limited` 中的设备限制为上传 2 Mbps、下载 10 Mbps。前两条 Mangle 规则标记来自和发往这些设备的连接，从而使这些连接不进入 FastTrack。其余两条规则按方向标记这些连接的数据包：

```ros
/ip/firewall/address-list
add list=limited address=192.168.88.10
/ip/firewall/filter
set [find action=fasttrack-connection] connection-mark=no-mark
/ip/firewall/mangle
add chain=forward src-address-list=limited connection-mark=no-mark \
    action=mark-connection new-connection-mark=limited
add chain=forward dst-address-list=limited connection-mark=no-mark \
    action=mark-connection new-connection-mark=limited
add chain=forward connection-mark=limited src-address-list=limited \
    action=mark-packet new-packet-mark=limited-up passthrough=no
add chain=forward connection-mark=limited dst-address-list=limited \
    action=mark-packet new-packet-mark=limited-down passthrough=no
/queue/tree
add name=limited-up parent=global packet-mark=limited-up max-limit=2M
add name=limited-down parent=global packet-mark=limited-down \
    max-limit=10M
```

确认两个队列都在统计流量。不在地址列表中的设备，其流量不会进入这些队列：

```ros
/queue/tree/print stats
0  name="limited-up" parent=global packet-mark=limited-up rate=232000
   packet-rate=29 queued-bytes=0 queued-packets=0 bytes=222000 packets=222
   dropped=0
1  name="limited-down" parent=global packet-mark=limited-down rate=232000
   packet-rate=29 queued-bytes=0 queued-packets=0 bytes=222000 packets=222
   dropped=0
```

## 更多属性 {#more-properties}

- `queue` 用于选择[队列类型](/docs/firewall-and-quality-of-service/queues/queue-types)。新队列使用 `default-small`。
- `burst-limit`、`burst-threshold` 和 `burst-time` 允许在短时间内使用更高的速率。请参阅[队列突发](/docs/firewall-and-quality-of-service/queues/queue-burst)。
- `bucket-size` 控制队列在空闲一段时间后，单次突发可发送的流量。请参阅 [HTB](/docs/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket)。

当队列树的父级为接口时，`/queue/interface` 会将该接口的活动队列显示为 `queue-tree`。

## 阅读更多 {#read-more}

- [Simple queue](/docs/firewall-and-quality-of-service/queues/simple-queue)：按地址、网络或接口进行限制，无需数据包标记。
- [Queue types](/docs/firewall-and-quality-of-service/queues/queue-types)：队列算法及其示例。
- [Packet flow](/docs/firewall-and-quality-of-service/packet-flow-in-routeros)：队列在数据包路径中的位置。
- [`/queue/tree` CLI reference](/docs/cli-reference/queue/tree)：所有属性。
