---
sidebar_key: "cli-reference/interface/ethernet/switch/qos/port"
title: "port"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/switch/qos/port
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/ethernet/switch/qos/port 
**系统能力：** rbswitch and crs_prestera
**类型：** Directory

该子菜单用于配置单个交换机端口的 QoS 设置。它允许为到达特定端口的入向数据包分配 QoS 配置文件。如果端口被配置为 trusted，则所分配的配置文件可被基于数据包头部值的匹配规则覆盖。

默认情况下，所有端口均为 untrusted，并使用默认 QoS 配置文件（Best-Effort，PCP=0，DSCP=0）。在此默认状态下，出向数据包中的优先级字段会被清除。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="invalid"></ArgTableRow>
<ArgTableRow arg="R" typ="running"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="profile" typ="enum" syscap="crs_prestera">默认分配给入口数据包的 QoS 配置文件。在非信任端口（`trust-l2=ignore`、`trust-l3=ignore`）上，它适用于所有入口数据包。在信任端口上，它仅适用于信任标头未覆盖的数据包（启用 `trust-l3` 时的非 IP 数据包，启用 `trust-l2` 时的未标记数据包）；映射查找失败时使用 `default` 配置文件。有关信任表，请参阅 [QoS 页面](/docs/bridging-and-switching/quality-of-service#port-profile-and-map-relation)。默认值：`default`。</ArgTableRow>
<ArgTableRow arg="map" typ="enum" syscap="crs_prestera">用于可信数据包的 QoS 数据包到配置文件映射表。在仅支持内置映射的 98DX3236 交换芯片上，用户定义的映射保持未激活状态（`I` 标志）。默认值：`default`。</ArgTableRow>
<ArgTableRow arg="trust-l2" typ="enum (ignore | trust | keep) { ignore:0, trust:1, keep:2 }" syscap="crs_prestera">
端口是否信任入站数据包的二层报头（VLAN PCP）以在 [map/vlan](/docs/cli-reference/interface/ethernet/switch/qos/map/vlan) 中查找 QoS 配置文件。对于 IP 数据包，`trust-l3` 的 DSCP 查找具有更高优先级。请参阅 [QoS 页面](/docs/bridging-and-switching/quality-of-service#port-profile-and-map-relation)上的信任表。
- `ignore`（默认）- 不使用 PCP 字段。
- `trust` - 根据 VLAN 标记数据包的 PCP 查找配置文件；转发后的数据包将获得所选配置文件的 PCP。
- `keep` - 根据 PCP 查找配置文件，并且当数据包在入站和出站时均带有 VLAN 标记时，保留原始 PCP。
CPU 端口（`switch1-cpu`）使用 `keep`。
</ArgTableRow>
<ArgTableRow arg="trust-l3" typ="enum (ignore | trust | keep) { ignore:0, trust:1, keep:2 }" syscap="crs_prestera">
端口是否信任入站数据包的 Layer 3 头部（IP DSCP），以在 [map/ip](/docs/cli-reference/interface/ethernet/switch/qos/map/ip) 中查找 QoS 配置文件。DSCP 查找优先于 PCP 查找。请参阅 [QoS 页面](/docs/bridging-and-switching/quality-of-service#port-profile-and-map-relation)中的信任表。
- `ignore`（默认）- 不使用 DSCP 字段。
- `trust` - 根据 IP 数据包的 DSCP 查找配置文件；当没有匹配的配置文件时，使用 `default` 配置文件。转发的数据包使用所选配置文件的 DSCP。
- `keep` - 根据 DSCP 查找配置文件，并在转发的数据包中保留原始 DSCP。
CPU 端口（`switch1-cpu`）使用 `keep`。
</ArgTableRow>
<ArgTableRow arg="cut-through" typ="enum (auto | tagged-only | all | disabled) { auto:0, tagged-only:1, all:2, disabled:3 }" syscap="switch-marvell">此端口接收数据包的直通转发模式</ArgTableRow>
<ArgTableRow arg="tx-manager" typ="enum" syscap="crs_prestera">此端口出方向流量的 QoS Tx Manager。内置的 `offline` Tx Manager 仅保留最少的队列缓冲区，从而为其他端口释放缓冲区；仅将其用于保持断连的端口，不要用于 CPU 端口。默认：`default`。</ArgTableRow>
<ArgTableRow arg="pfc" typ="enum" syscap="!prestera-ac3">此端口入方向流量的 Priority Flow Control 配置文件。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue0" typ="num" syscap="switch-rate">队列 0 的出方向速率限制。PFC 接收也会使用该速率计算暂停时间。对于已启用 PFC 但未设置速率的流量类别，交换机使用链路速率。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue1" typ="num" syscap="switch-rate">队列 1 的出方向速率限制。PFC 接收也会使用该速率计算暂停时间。对于已启用 PFC 但未设置速率的流量类别，交换机使用链路速率。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue2" typ="num" syscap="switch-rate">队列 2 的出方向速率限制。PFC 接收也会使用该速率计算暂停时间。对于已启用 PFC 但未设置速率的流量类别，交换机使用链路速率。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue3" typ="num" syscap="switch-rate">队列 3 的出方向速率限制。PFC 接收也会使用该速率计算暂停时间。对于已启用 PFC 但未设置速率的流量类别，交换机使用链路速率。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue4" typ="num" syscap="switch-rate">队列 4 的出向速率限制。PFC 接收也会使用该速率来计算暂停时间。对于已启用 PFC 但未设置速率的流量类别，交换机会使用链路速率。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue5" typ="num" syscap="switch-rate">队列 5 的出向速率限制。PFC 接收也会使用该速率来计算暂停时间。对于已启用 PFC 但未设置速率的流量类别，交换机会使用链路速率。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue6" typ="num" syscap="switch-rate">队列 6 的出向速率限制。PFC 接收也会使用该速率来计算暂停时间。对于已启用 PFC 但未设置速率的流量类别，交换机会使用链路速率。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue7" typ="num" syscap="switch-rate">队列 7 的出向速率限制。PFC 接收也会使用该速率来计算暂停时间。对于已启用 PFC 但未设置速率的流量类别，交换机会使用链路速率。</ArgTableRow>
</ArgTable>
**端口统计**

```ros
[admin@Mikrotik] /interface/ethernet/switch/qos/port> print stats where name=ether2
                  name:     ether2
             tx-packet:      2 887
               tx-byte:  3 938 897
           drop-packet:      1 799
             drop-byte:  2 526 144
      tx-queue0-packet:         50
      tx-queue1-packet:      1 871
      tx-queue3-packet:        774
      tx-queue5-packet:        192
        tx-queue0-byte:      3 924
        tx-queue1-byte:  2 468 585
        tx-queue3-byte:  1 174 932
        tx-queue5-byte:    291 456
    drop-queue1-packet:      1 799
      drop-queue1-byte:  2 526 144
```

**Port Resources/Usage**

:::danger
由于硬件限制，某些交换机芯片型号在访问 QoS 端口 `usage` 数据时可能会导致流量中断。端口 `usage` 仅用于诊断/故障排查。如需监控，请改用 QoS `monitor` 或端口 `stats`。
:::

```ros
[admin@crs326] /interface/ethernet/switch/qos/port> print usage where name=ether2
                 name:  ether2
           packet-cap:     136
           packet-use:       5
             byte-cap:  35 840
             byte-use:   9 472
    queue0-packet-cap:     130
    queue0-packet-use:       1
    queue1-packet-cap:       5
    queue1-packet-use:       4
    queue3-packet-cap:      65
    queue3-packet-use:       2
      queue0-byte-cap:  24 576
      queue0-byte-use:     256
      queue1-byte-cap:   7 680
      queue1-byte-use:   6 144
      queue3-byte-cap:  14 080
      queue3-byte-use:   3 072
```

**端口 PFC 统计（上一代）**

```ros
[admin@crs317] /interface/ethernet/switch/qos/port> print pfc interval=1 where running
                 name:  sfp-sfpplus1 sfp-sfpplus2   ether1
                  pfc:          roce     disabled disabled
               pfc-tx:            46            
        pfc-paused-tc:             3            
 pfc3-pause-threshold:     1 048 576            
pfc3-resume-threshold:        10 240            
             pfc3-use:     1 075 200
```

**端口 PFC 统计（新一代）**

```routeros
[admin@crs812] /interface/ethernet/switch/qos/port> print pfc interval=1 where pfc=roce
                 name:       sfp56-5 
                  pfc:          roce
             rx-pause:           287              
             tx-pause:            46             
             pfc3-use:     2 184 200 
```

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">端口名称。</ArgTableRow>
<ArgTableRow arg="switch" typ="enum">交换芯片名称。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue0-actual" typ="num" syscap="switch-rate">交换机用于队列 0 的出口速率：`egress-rate-queue0`；如果启用 PFC 的流量类别未设置速率，则使用链路速率。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue1-actual" typ="num" syscap="switch-rate">交换机用于队列 1 的出口速率：`egress-rate-queue1`；如果启用 PFC 的流量类别未设置速率，则使用链路速率。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue2-actual" typ="num" syscap="switch-rate">交换机用于队列 2 的出口速率：`egress-rate-queue2`；如果启用 PFC 的流量类别未设置速率，则使用链路速率。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue3-actual" typ="num" syscap="switch-rate">交换机用于队列 3 的出口速率：`egress-rate-queue3`；如果启用 PFC 的流量类别未设置速率，则使用链路速率。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue4-actual" typ="num" syscap="switch-rate">交换机用于队列 4 的出向速率：`egress-rate-queue4`，或未设置速率时启用了 PFC 的流量类别的链路速度。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue5-actual" typ="num" syscap="switch-rate">交换机用于队列 5 的出向速率：`egress-rate-queue5`，或未设置速率时启用了 PFC 的流量类别的链路速度。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue6-actual" typ="num" syscap="switch-rate">交换机用于队列 6 的出向速率：`egress-rate-queue6`，或未设置速率时启用了 PFC 的流量类别的链路速度。</ArgTableRow>
<ArgTableRow arg="egress-rate-queue7-actual" typ="num" syscap="switch-rate">交换机用于队列 7 的出向速率：`egress-rate-queue7`，或未设置速率时启用了 PFC 的流量类别的链路速度。</ArgTableRow>
<ArgTableRow arg="tx-packet" typ="multi { counter: num
 }">通过该端口发送的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-bytes" typ="multi { counter: num
 }">通过该端口发送的字节总数。</ArgTableRow>
<ArgTableRow arg="packet-use" typ="num" syscap="!switch-marvell">端口的数据包使用情况。当前在所有端口队列中排队的数据包数量。</ArgTableRow>
<ArgTableRow arg="byte-use" typ="num">端口字节使用量。当前为已入队数据包分配的硬件缓冲区大小（以字节为单位）。由于缓冲区按块分配（通常每块 256B），已分配的缓冲区大小可能大于实际有效载荷。</ArgTableRow>
<ArgTableRow arg="queue0-shared-packet-cap" typ="num" syscap="prestera-bc2">队列 0 的共享队列容量（单个队列容量 + 共享缓冲区）。在没有 Dynamic Buffers 的交换芯片上，对队列启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue1-shared-packet-cap" typ="num" syscap="prestera-bc2">队列 1 的共享队列容量（单个队列容量 + 共享缓冲区）。在没有 Dynamic Buffers 的交换芯片上，对队列启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue2-shared-packet-cap" typ="num" syscap="prestera-bc2">队列 2 的共享队列容量（单个队列容量 + 共享缓冲区）。在没有 Dynamic Buffers 的交换芯片上，对队列启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue3-shared-packet-cap" typ="num" syscap="prestera-bc2">队列 3 的共享队列容量（单个队列容量 + 共享缓冲区）。在没有 Dynamic Buffers 的交换芯片上，对队列启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue4-shared-packet-cap" typ="num" syscap="prestera-bc2">队列 4 的共享队列容量（单个队列容量 + 共享缓冲区）。在不支持 Dynamic Buffers 的交换芯片上，在队列上启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue5-shared-packet-cap" typ="num" syscap="prestera-bc2">队列 5 的共享队列容量（单个队列容量 + 共享缓冲区）。在不支持 Dynamic Buffers 的交换芯片上，在队列上启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue6-shared-packet-cap" typ="num" syscap="prestera-bc2">队列 6 的共享队列容量（单个队列容量 + 共享缓冲区）。在不支持 Dynamic Buffers 的交换芯片上，在队列上启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue7-shared-packet-cap" typ="num" syscap="prestera-bc2">队列 7 的共享队列容量（单个队列容量 + 共享缓冲区）。在不支持 Dynamic Buffers 的交换芯片上，在队列上启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue0-shared-byte-cap" typ="num" syscap="!prestera-ac3">队列 0 的共享队列容量（单个队列容量 + 共享缓冲区）。在没有 Dynamic Buffers 的交换芯片上，对队列启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue1-shared-byte-cap" typ="num" syscap="!prestera-ac3">队列 1 的共享队列容量（单个队列容量 + 共享缓冲区）。在没有 Dynamic Buffers 的交换芯片上，对队列启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue2-shared-byte-cap" typ="num" syscap="!prestera-ac3">队列 2 的共享队列容量（单个队列容量 + 共享缓冲区）。在没有 Dynamic Buffers 的交换芯片上，对队列启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue3-shared-byte-cap" typ="num" syscap="!prestera-ac3">队列 3 的共享队列容量（单个队列容量 + 共享缓冲区）。在没有 Dynamic Buffers 的交换芯片上，对队列启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue4-shared-byte-cap" typ="num" syscap="!prestera-ac3">队列 4 的共享队列容量（单个队列容量 + 共享缓冲区）。在不支持 Dynamic Buffers 的交换芯片上，在队列上启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue5-shared-byte-cap" typ="num" syscap="!prestera-ac3">队列 5 的共享队列容量（单个队列容量 + 共享缓冲区）。在不支持 Dynamic Buffers 的交换芯片上，在队列上启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue6-shared-byte-cap" typ="num" syscap="!prestera-ac3">队列 6 的共享队列容量（单个队列容量 + 共享缓冲区）。在不支持 Dynamic Buffers 的交换芯片上，在队列上启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue7-shared-byte-cap" typ="num" syscap="!prestera-ac3">队列 7 的共享队列容量（单个队列容量 + 共享缓冲区）。在不支持 Dynamic Buffers 的交换芯片上，在队列上启用 WRED 或 ECN 会降低该值（请参阅 [QoS 设置](/docs/cli-reference/interface/ethernet/switch/qos/settings) 中的 `wred-threshold`）。</ArgTableRow>
<ArgTableRow arg="queue0-packet-cap" typ="num" syscap="!switch-marvell">单个队列容量。队列 0 中可入队的最大数据包数。</ArgTableRow>
<ArgTableRow arg="queue1-packet-cap" typ="num" syscap="!switch-marvell">单个队列容量。队列 1 中可入队的最大数据包数。</ArgTableRow>
<ArgTableRow arg="queue2-packet-cap" typ="num" syscap="!switch-marvell">单个队列容量。队列 2 中可入队的最大数据包数。</ArgTableRow>
<ArgTableRow arg="queue3-packet-cap" typ="num" syscap="!switch-marvell">单个队列容量。队列 3 中可入队的最大数据包数量。</ArgTableRow>
<ArgTableRow arg="queue4-packet-cap" typ="num" syscap="!switch-marvell">单个队列容量。队列 4 中可入队的最大数据包数量。</ArgTableRow>
<ArgTableRow arg="queue5-packet-cap" typ="num" syscap="!switch-marvell">单个队列容量。队列 5 中可入队的最大数据包数量。</ArgTableRow>
<ArgTableRow arg="queue6-packet-cap" typ="num" syscap="!switch-marvell">单个队列容量。队列 6 中可入队的最大数据包数量。</ArgTableRow>
<ArgTableRow arg="queue7-packet-cap" typ="num" syscap="!switch-marvell">单个队列容量。可在队列 7 中入队的最大数据包数量。</ArgTableRow>
<ArgTableRow arg="queue0-byte-cap" typ="num" syscap="!switch-marvell">单个队列容量。可在队列 0 中入队的最大字节数。</ArgTableRow>
<ArgTableRow arg="queue1-byte-cap" typ="num" syscap="!switch-marvell">单个队列容量。可在队列 1 中入队的最大字节数。</ArgTableRow>
<ArgTableRow arg="queue2-byte-cap" typ="num" syscap="!switch-marvell">单个队列容量。可在队列 2 中入队的最大字节数。</ArgTableRow>
<ArgTableRow arg="queue3-byte-cap" typ="num" syscap="!switch-marvell">单个队列容量。可入队到队列 3 的最大字节数。</ArgTableRow>
<ArgTableRow arg="queue4-byte-cap" typ="num" syscap="!switch-marvell">单个队列容量。可入队到队列 4 的最大字节数。</ArgTableRow>
<ArgTableRow arg="queue5-byte-cap" typ="num" syscap="!switch-marvell">单个队列容量。可入队到队列 5 的最大字节数。</ArgTableRow>
<ArgTableRow arg="queue6-byte-cap" typ="num" syscap="!switch-marvell">单个队列容量。可入队到队列 6 的最大字节数。</ArgTableRow>
<ArgTableRow arg="queue7-byte-cap" typ="num" syscap="!switch-marvell">单个队列容量。队列 7 中可入队的最大字节数。</ArgTableRow>
<ArgTableRow arg="queue0-packet-use" typ="num" syscap="!switch-marvell">队列数据包占用。队列 0 中已入队的数据包数量。</ArgTableRow>
<ArgTableRow arg="queue1-packet-use" typ="num" syscap="!switch-marvell">队列数据包占用。队列 1 中已入队的数据包数量。</ArgTableRow>
<ArgTableRow arg="queue2-packet-use" typ="num" syscap="!switch-marvell">队列数据包占用。队列 2 中已入队的数据包数量。</ArgTableRow>
<ArgTableRow arg="queue3-packet-use" typ="num" syscap="!switch-marvell">队列数据包使用量。队列 3 中已入队的数据包数量。</ArgTableRow>
<ArgTableRow arg="queue4-packet-use" typ="num" syscap="!switch-marvell">队列数据包使用量。队列 4 中已入队的数据包数量。</ArgTableRow>
<ArgTableRow arg="queue5-packet-use" typ="num" syscap="!switch-marvell">队列数据包使用量。队列 5 中已入队的数据包数量。</ArgTableRow>
<ArgTableRow arg="queue6-packet-use" typ="num" syscap="!switch-marvell">队列数据包使用量。队列 6 中已入队的数据包数量。</ArgTableRow>
<ArgTableRow arg="queue7-packet-use" typ="num" syscap="!switch-marvell">队列数据包使用量。队列 7 中已入队的数据包数量。</ArgTableRow>
<ArgTableRow arg="queue0-byte-use" typ="num">队列 0 的缓冲区使用量（字节）。</ArgTableRow>
<ArgTableRow arg="queue1-byte-use" typ="num">队列 1 的缓冲区使用量（字节）。</ArgTableRow>
<ArgTableRow arg="queue2-byte-use" typ="num">队列 2 的缓冲区使用量（字节）。</ArgTableRow>
<ArgTableRow arg="queue3-byte-use" typ="num">队列 3 的队列缓冲区使用量（以字节为单位）。</ArgTableRow>
<ArgTableRow arg="queue4-byte-use" typ="num">队列 4 的队列缓冲区使用量（以字节为单位）。</ArgTableRow>
<ArgTableRow arg="queue5-byte-use" typ="num">队列 5 的队列缓冲区使用量（以字节为单位）。</ArgTableRow>
<ArgTableRow arg="queue6-byte-use" typ="num">队列 6 的队列缓冲区使用量（以字节为单位）。</ArgTableRow>
<ArgTableRow arg="queue7-byte-use" typ="num">队列 7 的队列缓冲区使用量（单位为字节）。</ArgTableRow>
<ArgTableRow arg="byte-max" typ="num" syscap="prestera-bc2">端口缓冲区最大填充量（单位为字节）。使用 reset-counters 命令重置数值。</ArgTableRow>
<ArgTableRow arg="queue0-byte-max" typ="num" syscap="!prestera-ac3">队列 0 的队列缓冲区最大填充量（单位为字节）。</ArgTableRow>
<ArgTableRow arg="queue1-byte-max" typ="num" syscap="!prestera-ac3">队列 1 的队列缓冲区最大填充量（单位为字节）。</ArgTableRow>
<ArgTableRow arg="queue2-byte-max" typ="num" syscap="!prestera-ac3">队列 2 的最大队列缓冲区填充量（字节）。</ArgTableRow>
<ArgTableRow arg="queue3-byte-max" typ="num" syscap="!prestera-ac3">队列 3 的最大队列缓冲区填充量（字节）。</ArgTableRow>
<ArgTableRow arg="queue4-byte-max" typ="num" syscap="!prestera-ac3">队列 4 的最大队列缓冲区填充量（字节）。</ArgTableRow>
<ArgTableRow arg="queue5-byte-max" typ="num" syscap="!prestera-ac3">队列 5 的最大队列缓冲区填充量（字节）。</ArgTableRow>
<ArgTableRow arg="queue6-byte-max" typ="num" syscap="!prestera-ac3">队列 6 的最大队列缓冲区填充水平（字节）。</ArgTableRow>
<ArgTableRow arg="queue7-byte-max" typ="num" syscap="!prestera-ac3">队列 7 的最大队列缓冲区填充水平（字节）。</ArgTableRow>
<ArgTableRow arg="pfc0-pause-threshold" typ="num" syscap="prestera-bc2">流量类别 0 的暂停阈值。</ArgTableRow>
<ArgTableRow arg="pfc1-pause-threshold" typ="num" syscap="prestera-bc2">流量类别 1 的暂停阈值。</ArgTableRow>
<ArgTableRow arg="pfc2-pause-threshold" typ="num" syscap="prestera-bc2">流量类别 2 的暂停阈值。</ArgTableRow>
<ArgTableRow arg="pfc3-pause-threshold" typ="num" syscap="prestera-bc2">流量类别 3 的暂停阈值。</ArgTableRow>
<ArgTableRow arg="pfc4-pause-threshold" typ="num" syscap="prestera-bc2">流量类别 4 的暂停阈值。</ArgTableRow>
<ArgTableRow arg="pfc5-pause-threshold" typ="num" syscap="prestera-bc2">流量类别 5 的暂停阈值。</ArgTableRow>
<ArgTableRow arg="pfc6-pause-threshold" typ="num" syscap="prestera-bc2">流量类别 6 的暂停阈值。</ArgTableRow>
<ArgTableRow arg="pfc7-pause-threshold" typ="num" syscap="prestera-bc2">流量类别 7 的暂停阈值。</ArgTableRow>
<ArgTableRow arg="pfc0-resume-threshold" typ="num" syscap="prestera-bc2">流量类别 0 的恢复阈值。</ArgTableRow>
<ArgTableRow arg="pfc1-resume-threshold" typ="num" syscap="prestera-bc2">流量类别 1 的恢复阈值。</ArgTableRow>
<ArgTableRow arg="pfc2-resume-threshold" typ="num" syscap="prestera-bc2">流量类别 2 的恢复阈值。</ArgTableRow>
<ArgTableRow arg="pfc3-resume-threshold" typ="num" syscap="prestera-bc2">流量类别 3 的恢复阈值。</ArgTableRow>
<ArgTableRow arg="pfc4-resume-threshold" typ="num" syscap="prestera-bc2">流量类别 4 的恢复阈值。</ArgTableRow>
<ArgTableRow arg="pfc5-resume-threshold" typ="num" syscap="prestera-bc2">流量类别 5 的恢复阈值。</ArgTableRow>
<ArgTableRow arg="pfc6-resume-threshold" typ="num" syscap="prestera-bc2">流量类别 6 的恢复阈值。</ArgTableRow>
<ArgTableRow arg="pfc7-resume-threshold" typ="num" syscap="prestera-bc2">流量类别 7 的恢复阈值。</ArgTableRow>
<ArgTableRow arg="pfc0-use" typ="num" syscap="!prestera-ac3">流量类别 0 的当前缓冲区使用量（以字节为单位）。换言之，它表示从该端口接收、并在所有端口上排队的全部数据包的总大小。仅显示启用了 PFC 的流量类别。</ArgTableRow>
<ArgTableRow arg="pfc1-use" typ="num" syscap="!prestera-ac3">流量类别 1 的当前缓冲区使用量（以字节为单位）。换言之，它表示从该端口接收、并在所有端口上排队的全部数据包的总大小。仅显示启用了 PFC 的流量类别。</ArgTableRow>
<ArgTableRow arg="pfc2-use" typ="num" syscap="!prestera-ac3">流量类别 2 的当前缓冲区使用量（以字节为单位）。换言之，它是指从该端口接收、并已在所有端口上排队的全部数据包的总大小。仅显示已启用 PFC 的流量类别。</ArgTableRow>
<ArgTableRow arg="pfc3-use" typ="num" syscap="!prestera-ac3">流量类别 3 的当前缓冲区使用量（以字节为单位）。换言之，它是指从该端口接收、并已在所有端口上排队的全部数据包的总大小。仅显示已启用 PFC 的流量类别。</ArgTableRow>
<ArgTableRow arg="pfc4-use" typ="num" syscap="!prestera-ac3">流量类别 4 的当前缓冲区使用量（以字节为单位）。换言之，它是指从该端口接收、并已在所有端口上排队的全部数据包的总大小。仅显示已启用 PFC 的流量类别。</ArgTableRow>
<ArgTableRow arg="pfc5-use" typ="num" syscap="!prestera-ac3">流量类别 5 的当前缓冲区使用量（以字节为单位）。换言之，它是指从该端口接收、并已在所有端口上排队的全部数据包的总大小。仅显示已启用 PFC 的流量类别。</ArgTableRow>
<ArgTableRow arg="pfc6-use" typ="num" syscap="!prestera-ac3">流量类别 6 的当前缓冲区使用量（以字节为单位）。换言之，它是指在所有端口上排队、且从该端口接收的数据包的总大小。仅显示已启用 PFC 的流量类别。</ArgTableRow>
<ArgTableRow arg="pfc7-use" typ="num" syscap="!prestera-ac3">流量类别 7 的当前缓冲区使用量（以字节为单位）。换言之，它是指在所有端口上排队、且从该端口接收的数据包的总大小。仅显示已启用 PFC 的流量类别。</ArgTableRow>
<ArgTableRow arg="pfc-paused-tc" typ="multi { array-id, tc: num
 }" syscap="prestera-bc2">应暂停的流量类别列表。将按照此端口设置的定时器定期发送 PFC 暂停帧（XOFF）。</ArgTableRow>
<ArgTableRow arg="pfc-unknown" typ="multi { counter: num
 }" syscap="prestera-bc2">未知的 PFC 帧计数。</ArgTableRow>
<ArgTableRow arg="pfc-rx" typ="multi { counter: num
 }" syscap="prestera-bc2">接收的 PFC 帧数。</ArgTableRow>
<ArgTableRow arg="pfc-tx" typ="num" syscap="prestera-bc2">发送的 PFC 帧数。</ArgTableRow>
<ArgTableRow arg="rx-pause" typ="multi { counter: num
 }" syscap="switch-marvell">接收的暂停帧数。</ArgTableRow>
<ArgTableRow arg="tx-pause" typ="multi { counter: num
 }" syscap="switch-marvell">发送的暂停帧数。</ArgTableRow>
<ArgTableRow arg="tx-queue0-packet" typ="multi { counter: num
 }">通过此端口从队列 0 发送的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-queue0-byte" typ="multi { counter: num
 }">通过此端口从队列 0 发送的字节数。</ArgTableRow>
<ArgTableRow arg="tx-queue1-packet" typ="multi { counter: num
 }">通过此端口从队列 1 发送的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-queue1-byte" typ="multi { counter: num
 }">通过此端口从队列 1 发送的字节数。</ArgTableRow>
<ArgTableRow arg="tx-queue2-packet" typ="multi { counter: num
 }">从队列 2 通过此端口发送的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-queue2-byte" typ="multi { counter: num
 }">从队列 2 通过此端口发送的字节数量。</ArgTableRow>
<ArgTableRow arg="tx-queue3-packet" typ="multi { counter: num
 }">从队列 3 通过此端口发送的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-queue3-byte" typ="multi { counter: num
 }">从队列 3 通过此端口发送的字节数量。</ArgTableRow>
<ArgTableRow arg="tx-queue4-packet" typ="multi { counter: num
 }">从队列 4 经该端口发送的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-queue4-byte" typ="multi { counter: num
 }">从队列 4 经该端口发送的字节数。</ArgTableRow>
<ArgTableRow arg="tx-queue5-packet" typ="multi { counter: num
 }">从队列 5 经该端口发送的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-queue5-byte" typ="multi { counter: num
 }">从队列 5 经该端口发送的字节数。</ArgTableRow>
<ArgTableRow arg="tx-queue6-packet" typ="multi { counter: num
 }">从队列 6 经该端口传输的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-queue6-byte" typ="multi { counter: num
 }">从队列 6 经该端口传输的字节数。</ArgTableRow>
<ArgTableRow arg="tx-queue7-packet" typ="multi { counter: num
 }">从队列 7 经该端口传输的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-queue7-byte" typ="multi { counter: num
 }">从队列 7 经该端口传输的字节数。</ArgTableRow>
<ArgTableRow arg="tx-drop-packet" typ="multi { counter: num
 }">已丢弃的发送数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-byte" typ="multi { counter: num
 }">已丢弃的发送字节总数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue0-packet" typ="multi { counter: num
 }">从队列 0 丢弃的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue0-byte" typ="multi { counter: num
 }">从队列 0 丢弃的字节数量。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue1-packet" typ="multi { counter: num
 }">从队列 1 丢弃的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue1-byte" typ="multi { counter: num
 }">从队列 1 丢弃的字节数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue2-packet" typ="multi { counter: num
 }">从队列 2 丢弃的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue2-byte" typ="multi { counter: num
 }">从队列 2 丢弃的字节数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue3-packet" typ="multi { counter: num
 }">从队列 3 丢弃的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue3-byte" typ="multi { counter: num
 }">从队列 3 丢弃的字节数量。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue4-packet" typ="multi { counter: num
 }">从队列 4 丢弃的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue4-byte" typ="multi { counter: num
 }">从队列 4 丢弃的字节数量。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue5-packet" typ="multi { counter: num
 }">从队列 5 丢弃的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue5-byte" typ="multi { counter: num
 }">从队列 5 丢弃的字节数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue6-packet" typ="multi { counter: num
 }">从队列 6 丢弃的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue6-byte" typ="multi { counter: num
 }">从队列 6 丢弃的字节数。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue7-packet" typ="multi { counter: num
 }">从队列 7 丢弃的数据包数量。</ArgTableRow>
<ArgTableRow arg="tx-drop-queue7-byte" typ="multi { counter: num
 }">从队列 7 丢弃的字节数。</ArgTableRow>
</ArgTable>
