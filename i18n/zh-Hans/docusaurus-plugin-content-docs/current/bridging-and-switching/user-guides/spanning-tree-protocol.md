---
sidebar_key: "bridging-and-switching/user-guides/spanning-tree-protocol"
sidebar_position: 8
title: "Spanning Tree Protocol"
description: "本页介绍 MikroTik RouterOS 中的 Spanning Tree Protocol（STP），详细说明其如何通过选择根网桥并利用 Bridge Protocol Data Units（BPDUs）优化端口使用来防止网络环路。文中强调，较大型网络应手动配置，并提供用于检查网桥和端口 STP 状态的监控命令。"
tags:
  - 'spanning-tree'
  - 'stp'
  - 'rstp'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/spanning-tree-protocol
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Spanning Tree Protocol（STP）可使具有冗余链路的二层网络免于环路。以环状连接的网桥，或使用多条线缆交叉连接的两个网桥，会形成环路，使同一帧的副本泛洪整个网络。STP 通过选举一个根网桥来解决此问题。同一二层域中的所有网桥都会交换网桥协议数据单元（BPDU），其中包含各自到根网桥路径的信息，随后每个网桥决定使用自己的哪些端口到达根网桥。会形成环路的端口将停止转发，而所有网桥仍能相互可达。IEEE 802.1D（STP 和 RSTP）与 IEEE 802.1Q（MSTP）详细描述了这些协议。

RouterOS 网桥默认运行 RSTP。网桥的 `protocol-mode` 设置用于选择 `stp`、`rstp`、`mstp` 或 `none`。[网桥概览](../../bridging-and-switching.md#spanning-tree-protocol) 说明了如何选择模式，[端口级 STP 设置](../../bridging-and-switching.md#per-port-stp) 则介绍了边缘端口、BPDU guard 和 root guard。

请自行设置每个网桥的优先级、端口优先级和端口路径开销。对于只有一个或两个网桥的网络，默认值已足够；但在更大的网络中，STP 可能选举出非预期的根网桥或根端口，并且当某个网桥发生故障时，网络可能变得不可达。

:::info
RouterOS 网桥不运行 PVST 或其变体。它们将 PVST BPDU（目标 MAC 地址 `01:00:0C:CC:CC:CD`）视为普通组播帧，这些帧会经过网桥转发逻辑，并且可以打标签或不打标签。
:::

## 检查 STP 状态 {#check-the-stp-status}

监控网桥，查看根网桥、根端口和正在使用的计时器：

```ros
[admin@MikroTik] > /interface/bridge/monitor bridge1 once
                  state: enabled
    current-mac-address: 9A:1E:38:CE:B9:74
              bridge-id: 0x8000.9A:1E:38:CE:B9:74
            root-bridge: no
         root-bridge-id: 0x8000.3E:48:C1:4E:89:92
         root-path-cost: 20000
              root-port: ether6
             port-count: 3
  designated-port-count: 0
       topology-changes: 1
   last-topology-change: 6m17s
                max-age: 20s
             hello-time: 2s
          forward-delay: 15s
           fast-forward: no
```

`root-bridge-id` 和 `bridge-id` 的值由网桥优先级和网桥 MAC 地址组成。根网桥没有根端口：它会显示 `root-port: none`，且其所有端口都是指定端口。

监控网桥端口，查看其角色和状态：

```ros
[admin@MikroTik] > /interface/bridge/port/monitor [find interface=ether6] once
               interface: ether6
                  status: in-bridge
                 port-id: 0x80.1
                    role: root-port
               edge-port: no
     edge-port-discovery: yes
     point-to-point-port: yes
            external-fdb: no
            sending-rstp: yes
                learning: yes
              forwarding: yes
        actual-path-cost: 20000
          root-path-cost: 20000
    designated-bridge-id: 0x8000.3E:48:C1:4E:89:92
         designated-cost: 0
      designated-port-id: 0x80.1
  designated-message-age: 0s
      designated-max-age: 20s
              tx-rx-bpdu: 3/189
     discard-transitions: 0
     forward-transitions: 1
                tx-rx-tc: 2/2
        topology-changes: 1
    last-topology-change: 6m17s
              host-moves: 0
```

`designated-bridge-id` 是链路另一端的网桥，即向该端口发送 BPDU 的网桥。仅当该端口直接连接到根桥时，它才等于根桥。同一网桥中被 STP 阻塞的其他端口会显示 `alternate-port` 角色：

```ros
[admin@MikroTik] > /interface/bridge/port/monitor [find interface=ether7] once
                      ;;; blocked by stp
               interface: ether7
                  status: in-bridge
                 port-id: 0x80.2
                    role: alternate-port
               edge-port: no
     edge-port-discovery: yes
     point-to-point-port: yes
            external-fdb: no
            sending-rstp: yes
                learning: no
              forwarding: no
        actual-path-cost: 20000
          root-path-cost: 20000
    designated-bridge-id: 0x8000.3E:48:C1:4E:89:92
         designated-cost: 0
      designated-port-id: 0x80.2
  designated-message-age: 0s
      designated-max-age: 20s
              tx-rx-bpdu: 5/188
     discard-transitions: 1
     forward-transitions: 1
                tx-rx-tc: 0/2
        topology-changes: 0
              host-moves: 0
```

被生成树阻塞的端口会在 `/interface` 和 `/interface/bridge/port` 中带有注释 `blocked by stp`。链路断开时不会显示该注释：

```ros
[admin@MikroTik] > /interface/bridge/port/print
Columns: INTERFACE, BRIDGE, HW, HORIZON, TRUSTED, TRUSTED-RA, TRUSTED-DHCPV6,
         TRUSTED-ARP, TRUSTED-IPSG, FAST-LEAVE, BPDU-GUARD, EDGE,
         POINT-TO-POINT, PVID
# INTERFACE  BRIDGE   HW   HORI  TR  TR  TR  TR  TR  FA  BP  EDGE  POIN  P
0 ether6     bridge1  yes  none  no  no  no  no  no  no  no  auto  auto  1
;;; blocked by stp
1 ether7     bridge1  yes  none  no  no  no  no  no  no  no  auto  auto  1
;;; blocked by stp
2 ether8     bridge1  yes  none  no  no  no  no  no  no  no  auto  auto  1
```

:::warning
将 802.1Q 用作 VLAN EtherType（`ether-type=0x8100`，默认值）的网桥会向 `01:80:C2:00:00:00` 发送 BPDU，STP、RSTP 和 MSTP 均使用该地址。使用 `vlan-filtering=yes` 和 `ether-type=0x88a8`（802.1ad）的网桥会向 `01:80:C2:00:00:08` 发送 BPDU，这两类网桥无法理解彼此的 BPDU。当同一二层网络中的网桥使用不同的 VLAN 协议时，(R/M)STP 无法工作。
:::

## STP 和 RSTP {#stp-and-rstp}

STP 和快速 STP（RSTP）都被广泛使用，但大多数网络已改用 RSTP。STP 最多可能需要 50 秒才能收敛（获知拓扑变化并重新转发流量）。RSTP 可在几秒或更短时间内收敛。请用 RSTP 代替 STP：它更快，并且与 STP 向后兼容。RSTP 更快的一个原因是它的端口状态更少。STP 端口状态：

- **Forwarding** - 端口转发流量、学习 MAC 地址并接收 BPDU。
- **Listening** - 端口不转发流量，也不学习 MAC 地址，但接收 BPDU。
- **Learning** - 端口不转发流量，但学习 MAC 地址。
- **Blocking** - 端口因造成环路而被阻塞，但接收 BPDU。
- **Disabled** - 端口已禁用或处于非活动状态。

RSTP 将 disabled、listening 和 blocking 状态替换为一个状态：**Discarding**。端口监视器在 `learning` 和 `forwarding` 字段中显示该状态：

- **Forwarding** - 端口转发流量、学习 MAC 地址并接收 BPDU（`forwarding: yes`）。
- **Learning** - 端口不转发流量，但学习 MAC 地址（`learning: yes`）。
- **Discarding** - 端口不转发流量，也不学习 MAC 地址，但接收 BPDU（`forwarding: no`）。

STP 主要通过端口状态来描述端口。生成树算法根据根桥、根端口和指定端口决定端口是转发还是阻塞流量，但 STP 不会为阻塞端口分配角色：它将所有阻塞端口同等对待，不会将它们标记为备份。RSTP 为每个端口分配明确的角色，并使用 alternate 和 backup 角色表示备份路径。RSTP 端口角色：

- **根端口**：到根网桥路径开销最低（最优）的端口。除根网桥外，每个网桥都有一个根端口。
- **指定端口**：向根网桥之外、朝下游设备转发流量的端口。
- **替代端口**：朝向根网桥但不转发流量的端口。当根端口故障时，它提供通往根网桥的备用路径。
- **备份端口**：远离根网桥且不转发流量的端口。它是同一网段上指定端口的备份。
- **禁用端口**：已禁用或未激活的端口。

相邻网桥通过 BPDU 相互发现：指定端口向根端口发送 BPDU。根网桥在其 BPDU 中通告生成树定时器，其他网桥使用从根网桥学习到的 Hello 时间、最大消息年龄和转发延迟，而不是自身配置的值。在应作为根网桥的网桥上配置 `hello-time`（1 至 10 秒，默认 2 秒）、`max-message-age` 和 `forward-delay`。当端口连续三个 Hello 时间（Hello 时间为 2 秒时即 6 秒）未收到 BPDU 时，网桥认为链路已断开，拓扑重新收敛。在某些部署中，可通过降低 `forward-delay` 来缩短 STP 收敛时间；该参数决定端口在侦听和学习状态中停留的时长。

边缘端口是不接收 BPDU 的端口。它会跳过侦听和学习状态，直接进入转发状态，其他厂商将其称为 PortFast。默认的 `edge=auto` 会自动检测边缘端口：不接收 BPDU 的端口会成为边缘端口。仅在端口后面永远不会有其他网桥时，才手动设置 `edge=yes`，这类端口通常是接入端口。

网桥端口的 `point-to-point` 设置用于告知 STP：该端口是否通过点对点链路连接到另一个网桥，这有助于在故障后加快收敛。使用 `point-to-point=yes` 时，端口会跳过等待链路上其他设备发送 BPDU 的检查。使用 `no` 时，网桥预期链路上有多个设备发送 BPDU。仅当链路上两个网桥之间可能还存在其他设备（例如以太网集线器或无线介质）时，才将其设置为 `no`。使用 `auto` 时，全双工以太网链路会被视为点对点。当 `protocol-mode` 为 `none` 时，该设置不起作用。

### 默认值 {#default-values}

新建网桥和新建网桥端口会获得以下 STP 值：

- 网桥优先级：32768（`0x8000`）。
- 端口优先级：`0x80`。
- 端口路径开销：基于接口速率（见下表）。
- BPDU 消息年龄增量：1。
- Hello 时间（`hello-time`）：2 秒，可配置为 1 至 10 秒。
- 最大消息年龄（`max-message-age`）：20 秒。
- 转发延迟（`forward-delay`）：15 秒。

网桥设置 `port-cost-mode`（默认 `long`，或 `short`）会根据接口速率，为网桥端口选择自动的 `path-cost` 和 `internal-path-cost` 值。它不会更改已手动设置 `path-cost` 或 `internal-path-cost` 的端口。部分数据速率对应的路径开销如下（中间速率按比例计算）：

| Data rate | Long | Short |
| :-- | --: | --: |
| 10 Mbps | 2,000,000 | 100 |
| 100 Mbps | 200,000 | 19 |
| 1 Gbps | 20,000 | 4 |
| 10 Gbps | 2,000 | 2 |
| 25 Gbps | 800 | 1 |
| 40 Gbps | 500 | 1 |
| 50 Gbps | 400 | 1 |
| 100 Gbps | 200 | 1 |

绑定接口的 `path-cost` 取其成员端口中的最高值；绑定的总速率不会改变该值。虚拟接口（VLAN、EoIP、VXLAN）以及 wifi、wireless 和 60 GHz 接口，在 long 模式下 `path-cost` 为 20,000，在 short 模式下为 10。动态加入网桥的接口（wifi、wireless、PPP、VPLS）也默认在 long 模式下为 20,000，在 short 模式下为 10，但将其加入网桥的服务可以设置其他值，例如 CAPsMAN 的 `datapath.bridge-cost` 设置。

BPDU 的年龄每经过一个网桥就增加 1，因为 RouterOS 使用 1 作为消息年龄增量。因此，一个 BPDU 能经过的网桥数量取决于 `max-message-age` 允许的值，默认是 20。第 20 个网桥之后的网桥会丢弃该 BPDU，并自身成为根网桥。当 `max-message-age=20` 时，很难预测第 21 个网桥上的哪些端口会成为指定端口，这可能会导致流量无法正确转发。

:::warning
如果使用网桥过滤规则，请允许目标 MAC 地址为 `01:80:C2:00:00:00` 的数据包。这些数据包携带 STP 所需的 BPDU。
:::

### 选举过程 {#election-process}

要正确配置 STP，需要了解网桥如何选举根网桥和根端口，以及它们按什么顺序比较哪些参数。根网桥是具备以下条件的网桥：

1. 最低的网桥优先级。
2. 最低的网桥 MAC 地址。

其余网桥按以下顺序比较并选举根端口：

1. 根路径开销（最低）。
2. 网桥标识符（最低）。
3. 网桥端口 ID（最低）。

网桥首先比较其各端口上的根路径开销。若两个或更多端口的根路径开销相同，则比较各端口上上游网桥的网桥标识符，连接到最小网桥标识符的端口即成为根端口。若两个或更多端口看到相同的网桥标识符，则比较上游网桥的网桥端口 ID。

选举中涉及的参数：

- 根路径开销：根桥的根路径开销为 0。对于其他任何网桥，它等于通往根桥的最低开销路径上各端口路径开销之和。在 `/interface/bridge/port` 中使用 `path-cost` 设置本地端口路径开销。
- 网桥标识符：网桥优先级和网桥 MAC 地址。在 `/interface/bridge` 中使用 `priority` 设置优先级。
- 网桥端口 ID：网桥端口优先级和一个唯一端口号。添加端口时，网桥会分配该编号，且无法更改。WinBox 在网桥端口列表的 **端口 ID** 列中显示端口 ID，`/interface/bridge/port/monitor` 将其显示为 `port-id`。在 `/interface/bridge/port` 中使用 `priority` 设置端口优先级。

将路径开销和优先级应用到正确的端口：

- **路径开销**影响朝向根桥的端口。根桥端口上的路径开销不起作用。
- **端口优先级**影响背向根桥的端口。
- **网桥标识符**不影响网桥自身的根端口选举。它影响下游网桥的根端口选举。

:::warning 网桥优先级兼容性
按照 IEEE 802.1Q 的要求，仅使用 4096 步进的网桥优先级：`0, 4096, 8192, 12288, 16384, 20480, 24576, 28672, 32768, 36864, 40960, 45056, 49152, 53248, 57344, 61440`。RouterOS 接受 0 到 65535 之间的任意网桥优先级，但在所有协议模式下都会忽略最低 12 位，并为网桥添加注释 `bridge priority 12 lowest bits are ignored`。两个网桥分别设置为 `0x1400` 和 `0x1800` 时，都会使用 `0x1000`，因此由它们的 MAC 地址决定哪一个成为根桥。十六进制表示法便于书写有效值：0 为 `0x0000`，4096 为 `0x1000`，8192 为 `0x2000`，依此类推直到 `0xF000`。
:::

### 根路径开销示例 {#root-path-cost-example}

![Four bridges in a ring: SW1 with bridge priority 0x1000 is connected to SW2 and SW3, and SW2 and SW3 are both connected to SW4. Each port is labelled with its path cost, and the SW2 to SW4 link is blocked.](/img/3683697e750a8f2f.webp)

本示例说明根路径开销的工作方式。SW1 成为根桥，因为它的优先级最低，为 `0x1000`。其他每台网桥都会计算到根桥的路径开销：其自身端口上配置的路径开销加上相邻网桥通告的根路径开销。

- **SW1**：作为根桥，它向相邻网桥通告的根路径开销为 0，尽管其端口的路径开销为 10。
- **SW2**：`ether1` 的根路径开销为 0 + 25 = **25**。经由 `ether2` 的路径开销为 10 + 10 + 10 + 0 = **30**。
- **SW3**：`ether2` 的根路径开销为 0 + 10 = **10**。经由 `ether4` 的路径开销为 10 + 5 + 25 + 0 = **40**。
- **SW4**：`ether1` 的根路径开销为 0 + 25 + 5 = **30**。经由 `ether4` 的路径开销为 10 + 10 + 0 = **20**。

根路径开销最低的端口成为根端口。STP 拓扑中的每台网桥都需要一条通往根桥的路径。当各网桥都找到其最佳路径后，STP 会阻塞冗余路径，此处为 SW2 与 SW4 之间的链路。

:::warning
可以在根网桥上配置路径开销，但只有在网桥失去根状态时才会生效。
:::

### STP 示例 {#stp-example}

![Four bridges: SW1 (priority 0x1000) has two links each to SW2 (0x2000) and SW3 (0x3000), and both connect to SW4 (0x4000). ServerA connects to SW1 ether5 and ServerB to SW4 ether3. SW1 port priorities and SW4 path costs are labelled.](/img/4c8bc04b481c916d.webp)

本示例在 ServerA 与 ServerB 之间实现二层冗余。连接到既不是网桥、也不运行 (R)STP 的设备的端口为边缘端口：此处为连接 ServerA 和 ServerB 的端口。SW1 为根网桥，SW2 和 SW3 各有两条链路连接到它，SW4 同时连接到 SW2 和 SW3。

SW1 的配置：

```ros
/interface/bridge
add name=bridge priority=0x1000
/interface/bridge/port
add bridge=bridge interface=ether1 priority=0x60
add bridge=bridge interface=ether2 priority=0x50
add bridge=bridge interface=ether3 priority=0x40
add bridge=bridge interface=ether4 priority=0x30
add bridge=bridge interface=ether5
```

SW2 的配置：

```ros
/interface/bridge
add name=bridge priority=0x2000
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
add bridge=bridge interface=ether3
```

SW3 的配置：

```ros
/interface/bridge
add name=bridge priority=0x3000
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
add bridge=bridge interface=ether3
```

SW4 的配置：

```ros
/interface/bridge
add name=bridge priority=0x4000
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2 path-cost=40000
add bridge=bridge interface=ether3
```

SW1 是根网桥，因为它的网桥优先级最低。SW2 和 SW3 通过 `ether1` 和 `ether2` 连接到根网桥，并通过 `ether3` 连接到 SW4。SW2 到 SW1 的两条链路具有相同的根路径开销和相同的上游网桥，因此由上游端口优先级决定：SW1 的 `ether2`（`0x50`）优先于 `ether1`（`0x60`），SW2 选举 `ether2` 作为其根端口。SW3 以相同方式选举 `ether2`，因为 SW1 的 `ether4` 优先级更低（`0x30`）。在 SW4 上，千兆端口默认的路径开销为 20,000，因此 `path-cost=40000` 使经由 `ether2` 的路径开销更高，SW4 选举 `ether1` 作为其根端口。

所有网桥正常工作时，来自 ServerA 的流量经 SW1 `ether2`、SW2 和 SW4 流向 ServerB。如果 SW1 发生故障，SW2 将成为根网桥，因为其优先级次低。各网桥的端口角色如下：

- **根端口**：SW2 `ether2`、SW3 `ether2`、SW4 `ether1`。
- **替代端口**：SW2 `ether1`、SW3 `ether1`、SW4 `ether2`。
- **指定端口**：SW1 `ether1`、`ether2`、`ether3`、`ether4` 和 `ether5`，SW2 `ether3`、SW3 `ether3`、SW4 `ether3`。

## 多重 Spanning Tree Protocol {#multiple-spanning-tree-protocol}

Multiple Spanning Tree Protocol（MSTP）可在多个 VLAN 间保持拓扑无环。它还提供二层冗余，并可按 VLAN 分担负载，因为不同 VLAN 可以走不同路径。MSTP 的工作方式与 (R)STP 十分相似，大多数 (R)STP 概念也适用于它。使用 MSTP 前应先理解 (R)STP，设计 MSTP 网络时请考虑以下各节中的差异。

使用 (R)STP 时，网桥会在其所有端口上发送 BPDUs 以查找环路，并在端口会导致环路时停止这些端口转发。仅存在于单个 VLAN 内部的环路可能一直无法被检测到。某些 STP 变体为每个 VLAN 运行一个 STP 实例（PVST），这会消耗大量 CPU 时间。其他变体则为所有 VLAN 运行单个实例（Common Spanning Tree，CST），无法按 VLAN 或 VLAN 组分担负载。MSTP 通过 MST 实例（MSTIs）解决这两个问题。每个 MSTI 覆盖一组 VLAN（VLAN 映射），并可拥有自己的根网桥和路径。将多个 VLAN 归入一个实例，以减少每次拓扑变化消耗的 CPU 时间。

:::danger
使用 MSTP 时，`/interface/bridge` 中的网桥优先级即公共内部生成树（CIST）的网桥优先级。IEEE 802.1Q 要求网桥优先级以 4096 为步长，并且与 STP 和 RSTP 一样，RouterOS 会忽略网桥优先级中最低的 12 位。`/interface/bridge/msti` 中的 MST 实例优先级只接受 4096 的步长值（`0x0000`、`0x1000`、`0x2000` ... `0xF000`），其他值会被 RouterOS 拒绝。
:::

### MSTP 区域 {#mstp-regions}

MSTP 以称为区域（region）的网桥分组方式工作。每个区域都有一个区域根网桥，各区域之间再选举出一个根网桥。在区域内部，MSTP 使用内部生成树（IST）构建拓扑；在区域之间，则使用公共生成树（CST）。MSTP 将两者合并为公共内部生成树（CIST），由它承载区域内部和区域之间的拓扑。对于 CST 而言，整个区域看起来就像一个虚拟网桥，这正是 MSTP 在大型网络中扩展性良好的原因。

只有当网桥的区域配置一致时，它们才属于同一区域。BPDU 不携带 VLAN 映射（这些映射可能很大），而是携带一个计算得出的哈希值，网桥监视器将其显示为 `mst-config-digest`。如果某个网桥在某个端口上收到配置不同的 BPDU，MSTP 会将该端口视为通往其他区域的边界端口。要让 MSTP 判定 BPDU 来自同一区域，以下参数必须一致：

- 区域名称（`region-name`）。
- 区域修订版本（`region-revision`）。
- 到 MST 实例 ID 的 VLAN 映射（计算出的哈希）。

可以不划分区域构建 MSTP 网络，但若要按 VLAN 组均衡负载，网桥必须从直连的、具有相同区域参数的网桥接收 BPDU。默认情况下区域名称为空，区域修订版本为 0。这些是有效值，但必须在一个区域的所有网桥上保持一致。一个区域内的网桥必须相互连通，以便在不离开该区域的情况下交换 BPDU。例如，若一个具有不同区域参数的网桥位于两个具有相同区域参数的网桥之间，则该网络包含三个 MSTP 区域。

![Nine bridges in three MSTP regions of three bridges each, R1_SW1 to R3_SW3. Dashed lines mark the region borders, where the links between regions end on boundary ports.](/img/77a9b366354f5ae5.webp)

让所有网桥运行在同一个 MSTP 区域中会消耗 CPU 时间。PVST(+) 会为网络中的每个 VLAN ID 创建一个生成树实例，而网络实际上只有少数几条可用路径。这带来了额外开销和不必要的 CPU 负载，可扩展性差，并且可能使 CPU 性能较弱的交换机过载。MSTP 将网络划分为多个区域：区域内的网桥交换并处理该区域 VLAN 的相关信息，后台的单个生成树实例则维护区域之间的拓扑。这种方式效率更高、可扩展性更好，因此在较大网络中使用区域可降低 CPU 负载。

在一个区域内，可定义 MST 实例，以按 VLAN 组均衡负载并为每个组选举区域根网桥。每个区域还有一个预定义的实例，通常称为 **MSTI0**，即默认 MST 实例。某些参数仅适用于 MSTI0。当流量经过 MSTP 网桥时，MSTP 会查找 VLAN 映射中包含该 VLAN ID 的 MST 实例。未被任何实例映射的 VLAN ID 归属于 MSTI0。RouterOS 在 `/interface/bridge/msti` 中将 MSTI0 显示为标识符为 0 的动态条目，其中包含所有未被其他实例映射的 VLAN ID。

:::warning
MSTP 要求网桥启用 VLAN 过滤：当网桥的 `vlan-filtering=no` 时，RouterOS 会拒绝设置 `protocol-mode=mstp`。请确保所有必需的 VLAN ID 都已加入 `/interface/bridge/vlan`，否则网桥不会转发流量，此时看起来像是 MSTP 配置错误，实际原因却是 VLAN 过滤配置。
:::

### MSTP 选举过程 {#mstp-election-process}

MSTP 选举分为两部分：区域内部和区域之间。MSTP 网络始终有一个区域根网桥（区域内的根网桥）和一个 CIST 根网桥（区域之间的根网桥）。要在一个区域内为各 VLAN 组设置负载均衡，需要使用区域根网桥。CIST 根网桥决定哪些端口是替代端口或备份端口（非活动），哪些端口是根端口（活动）。

:::warning
在区域之间，MSTP 不会按 VLAN 组进行负载均衡，也没有单独的根端口选举：它阻塞区域间端口的方式与 (R)STP 相同。如果 CIST 为了阻止区域之间的环路而阻塞了区域内的某个端口，IST 仍可使用该端口在区域内按 VLAN 组进行负载均衡。
:::

用于选举区域根网桥和区域内根端口的参数：

- [`/interface/bridge/msti`](../../cli-reference/interface/bridge/msti.md) 中的 `priority`：MST 实例优先级，用于选举该实例的区域根网桥。
- [`/interface/bridge/port`](../../cli-reference/interface/bridge/port.md) 中的 `internal-path-cost`：MSTI0 到区域根网桥的路径开销，用于区域内的根端口。
- [`/interface/bridge/port/mst-override`](../../cli-reference/interface/bridge/port/mst-override.md) 中的 `priority`：单个 MST 实例的端口优先级，用于区域根网桥的端口。
- `/interface/bridge/port/mst-override` 中的 `internal-path-cost`：单个 MST 实例的端口路径开销，用于区域内其他网桥的端口。

用于选举 CIST 根网桥和 CIST 根端口的参数：

- [`/interface/bridge`](../../cli-reference/interface/bridge.md) 中的 `priority`：CIST 网桥优先级，用于选举 CIST 根网桥。
- `/interface/bridge/port` 中的 `priority`：CIST 端口优先级，用于 CIST 根网桥。
- `/interface/bridge/port` 中的 `path-cost`：CIST 端口路径开销，用于其他网桥。

MSTP 按与 (R)STP 相同的顺序比较这些参数；参见 (R)STP 选举过程。

### MST 实例 {#mst-instances}

`/interface/bridge/msti` 菜单将 VLAN ID 归入 MST 实例，以便 MSTP 区域内的每个 VLAN 组都能拥有自己的区域根网桥。实例标识符是 1 到 31 的数字，并且一个 VLAN ID 只能属于一个实例。`vlan-mapping` 设置接受 VLAN 范围和逗号分隔的值，例如 `vlan-mapping=100-115,120`。

实例的区域根网桥 ID 为实例优先级加上实例标识符：优先级为 `0x1000` 的 MSTI 2 区域根显示为 `0x1002`。

### MST 覆盖 {#mst-override}

`/interface/bridge/port/mst-override` 菜单按 MST 实例设置端口优先级和路径开销，用于选择 MSTP 区域内每个 VLAN 组的路径。仅当网桥运行 MSTP 时才能添加条目。RouterOS 会为每个网桥端口和 MST 实例添加动态条目，而自行添加的条目会替换该端口和实例对应的动态条目：

- `internal-path-cost` - 该实例下端口的路径开销。在朝向区域根网桥的端口上设置。路径开销越低越优先。
- `priority` - 该实例下的端口优先级，取值从 `0x00` 到 `0xF0`，步长为 `0x10`（默认 `0x80`）。在区域根网桥的端口上设置，这些端口背向根网桥。优先级越低越优先。

### 检查 MSTP 状态 {#check-the-mstp-status}

监控网桥，查看 CIST 根网桥和 MSTI0 的区域根网桥。监控器还会显示 `mst-config-digest`，即 MST 实例标识符和 VLAN 映射的计算哈希值。在各网桥之间比较该值，以检查它们是否位于同一 MSTP 区域。以下输出来自同一区域中一台通过三个端口连接到另一台网桥的网桥。MSTI 1 映射 VLAN 10，MSTI 2 映射 VLAN 20，另一台网桥是 CIST 根，并且是 MSTI 2 的区域根，而一项 MST 覆盖设置将 `ether7` 在 MSTI 2 中的内部路径开销设为 10000：

```ros
[admin@MikroTik] > /interface/bridge/monitor bridge1 once
                    state: enabled
      current-mac-address: 9A:1E:38:CE:B9:74
                bridge-id: 0x8000.9A:1E:38:CE:B9:74
              root-bridge: no
           root-bridge-id: 0x8000.3E:48:C1:4E:89:92
  regional-root-bridge-id: 0x8000.3E:48:C1:4E:89:92
           root-path-cost: 0
                root-port: ether6
               port-count: 3
    designated-port-count: 0
         topology-changes: 3
     last-topology-change: 12s
                  max-age: 20s
               hello-time: 2s
            forward-delay: 15s
        mst-config-digest: 9357ebb7a8d74dd5fef4f2bab50531aa
             fast-forward: no
```

在一个区域内，`root-path-cost` 显示到 CIST 根的外部路径开销，当 CIST 根位于同一区域时该值为 0。MST 实例及其 VLAN 映射，以及动态 MSTI0 条目：

```ros
[admin@MikroTik] > /interface/bridge/msti/print
Flags: D - DYNAMIC
Columns: BRIDGE, IDENTIFIER, PRIORITY, VLAN-MAPPING
#   BRIDGE   IDENTIFIER  PRIORITY  VLAN-MAPPING
0 D bridge1           0  0x8000    1-9
                                   11-19
                                   21-4094
1   bridge1           1  0x1000    10
2   bridge1           2  0x8000    20
```

监控某个 MST 实例，以查看其区域根网桥和该实例的根端口：

```ros
[admin@MikroTik] > /interface/bridge/msti/monitor [find identifier=2] once
                    state: enabled
               identifier: 2
      current-mac-address: 9A:1E:38:CE:B9:74
                bridge-id: 0x8000.9A:1E:38:CE:B9:74
              root-bridge: no
  regional-root-bridge-id: 0x1002.3E:48:C1:4E:89:92
           root-path-cost: 0
                root-port: ether7
               port-count: 3
    designated-port-count: 0
         topology-changes: 1
     last-topology-change: 12s
```

MST 覆盖条目（动态和已配置）：

```ros
[admin@MikroTik] > /interface/bridge/port/mst-override/print
Flags: D - DYNAMIC
Columns: INTERFACE, IDENTIFIER, INTERNAL-PATH-COST
#   INTERFACE  IDENTIFIER  INTERNAL-PATH-COST
0 D ether8              1
1 D ether7              1
2 D ether6              1
3 D ether8              2
4 D ether6              2
5   ether7              2               10000
```

监控 MST 覆盖条目以查看某个 MST 实例的端口角色，从而确认根端口以及替代端口或备份端口是否已按预期配置。对于 MSTI 2，`ether7` 因其内部路径开销较低而成为根端口，`ether6` 则是替代端口：

```ros
[admin@MikroTik] > /interface/bridge/port/mst-override/monitor [find interface=ether7 identifier=2] once
                       port: ether7
                     status: in-bridge
                 identifier: 2
                    port-id: 0x80.2
                       role: root-port
                   learning: yes
                 forwarding: yes
    internal-root-path-cost: 10000
       designated-bridge-id: 0x1002.3E:48:C1:4E:89:92
   designated-internal-cost: 0
         designated-port-id: 0x80.2
  designated-remaining-hops: 20
                 tx-rx-bpdu: 11/9
        discard-transitions: 0
        forward-transitions: 1
                   tx-rx-tc: 2/2
           topology-changes: 1
       last-topology-change: 12s
```

```ros
[admin@MikroTik] > /interface/bridge/port/mst-override/monitor [find interface=ether6 identifier=2] once
                       port: ether6
                     status: in-bridge
                 identifier: 2
                    port-id: 0x80.1
                       role: alternate-port
                   learning: no
                 forwarding: no
    internal-root-path-cost: 20000
       designated-bridge-id: 0x1002.3E:48:C1:4E:89:92
   designated-internal-cost: 0
         designated-port-id: 0x80.1
  designated-remaining-hops: 20
                 tx-rx-bpdu: 11/10
        discard-transitions: 0
        forward-transitions: 0
                   tx-rx-tc: 0/4
           topology-changes: 0
```

### MSTP 示例 {#mstp-example}

![Nine bridges in three regions: R1_1, R1_2, R1_3 (region 1), R2_1, R2_2, R2_3 (region 2) and R3_1, R3_2, R3_3 (region 3), with labelled ports ether1 to ether4. Green arrows show the path of VLAN 10 and 20, blue arrows the path of VLAN 30 and 40.](/img/27652a7629c4268f.webp)

本示例将 VLAN 10 和 20 沿一条路径转发，将 VLAN 30 和 40 沿另一条路径转发，并将其他所有 VLAN ID 通过其中一条路径发送。它在一个包含三个区域的网络中使用 MST 实例和端口路径开销，如示意图所示。

每台设备都以其区域（Rx）和设备编号（_x）命名。在较大的网络中，大量链路和设备可能会使 MSTP 的配置变得复杂；你可以使用 [The Dude](../../management-tools/dude.md) 来设计和监控拓扑。

首先创建网桥并添加端口。将其创建为不使用 VLAN 过滤的 (R)STP 网桥，以免在配置过程中失去对设备的访问。

在 **R1_1**、**R1_3**、**R2_1**、**R2_3**、**R3_1** 和 **R3_3** 上：

```ros
/interface/bridge
add name=bridge protocol-mode=rstp vlan-filtering=no
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
add bridge=bridge interface=ether3
add bridge=bridge interface=ether4
```

在 **R1_2**、**R2_2** 和 **R3_2** 上：

```ros
/interface/bridge
add name=bridge protocol-mode=rstp vlan-filtering=no
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
```

将所需的 VLAN ID 添加到网桥 VLAN 表。在本示例中，每台设备接收带标签的流量，并按 VLAN 组进行负载均衡。在 **R1_1**、**R1_3**、**R2_1**、**R2_3**、**R3_1** 和 **R3_3** 上：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=ether1,ether2,ether3,ether4 \
    vlan-ids=10,20,30,40
```

在 **R1_2**、**R2_2** 和 **R3_2** 上：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=ether1,ether2 vlan-ids=10,20,30,40
```

:::warning
将所有必需的 VLAN ID 和端口添加到网桥 VLAN 表。否则设备不会转发所有必需的 VLAN，并且可能失去对设备的访问。
:::

为属于同一 MSTP 区域的所有网桥设置相同的区域名称。区域修订版本为可选项，但也必须一致。如果所有网桥使用相同的区域名称，它们就会处于同一个 MSTP 区域中。本示例将网桥划分为三个区域，每个区域三个网桥，以按 VLAN 组均衡负载，并展示区域如何扩展。在 **R1_1**、**R1_2** 和 **R1_3** 上：

```ros
/interface/bridge
set bridge region-name=R1 region-revision=1
```

在区域 2 和区域 3 的设备上，使用 `region-name=R2` 和 `region-name=R3`。

确定哪台设备是每个 VLAN 组的区域根。在本示例中，每个区域的第一台设备（_1）是 VLAN 10 和 20 的区域根，第三台设备（_3）是 VLAN 30 和 40 的区域根。为每个 VLAN 组创建 MST 实例并为其设置优先级。MST 实例标识符仅在区域内有效；其他区域可以使用其他标识符，并将其映射到其他 VLAN 组。

在 **R1_1**、**R2_1** 和 **R3_1** 上：

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x1000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x3000 vlan-mapping=30,40
```

在 **R1_3**、**R2_3** 和 **R3_3** 上：

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x3000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x1000 vlan-mapping=30,40
```

在 **R1_2**、**R2_2** 和 **R3_2** 上：

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x2000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x2000 vlan-mapping=30,40
```

在**所有**设备上启用 MSTP 和 VLAN 过滤。MST 覆盖条目需要运行 MSTP 的网桥，因此请在下一步之前启用：

```ros
/interface/bridge
set bridge protocol-mode=mstp vlan-filtering=yes
```

对于路径应当不同的每个端口和 MST 实例，分别添加一条 MST 覆盖条目。要让某个 MST 实例改用另一条路径，需要提高该路径上端口的路径开销或优先级。增大还是减小数值都可以，只要最终一条路径的开销高于另一条即可。

在 **R1_1**、**R2_1** 和 **R3_1** 上：

```ros
/interface/bridge/port/mst-override
add identifier=2 interface=ether1 internal-path-cost=5
add identifier=2 interface=ether2 internal-path-cost=15
```

在 **R1_2**、**R2_2** 和 **R3_2** 上：

```ros
/interface/bridge/port/mst-override
add identifier=1 interface=ether1 internal-path-cost=5
add identifier=2 interface=ether2 internal-path-cost=9
```

在 **R1_3**、**R2_3** 和 **R3_3** 上：

```ros
/interface/bridge/port/mst-override
add identifier=1 interface=ether1 internal-path-cost=9
add identifier=1 interface=ether2 internal-path-cost=5
```

对于 VLAN 10 和 20（MSTI 1，区域根位于第一台设备），第三台设备在 `ether1` 和 `ether2` 之间选择。经 `ether1` 的路径开销为 9 + 5 = 14，经 `ether2` 的直接路径开销为 5，因此 `ether2` 成为第三台设备上 MSTI 1 的根端口，而 `ether1` 成为替代端口。对于 VLAN 30 和 40（MSTI 2，区域根位于第三台设备），经第一台设备 `ether1` 的路径开销为 5 + 9 = 14，经 `ether2` 的直接路径开销为 15，因此 `ether1` 成为第一台设备上 MSTI 2 的根端口。

接下来，为 MSTI0 配置根端口，MSTI0 承载所有未映射到任何 MST 实例的 VLAN，此处为除 10、20、30 和 40 之外的所有 VLAN。MSTI0 使用网桥端口的 `internal-path-cost`。该值仅在 MSTP 区域内有意义，在区域外无效。在此示例中，未关联实例的 VLAN 采用与 VLAN 30 和 40 相同的路径：在第三台设备上，使得到第一台设备的直接路径开销高于经第二台设备的路径。千兆端口的默认路径开销为 20,000，因此经第二台设备的路径开销为 40,000。

在 **R1_3**、**R2_3** 和 **R3_3** 上：

```ros
/interface/bridge/port
set [find where interface=ether2] internal-path-cost=50000
```

MSTP 区域现已配置完成。在配置 CIST 之前检查这些区域：在第三台设备上，`/interface/bridge/msti/monitor [find identifier=1]` 显示 `root-port: ether2`；在第一台设备上，`/interface/bridge/msti/monitor [find identifier=2]` 显示 `root-port: ether1`。`/interface/bridge/port/mst-override/monitor` 显示每个端口在各 MST 实例中的角色。

然后配置 CIST，由 CIST 选举 CIST 根桥和 CIST 根端口。在本示例中，第一个区域的第一个设备是 CIST 根桥，其他网桥在发生故障时会获得更高的优先级：

| Device | Bridge priority |
| :-- | :-- |
| R1_1 | `0x1000` |
| R1_2 | `0x2000` |
| R1_3 | `0x3000` |
| R2_1 | `0x4000` |
| R2_2 | `0x5000` |
| R2_3 | `0x6000` |
| R3_1 | `0x7000` |
| R3_2 | `0x8000` |
| R3_3 | `0x9000` |

在 **R1_1** 上，以及在表中具有相应优先级的其他设备上：

```ros
/interface/bridge
set bridge priority=0x1000
```

在每个网桥上选举一个根端口。在本示例中，根端口是距离 **R1_1** 最近且跳数最少的端口。接下来，根端口的选举方式与 (R)STP 相同。

在 **R3_3** 上：

```ros
/interface/bridge/port
set [find where interface=ether2] path-cost=30
set [find where interface=ether3] path-cost=40
set [find where interface=ether4] path-cost=20
```

在 **R1_3** 和 **R2_3** 上：

```ros
/interface/bridge/port
set [find where interface=ether2] path-cost=20
set [find where interface=ether3] path-cost=30
```

在 **R1_2** 上：

```ros
/interface/bridge/port
set [find where interface=ether1] path-cost=30
```

`/interface/bridge/monitor bridge` 现在在每台设备上都会显示 `root-bridge-id`，其优先级为 `0x1000`，并显示 R1_1 的 MAC 地址。

所有网桥、端口、MST 实例和 MST 覆盖属性均在 [`/interface/bridge`](../../cli-reference/interface/bridge.md) CLI 参考中说明。
