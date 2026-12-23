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
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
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

相邻网桥通过 BPDU 相互发现：指定端口向根端口发送 BPDU。当端口连续三个 Hello 时间未收到 BPDU（Hello 时间为 2 秒时即 6 秒），网桥会认为链路已断开，拓扑随之重新收敛。在某些部署中，可以通过降低 `forward-delay` 来缩短 STP 收敛时间，该参数决定端口在侦听和学习状态中停留的时长。

边缘端口是不接收 BPDU 的端口。它会跳过侦听和学习状态，直接进入转发状态，其他厂商将其称为 PortFast。默认的 `edge=auto` 会自动检测边缘端口：不接收 BPDU 的端口会成为边缘端口。仅在端口后面永远不会有其他网桥时，才手动设置 `edge=yes`，这类端口通常是接入端口。

网桥端口的 `point-to-point` 设置用于告知 STP：该端口是否通过点对点链路连接到另一个网桥，这有助于在故障后加快收敛。使用 `point-to-point=yes` 时，端口会跳过等待链路上其他设备发送 BPDU 的检查。使用 `no` 时，网桥预期链路上有多个设备发送 BPDU。仅当链路上两个网桥之间可能还存在其他设备（例如以太网集线器或无线介质）时，才将其设置为 `no`。使用 `auto` 时，全双工以太网链路会被视为点对点。当 `protocol-mode` 为 `none` 时，该设置不起作用。

### 默认值 {#default-values}

新建网桥和新建网桥端口会获得以下 STP 值：

- 网桥优先级：32768（`0x8000`）。
- 端口优先级：`0x80`。
- 端口路径开销：根据接口速率确定（见下表）。
- BPDU 报文年龄增量：1。
- Hello 时间：2 秒。
- 最大报文年龄（`max-message-age`）：20 秒。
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
With MSTP, the bridge priority in `/interface/bridge` is the bridge priority for the Common and Internal Spanning Tree (CIST). IEEE 802.1Q requires bridge priorities in steps of 4096, and RouterOS ignores the 12 lowest bits of the bridge priority, as with STP and RSTP. An MST instance priority in `/interface/bridge/msti` accepts only values in steps of 4096 (`0x0000`, `0x1000`, `0x2000` ... `0xF000`), and RouterOS rejects other values.
:::

### MSTP regions

MSTP works in groups of bridges called regions. Each region has a regional root bridge, and the regions elect one root bridge between them. Inside a region, MSTP uses the Internal Spanning Tree (IST) to build the topology. Between regions, it uses the Common Spanning Tree (CST). MSTP combines the two into the Common and Internal Spanning Tree (CIST), which holds the topology inside a region and between regions. To the CST, a whole region looks like one virtual bridge, which is why MSTP scales well in large networks.

Bridges are in the same region only when their region configuration matches. BPDUs do not carry the VLAN mappings, which can be large: they carry a computed hash, which the bridge monitor shows as `mst-config-digest`. If a bridge receives a BPDU with a different configuration on a port, MSTP treats that port as a boundary port to another region. These parameters must match for MSTP to consider a BPDU to be from the same region:

- Region name (`region-name`).
- Region revision (`region-revision`).
- VLAN mappings to MST instance IDs (the computed hash).

You can build an MSTP network without regions, but to balance load per VLAN group, a bridge must receive BPDUs from a directly connected bridge with the same region parameters. By default the region name is empty and the region revision is 0. These are valid values, but they must match on all bridges of a region. The bridges of a region must be connected so that they can exchange BPDUs without leaving the region. For example, if a bridge with different region parameters sits between two bridges with the same region parameters, the network has three MSTP regions.

![Nine bridges in three MSTP regions of three bridges each, R1_SW1 to R3_SW3. Dashed lines mark the region borders, where the links between regions end on boundary ports.](/img/77a9b366354f5ae5.webp)

Running all bridges in one MSTP region costs CPU time. PVST(+) creates a spanning tree instance for every VLAN ID in the network, although a network has only a few possible paths. This creates overhead and unnecessary CPU load, does not scale well, and can overload switches with less powerful CPUs. MSTP divides the network into regions: the bridges in a region exchange and process information about the VLANs of that region, and a single spanning tree instance in the background keeps the topology between regions. This approach is more efficient and scales better, so use regions in larger networks to reduce the CPU load.

In a region, you define MST instances to balance load per VLAN group and to elect the regional root bridge for each group. Each region also has a predefined instance, usually called **MSTI0**, the default MST instance. Some parameters apply only to MSTI0. When traffic passes an MSTP bridge, MSTP looks for an MST instance whose VLAN mapping contains the VLAN ID. A VLAN ID that no instance maps falls under MSTI0. RouterOS shows MSTI0 as a dynamic entry with identifier 0 in `/interface/bridge/msti`, with all VLAN IDs that no other instance maps.

:::warning
MSTP requires VLAN filtering on the bridge: RouterOS refuses `protocol-mode=mstp` on a bridge with `vlan-filtering=no`. Make sure that all required VLAN IDs are in `/interface/bridge/vlan`, otherwise the bridge does not forward the traffic, and it can look as if MSTP is misconfigured when the cause is the VLAN filtering configuration.
:::

### MSTP election process

The MSTP election has two parts: inside a region and between regions. An MSTP network always has a regional root bridge (the root bridge inside a region) and a CIST root bridge (the root bridge between regions). You need the regional root bridge to set up load balancing for VLAN groups inside a region. The CIST root decides which ports are alternate or backup ports (inactive) and which are root ports (active).

:::warning
Between regions, MSTP has no load balancing per VLAN group and no separate root port election: it blocks ports between regions in the same way as (R)STP. If the CIST blocks a port inside a region to prevent a loop between regions, the IST can still use that port to balance load per VLAN group inside the region.
:::

Parameters that elect the regional root bridge and the root ports inside a region:

- `priority` in [`/interface/bridge/msti`](../../cli-reference/interface/bridge/msti.md): the MST instance priority, which elects the regional root bridge of the instance.
- `internal-path-cost` in [`/interface/bridge/port`](../../cli-reference/interface/bridge/port.md): the path cost to the regional root bridge for MSTI0, used on root ports inside the region.
- `priority` in [`/interface/bridge/port/mst-override`](../../cli-reference/interface/bridge/port/mst-override.md): the port priority for one MST instance, used on ports of the regional root bridge.
- `internal-path-cost` in `/interface/bridge/port/mst-override`: the port path cost for one MST instance, used on ports of other bridges in the region.

Parameters that elect the CIST root bridge and the CIST root ports:

- `priority` in [`/interface/bridge`](../../cli-reference/interface/bridge.md): the CIST bridge priority, which elects the CIST root bridge.
- `priority` in `/interface/bridge/port`: the CIST port priority, used on the CIST root bridge.
- `path-cost` in `/interface/bridge/port`: the CIST port path cost, used on other bridges.

MSTP compares these parameters in the same order as (R)STP; see the (R)STP election process.

### MST instances

The `/interface/bridge/msti` menu groups VLAN IDs into MST instances, so that each VLAN group inside an MSTP region can have its own regional root bridge. An instance identifier is a number from 1 to 31, and a VLAN ID can belong to only one instance. The `vlan-mapping` setting accepts VLAN ranges and comma-separated values, for example `vlan-mapping=100-115,120`.

The regional root bridge ID of an instance shows the instance priority with the instance identifier added: the regional root of MSTI 2 with priority `0x1000` shows as `0x1002`.

### MST override

The `/interface/bridge/port/mst-override` menu sets the port priority and path cost per MST instance, which selects the path of each VLAN group inside an MSTP region. You can add an entry only when the bridge runs MSTP. RouterOS adds a dynamic entry for each bridge port and MST instance, and your own entry replaces the dynamic one for that port and instance:

- `internal-path-cost` - Path cost of the port for the instance. Set it on ports that face towards the regional root bridge. A lower path cost is preferred.
- `priority` - Port priority for the instance, from `0x00` to `0xF0` in steps of `0x10` (default `0x80`). Set it on ports of the regional root bridge, which face away from it. A lower priority is preferred.

### Check the MSTP status

Monitor the bridge to see the CIST root bridge and the regional root bridge of MSTI0. The monitor also shows `mst-config-digest`, the computed hash of the MST instance identifiers and VLAN mappings. Compare it between bridges to check that they are in the same MSTP region. The following outputs are from a bridge with three ports to another bridge in the same region. MSTI 1 maps VLAN 10, MSTI 2 maps VLAN 20, the other bridge is the CIST root and the regional root of MSTI 2, and an MST override gives `ether7` an internal path cost of 10000 for MSTI 2:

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

Inside a region, `root-path-cost` shows the external path cost to the CIST root, which is 0 when the CIST root is in the same region. The MST instances and their VLAN mappings, with the dynamic MSTI0 entry:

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

Monitor an MST instance to see its regional root bridge and the root port of the instance:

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

The MST override entries, dynamic and configured:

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

Monitor an MST override entry to see the port role for one MST instance, which shows whether you configured root ports and alternate or backup ports as intended. For MSTI 2, `ether7` is the root port because of its lower internal path cost, and `ether6` is an alternate port:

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

This example forwards VLAN 10 and 20 over one path and VLAN 30 and 40 over another path, and sends all other VLAN IDs over one of those paths. It uses MST instances and port path costs in a network of three regions, as the diagram shows.

Each device is named after its region (Rx) and a device number (_x). In a larger network the many links and devices can make MSTP confusing to configure; you can use [The Dude](../../management-tools/dude.md) to design and monitor the topology.

Start by creating a bridge and adding the ports. Create it as an (R)STP bridge without VLAN filtering, so that you do not lose access to the device during the configuration.

On **R1_1**, **R1_3**, **R2_1**, **R2_3**, **R3_1** and **R3_3**:

```ros
/interface/bridge
add name=bridge protocol-mode=rstp vlan-filtering=no
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
add bridge=bridge interface=ether3
add bridge=bridge interface=ether4
```

On **R1_2**, **R2_2** and **R3_2**:

```ros
/interface/bridge
add name=bridge protocol-mode=rstp vlan-filtering=no
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
```

Add the required VLAN IDs to the bridge VLAN table. In this example, each device receives tagged traffic that it balances per VLAN group. On **R1_1**, **R1_3**, **R2_1**, **R2_3**, **R3_1** and **R3_3**:

```ros
/interface/bridge/vlan
add bridge=bridge tagged=ether1,ether2,ether3,ether4 \
    vlan-ids=10,20,30,40
```

On **R1_2**, **R2_2** and **R3_2**:

```ros
/interface/bridge/vlan
add bridge=bridge tagged=ether1,ether2 vlan-ids=10,20,30,40
```

:::warning
Add all required VLAN IDs and ports to the bridge VLAN table. Otherwise the device does not forward all the required VLANs, and you can lose access to it.
:::

Set the same region name for all bridges that belong to one MSTP region. The region revision is optional, but it must match as well. If all bridges had the same region name, they would all be in one MSTP region. This example splits the bridges into three regions of three bridges, to balance load per VLAN group and to show how regions scale. On **R1_1**, **R1_2** and **R1_3**:

```ros
/interface/bridge
set bridge region-name=R1 region-revision=1
```

On the devices of region 2 and region 3, use `region-name=R2` and `region-name=R3`.

Decide which device is the regional root for each VLAN group. In this example, the first device (_1) of each region is the regional root for VLAN 10 and 20, and the third device (_3) is the regional root for VLAN 30 and 40. Create an MST instance for each VLAN group and give it a priority. The MST instance identifier matters only inside a region; other regions can use other identifiers and map them to other VLAN groups.

On **R1_1**, **R2_1** and **R3_1**:

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x1000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x3000 vlan-mapping=30,40
```

On **R1_3**, **R2_3** and **R3_3**:

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x3000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x1000 vlan-mapping=30,40
```

On **R1_2**, **R2_2** and **R3_2**:

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x2000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x2000 vlan-mapping=30,40
```

Enable MSTP and VLAN filtering on **all** devices. MST override entries need a bridge that runs MSTP, so enable it before the next step:

```ros
/interface/bridge
set bridge protocol-mode=mstp vlan-filtering=yes
```

Add an MST override entry for each port and MST instance whose path should differ. For an MST instance to take another path, make the port path cost or priority on that path higher. It does not matter whether you increase or decrease the values, only that in the end one path costs more than the other.

On **R1_1**, **R2_1** and **R3_1**:

```ros
/interface/bridge/port/mst-override
add identifier=2 interface=ether1 internal-path-cost=5
add identifier=2 interface=ether2 internal-path-cost=15
```

On **R1_2**, **R2_2** and **R3_2**:

```ros
/interface/bridge/port/mst-override
add identifier=1 interface=ether1 internal-path-cost=5
add identifier=2 interface=ether2 internal-path-cost=9
```

On **R1_3**, **R2_3** and **R3_3**:

```ros
/interface/bridge/port/mst-override
add identifier=1 interface=ether1 internal-path-cost=9
add identifier=1 interface=ether2 internal-path-cost=5
```

For VLAN 10 and 20 (MSTI 1, regional root on the first device), the third device chooses between `ether1` and `ether2`. The path through `ether1` costs 9 + 5 = 14, the direct path through `ether2` costs 5, so `ether2` becomes the root port of MSTI 1 on the third device and `ether1` an alternate port. For VLAN 30 and 40 (MSTI 2, regional root on the third device), the path through `ether1` of the first device costs 5 + 9 = 14 and the direct path through `ether2` costs 15, so `ether1` becomes the root port of MSTI 2 on the first device.

Next, configure the root ports for MSTI0, which carries all VLANs that no MST instance maps, here all VLANs except 10, 20, 30 and 40. MSTI0 uses the bridge port `internal-path-cost`. This value matters only inside an MSTP region and has no effect outside it. In this example, VLANs without an instance take the same path as VLAN 30 and 40: on the third device, make the direct path to the first device more expensive than the path through the second device. With the default path cost of 20,000 for a gigabit port, the path through the second device costs 40,000.

On **R1_3**, **R2_3** and **R3_3**:

```ros
/interface/bridge/port
set [find where interface=ether2] internal-path-cost=50000
```

The MSTP regions are now configured. Check them before you configure the CIST: on the third device, `/interface/bridge/msti/monitor [find identifier=1]` shows `root-port: ether2`, and on the first device, `/interface/bridge/msti/monitor [find identifier=2]` shows `root-port: ether1`. `/interface/bridge/port/mst-override/monitor` shows the role of each port per MST instance.

Then configure the CIST, which elects the CIST root bridge and the CIST root ports. In this example, the first device of the first region is the CIST root bridge, and the other bridges get higher priorities in case of a failure:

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

On **R1_1**, and on the other devices with the priority from the table:

```ros
/interface/bridge
set bridge priority=0x1000
```

Elect a root port on each bridge. In this example, the root port is the port closest to **R1_1** with the fewest hops. From here, root ports are elected in the same way as in (R)STP.

On **R3_3**:

```ros
/interface/bridge/port
set [find where interface=ether2] path-cost=30
set [find where interface=ether3] path-cost=40
set [find where interface=ether4] path-cost=20
```

On **R1_3** and **R2_3**:

```ros
/interface/bridge/port
set [find where interface=ether2] path-cost=20
set [find where interface=ether3] path-cost=30
```

On **R1_2**:

```ros
/interface/bridge/port
set [find where interface=ether1] path-cost=30
```

`/interface/bridge/monitor bridge` on every device now shows `root-bridge-id` with priority `0x1000` and the MAC address of R1_1.

All bridge, port, MST instance and MST override properties are described in the [`/interface/bridge`](../../cli-reference/interface/bridge.md) CLI reference.
