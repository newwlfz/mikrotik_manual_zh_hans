---
sidebar_key: "cli-reference/queue/type"
sidebar_position: 5
title: "type"
source: https://manual.mikrotik.com/docs/cli-reference/queue/type
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## queue/type
**类型：** 目录

队列类型：用于排队算法的具名设置集合。Simple queues、queue trees 和 interface queues 均会使用它们。请参阅[队列类型](../../firewall-and-quality-of-service/queues/queue-types.md)指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">默认队列类型。可以更改其设置，但无法删除。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">队列类型的名称。</ArgTableRow>
<ArgTableRow arg="kind" typ="enum (bfifo | pfifo | red | sfq | pcq | mq-pfifo | none | codel | fq-codel | cake) { bfifo:1, pfifo:2, red:3, sfq:4, pcq:5, mq-pfifo:6, none:7, codel:8, fq-codel:9, cake:10 }" mandatory="1">Queuing algorithm of the type. `none` means no software queue. See [队列类型](../../firewall-and-quality-of-service/queues/queue-types.md) for a description of each kind.</ArgTableRow>
<ArgTableRow arg="bfifo-limit" typ="num">队列大小（字节）。默认值：`15000`。</ArgTableRow>
<ArgTableRow arg="pfifo-limit" typ="num">队列大小（数据包）。默认值：`50`。</ArgTableRow>
<ArgTableRow arg="red-limit" typ="num">队列的硬限制，单位为数据包。默认值：`60`。</ArgTableRow>
<ArgTableRow arg="red-min-threshold" typ="num">RED 开始随机丢弃数据包时的平均队列大小，单位为数据包。默认值：`10`。</ArgTableRow>
<ArgTableRow arg="red-max-threshold" typ="num">RED 丢弃每个新数据包时的平均队列大小，单位为数据包。默认值：`50`。</ArgTableRow>
<ArgTableRow arg="red-burst" typ="num">在平均队列大小跟随之前 RED 突发接受的数据包数量。默认值：`20`。</ArgTableRow>
<ArgTableRow arg="red-avg-packet" typ="num">RED 用于计算平均队列大小的平均数据包大小，单位为字节。默认值：`1000`。</ArgTableRow>
<ArgTableRow arg="sfq-perturb" typ="num">SFQ 更改数据包分流方式的时间间隔，单位为秒。默认值：`5`。</ArgTableRow>
<ArgTableRow arg="sfq-allot" typ="num">单个流转发送的字节数。默认值：`1514`。</ArgTableRow>
<ArgTableRow arg="pcq-rate" typ="num">每个子流的速率限制，单位为比特每秒。`0` 表示子流无限制：每个活动子流发送相同数量的数据包。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="pcq-limit" typ="num">单个子流的队列大小，单位为 KiB。默认值：`50KiB`。</ArgTableRow>
<ArgTableRow arg="pcq-classifier" typ="ubit (src-address, dst-address, src-port, dst-port)">定义一个子流的条件。选择一个或多个值。默认：空，所有流量为单个子流。</ArgTableRow>
<ArgTableRow arg="pcq-total-limit" typ="num">所有子流合计的队列大小，单位为 KiB。默认值：`2000KiB`。</ArgTableRow>
<ArgTableRow arg="pcq-burst-rate" typ="num">Rate that a sub-stream can reach while burst is allowed. See [队列突发](../../firewall-and-quality-of-service/queues/queue-burst.md). Default: `0`.</ArgTableRow>
<ArgTableRow arg="pcq-burst-threshold" typ="num">允许突发的子流平均速率上限。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="pcq-burst-time" typ="time">计算子流平均速率的时间范围。默认值：`10s`。</ArgTableRow>
<ArgTableRow arg="pcq-src-address-mask" typ="num">当分类器包含 `src-address` 时，作为一个子流的 IPv4 网络前缀长度。默认值：`32`。</ArgTableRow>
<ArgTableRow arg="pcq-dst-address-mask" typ="num">当分类器包含 `dst-address` 时，作为一个子流的 IPv4 网络前缀长度。默认值：`32`。</ArgTableRow>
<ArgTableRow arg="pcq-src-address6-mask" typ="num">当分类器包含 `src-address` 时，作为一个子流的 IPv6 网络前缀长度。默认值：`128`。</ArgTableRow>
<ArgTableRow arg="pcq-dst-address6-mask" typ="num">当分类器使用 `dst-address` 时，单个子流对应的 IPv6 网络的前缀长度。默认值：`128`。</ArgTableRow>
<ArgTableRow arg="mq-pfifo-limit" typ="num">每个队列的大小，单位为数据包。默认值：`50`。</ArgTableRow>
<ArgTableRow arg="codel-limit" typ="num">队列的硬限制，单位为数据包。默认值：`1000`。</ArgTableRow>
<ArgTableRow arg="codel-interval" typ="time">CoDel 检查数据包等待时间的时间间隔。将其设置为连接的往返时间左右。默认值：`100ms`。</ArgTableRow>
<ArgTableRow arg="codel-target" typ="time">数据包被队列接受的等待时间。默认值：`5ms`。</ArgTableRow>
<ArgTableRow arg="codel-ecn" typ="bool">CoDel 是对支持 ECN 的连接标记数据包，还是将其丢弃。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="codel-ce-threshold" typ="time">CoDel 开始标记支持 ECN 的连接的数据包时的等待时间。默认值：未设置。</ArgTableRow>
<ArgTableRow arg="fq-codel-limit" typ="num">所有流队列合计的硬性上限，以数据包为单位。默认值：`10240`。</ArgTableRow>
<ArgTableRow arg="fq-codel-interval" typ="time">CoDel 用于检查数据包等待时间的时间间隔。将其设置为连接的往返时间左右。默认值：`100ms`。</ArgTableRow>
<ArgTableRow arg="fq-codel-target" typ="time">队列接受的数据包的等待时间。默认值：`5ms`。</ArgTableRow>
<ArgTableRow arg="fq-codel-ecn" typ="bool">FQ-CoDel 是否标记支持 ECN 的连接的数据包，而不是将其丢弃。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="fq-codel-ce-threshold" typ="time">达到该等待时间后，FQ-CoDel 会标记支持 ECN 的连接的数据包。默认值：未设置。</ArgTableRow>
<ArgTableRow arg="fq-codel-flows" typ="num">FQ-CoDel 将数据包分拣到的流队列数量。默认值：`1024`。</ArgTableRow>
<ArgTableRow arg="fq-codel-memlimit" typ="num">所有流队列中数据包的总内存限制。默认值：`32.0MiB`。</ArgTableRow>
<ArgTableRow arg="fq-codel-quantum" typ="num">单个流在一次轮转中发送的字节数。默认值：`1514`。</ArgTableRow>
<ArgTableRow arg="cake-bandwidth" typ="num">CAKE 内置整形器的速率。`0` 表示 CAKE 不进行整形：当由 HTB 设置速率时使用。默认值：`0`。请参阅 [CAKE](../../firewall-and-quality-of-service/queues/queue-types/cake.md)。</ArgTableRow>
<ArgTableRow arg="cake-autorate-ingress" typ="bool">CAKE 是否根据到达的数据包估算链路容量并调整其整形器。默认：未设置。</ArgTableRow>
<ArgTableRow arg="cake-overhead" typ="num">CAKE 为每个数据包的大小增加的字节数，用于补偿链路开销，取值范围为 `-64` 到 `256`。默认：`0`。</ArgTableRow>
<ArgTableRow arg="cake-mpu" typ="num">链路上的最小数据包大小，单位为字节，取值范围为 `0` 到 `256`。更小的数据包按此大小计算。默认：未设置。</ArgTableRow>
<ArgTableRow arg="cake-atm" typ="enum (none | atm | ptm) { none:0, atm:1, ptm:2 }">成帧补偿：`atm` 表示 ATM 信元，`ptm` 表示 PTM 编码，`none` 表示不补偿。默认：未设置。</ArgTableRow>
<ArgTableRow arg="cake-overhead-scheme" typ="multi { cake-overhead-scheme: enum (raw | conservative | ipoa-vcmux | ipoa-llcsnap | bridged-vcmux | bridged-llcsnap | pppoa-vcmux | pppoa-llc | pppoe-vcmux | pppoe-llcsnap | pppoe-ptm | bridged-ptm | via-ethernet | ethernet | ether-vlan | docsis) { raw:1, conservative:2, ipoa-vcmux:3, ipoa-llcsnap:4, bridged-vcmux:5, bridged-llcsnap:6, pppoa-vcmux:7, pppoa-llc:8, pppoe-vcmux:9, pppoe-llcsnap:10, pppoe-ptm:11, bridged-ptm:12, via-ethernet:13, ethernet:14, ether-vlan:15, docsis:16 }
 }">用于匹配链路技术的 `cake-overhead`、`cake-mpu` 和 `cake-atm` 预设。默认值：空。请参阅 [CAKE](../../firewall-and-quality-of-service/queues/queue-types/cake.md)。</ArgTableRow>
<ArgTableRow arg="cake-rtt" typ="time">CAKE 用于调整其队列管理的往返时间。默认值：`100ms`。</ArgTableRow>
<ArgTableRow arg="cake-rtt-scheme" typ="enum (none | datacentre | lan | metro | regional | internet | oceanic | satellite | interplanetary) { none:0, datacentre:1, lan:2, metro:3, regional:4, internet:5, oceanic:6, satellite:7, interplanetary:8 }">`cake-rtt` 的预设。默认值：未设置。请参阅 [CAKE](../../firewall-and-quality-of-service/queues/queue-types/cake.md)。</ArgTableRow>
<ArgTableRow arg="cake-diffserv" typ="enum (diffserv3 | diffserv4 | diffserv8 | besteffort | precedence) { diffserv3:0, diffserv4:1, diffserv8:2, besteffort:3, precedence:4 }">CAKE 根据数据包的 DSCP 值将其划分到不同优先级类别的方式。`besteffort` 使用单个类别。默认值：`diffserv3`。请参阅 [CAKE](../../firewall-and-quality-of-service/queues/queue-types/cake.md)。</ArgTableRow>
<ArgTableRow arg="cake-flowmode" typ="enum (flowblind | srchost | dsthost | hosts | flows | dual-srchost | dual-dsthost | triple-isolate) { flowblind:0, srchost:1, dsthost:2, hosts:3, flows:4, dual-srchost:5, dual-dsthost:6, triple-isolate:7 }">CAKE 如何将流量划分到队列：按流、按源主机或目标主机，还是同时按两者。默认值：`triple-isolate`。请参阅 [CAKE](../../firewall-and-quality-of-service/queues/queue-types/cake.md)。</ArgTableRow>
<ArgTableRow arg="cake-nat" typ="bool">CAKE 是否在 NAT 之前查询地址，以便区分位于地址转换路由器之后的主机。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="cake-wash" typ="bool">CAKE 在使用数据包的 DSCP 值之后是否清除该值。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="cake-ack-filter" typ="enum (none | filter | aggressive) { none:0, filter:1, aggressive:2 }">CAKE 是否移除冗余的 TCP 确认：`none`、`filter` 或 `aggressive`。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="cake-memlimit" typ="num">CAKE 在其队列中所持有的数据包的内存限制。默认：未设置。</ArgTableRow>
</ArgTable>
