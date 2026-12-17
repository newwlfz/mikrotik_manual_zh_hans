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
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T15:14:54.193Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

---

Spanning Tree Protocol 的目的在于：在拥有冗余链路的同时，能够创建无环的二层拓扑。在连接多个网桥或仅交叉连接网桥端口时，可能会产生网络环路，严重影响网络的稳定性。Spanning Tree Protocol 通过引入根网桥（root bridge）的概念来解决这一问题。同一二层域内的所有网桥都会交换通往根网桥的最短路径信息。随后，每个网桥会协商使用哪些端口到达根网桥。这种信息交换借助网桥协议数据单元（BPDU）完成。STP 会为每个网桥禁用某些端口以避免环路，同时仍确保所有网桥之间能够通信。有关该协议的深入说明，请参阅 IEEE 802.1D。

作为最佳实践，始终建议手动设置每个网桥的优先级（priority）、端口优先级（port priority）和端口路径开销（port path cost），以确保二层功能始终正常。对于由 1 到 2 台启用了 (R/M)STP 的网桥组成的网络，将 STP 相关值保留为默认值是可以接受的，但对于更大的网络，强烈建议手动设置这些值。由于 STP 通过检查网络中网桥的 STP 相关值来选举根网桥和根端口，将 STP 设置保留为自动可能选出不期望的根网桥和根端口，并且在发生硬件故障时可能导致网络无法访问。

:::info
RouterOS 的网桥不支持 PVST 及其变体。PVST BPDU（MAC 目的地址为 01:00:0C:CC:CC:CD）会被 RouterOS 网桥视为典型的组播数据包。简单来说，它们会经过 RouterOS 网桥/交换机的转发逻辑，并可能被加上标记（tagged）或不加标记（untagged）。
:::

## 监控 {#monitoring}

---

可以使用 `/interface/bridge/monitor` 命令检查网桥的 STP 状态，例如：

```ros
/interface/bridge/monitor bridge1
                    state: enabled                         
      current-mac-address: 74:4D:28:6F:31:10               
                bridge-id: 0x8000.74:4D:28:6F:31:10        
              root-bridge: no                              
           root-bridge-id: 0.74:4D:28:11:70:6B             
  regional-root-bridge-id: 0.74:4D:28:11:70:6B             
           root-path-cost: 0                               
                root-port: combo1                          
               port-count: 2                               
    designated-port-count: 0                               
         topology-changes: 4                               
     last-topology-change: 24s                             
                  max-age: 15s                             
               hello-time: 2s                              
            forward-delay: 10s                             
        mst-config-digest: 4e22fbb9ede77faa45ec995c4ffa8085
             fast-forward: no                              
         multicast-router: yes                             
             igmp-querier: none                            
              mld-querier: none                            
        declared-vlan-ids: 1                               
      registered-vlan-ids: 1      
```

注意，根网桥没有任何根端口，只有指定端口。

可以使用 `/interface/bridge/port/monitor` 命令检查网桥端口的 STP 状态，例如：

```ros
/interface/bridge/port/monitor [find interface=combo1]
                  interface: combo1             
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
           actual-path-cost: 2000               
    internal-root-path-cost: 2000               
       designated-bridge-id: 0.74:4D:28:11:70:6B
   designated-internal-cost: 0                  
         designated-port-id: 0x80.1             
  designated-remaining-hops: 20                 
                 tx-rx-bpdu: 3/7791             
        discard-transitions: 0                  
        forward-transitions: 1                  
                   tx-rx-tc: 2/2                
           topology-changes: 1                  
       last-topology-change: 4h19m43s           
                 host-moves: 0                  
           multicast-router: no                 
           hw-offload-group: switch1            
          declared-vlan-ids: 1                  
                             100                
        registered-vlan-ids: 1                  
                             100                
                             200-203     
```

请注意，`root-bridge-id` 由网桥优先级和网桥的 MAC 地址组成；对于非根网桥，根网桥将显示为 `designated-bridge-id`。

:::warning
当使用设置为以 802.1Q 作为 EtherType 的网桥时，它们会向 01:80:C2:00:00:00 发送 BPDU，而 MSTP、RSTP 和 STP 会使用这些 BPDU。当使用 802.1ad 作为网桥 VLAN 协议时，BPDU 与 802.1Q 网桥不兼容，并会发送到 01:80:C2:00:00:08。如果二层网络中存在不同的网桥 VLAN 协议，(R/M)STP 将无法正常工作。
:::

## STP and RSTP

---

STP 和快速 STP 广泛应用于许多网络，但由于 RSTP 的优势，几乎所有网络都已改用 RSTP。STP 是一种非常古老的协议，其收敛时间（完全学习网络拓扑变化并继续正确转发流量所需的时间）最长可达 50 秒。RSTP 的收敛时间要短得多，只需几秒甚至几毫秒。建议使用 RSTP 而不是 STP，因为它快得多，并且还向后兼容 STP。RSTP 更快的原因之一是可能的端口状态减少了，以下是可能的 STP 端口状态列表：

- **Forwarding** - 端口参与流量转发并学习 MAC 地址，同时接收 BPDU。
- **Listening** - 端口不参与流量转发且不学习 MAC 地址，但接收 BPDU。
- **Learning** - 端口不参与流量转发，但会学习 MAC 地址。
- **Blocking** - 端口因造成环路而被阻塞，但仍接收 BPDU。
- **Disabled** - 端口已禁用或处于非活动状态。

在 RSTP 中，disabled、listening 和 blocking 端口状态被替换为单一状态，即 **Discarding** 状态：

- **Forwarding**：端口参与流量转发，学习 MAC 地址，并接收 BPDUs（forwarding=yes）。
- **Learning**：端口不参与流量转发，但学习 MAC 地址（learning=yes）。
- **Discarding**：端口不参与流量转发，不学习 MAC 地址，并接收 BPDUs（forwarding=no）。

被生成树阻塞的端口会在 `/interface` 和 `/interface/bridge/port` 中都带有注释 `blocked by stp`。链路断开时，不显示该注释。

在 STP 中，端口主要按状态分类（例如 Forwarding、Listening、Learning、Blocking、Disabled）。端口行为由生成树算法动态决定，但不会显式分配角色。转发或阻塞流量的逻辑源自对 Root Bridge、Root Ports 和 Designated Ports 的计算，但这些被视为生成树拓扑的一部分，而非形式化的端口角色。RSTP 显式定义端口角色，并引入备份路径的概念，这些路径通过 Alternate Port 和 Backup Port 角色显式表示。这些角色在 STP 中并不存在，因为 STP 对阻塞端口作笼统处理，没有区分其作为潜在备份的功能。

以下是 RSTP 协议端口角色的细分：

- **根端口** - 朝向根网桥且具有通往根网桥的最佳（最低开销）路径的端口。每个网桥仅选举一个根端口（根网桥本身除外）。
- **指定端口** - 背向根网桥，并将流量从根网桥转发至下游设备的端口。
- **替代端口** - 朝向根网桥但不会转发流量的端口。当当前根端口发生故障时，该端口提供通往根网桥的备份路径。
- **备份端口** - 背向根网桥但不会转发流量的端口。该端口作为同一网段上指定端口的备份。
- **禁用端口** - 已禁用或非活动的端口。

在 STP 中，网桥之间的连通性通过相邻网桥之间发送和接收 BPDU 来确定。指定端口向根端口发送 BPDU。如果连续 3 个 **HelloTime** 周期未收到 BPDU，则认为连接不可用，并开始进行网络拓扑收敛。在某些场景下，可通过缩短 `forward-delay` 计时器来减少 STP 收敛时间，该计时器决定端口处于学习/侦听状态的时长。

在 RouterOS 中，可以指定哪些网桥端口为边缘端口。边缘端口是不应接收任何 BPDU 的端口。这很有用，因为这允许 STP 跳过学习和侦听状态，直接进入转发状态。此功能有时称为 **PortFast**。可将此参数保留为默认值 **auto**，也可手动指定。对于后方不应再接入其他网桥的端口，可手动将其设为边缘端口。通常，这些是接入端口。

此外，网桥端口 `point-to-point` 用于指定网桥端口是否通过点对点链路连接到网桥，以便在发生故障时更快收敛。将此属性设为 `yes`，会强制该链路成为点对点链路，从而跳过检查机制；该机制会检测并等待来自此单条链路上其他设备的 BPDU。将此属性设为 `no`，表示该链路可以接收来自多个设备的 BPDU。将属性设为 `yes` 可显著改善 (R/M)STP 收敛时间。通常，只有在链路上可能接入另一台设备时，才应将此属性设为 `no`。这主要与无线介质和以太网集线器有关。如果以太网链路为全双工，`auto` 将启用点对点功能。当 `protocol-mode` 设为 `none` 时，此属性无效。

### 默认值 {#default-values}

创建网桥或向网桥添加端口时，RouterOS 会分配以下默认值：

- 默认 bridge priority：**32768** / **0x8000**
- 默认 bridge port path cost：**基于接口速率**
- 默认 bridge port priority：**0x80**
- BPDU message age 增量：**1**
- HelloTime：**2**
- 默认 max message age：**20**

网桥接口设置 `port-cost-mode` 会更改桥接端口的 `path-cost` 和 `internal-path-cost` 模式，并采用基于接口速率的自动值。该设置不会影响手动配置了 `path-cost` 或 `internal-path-cost` 属性的桥接端口。以下示例说明了特定数据速率对应的路径开销（中间速率按比例计算）：

| Data rate | Long | Short |
| :-- | :-- | --: |
| 10 Mbps | 2,000,000 | 100 |
| 100 Mbps | 200,000 | 19 |
| 1 Gbps | 20,000 | 4 |
| 10 Gbps | 2,000 | 2 |
| 25 Gbps | 800 | 1 |
| 40 Gbps | 500 | 1 |
| 50 Gbps | 400 | 1 |
| 100 Gbps | 200 | 1 |

对于绑定接口，将应用所有绑定成员端口中最大的 `path-cost`，该值不受绑定总链路速率的影响。对于虚拟接口（如 VLAN、EoIP、VXLAN）以及 wifi、wireless 和 60GHz 接口，long 模式下 `path-cost` 为 20,000，short 模式下为 10。对于动态加入网桥的接口（例如 wifi、wireless、PPP、VPLS），`path-cost` 在 long 模式下默认为 20,000，在 short 模式下默认为 10。不过，动态将接口加入网桥的服务可以手动覆盖此值，例如通过 CAPsMAN 的 `datapath.bridge-cost` 设置。7.13 之前的 RouterOS 版本不会根据链路速率更改端口路径开销；对于 10M、100M、1000M 和 10000M 链路速率，端口加入网桥时的默认路径开销始终为 **10**。

BPDU 的年龄等于 BPDU 已通过的网桥数乘以消息年龄；由于 RouterOS 使用 **1** 作为消息年龄增量，因此 BPDU 数据包能够经过的网桥数由 `max-message-age` 参数指定。默认情况下，该值设置为 **20**。这意味着经过第 20 个网桥后，BPDU 数据包将被丢弃，下一个网桥将成为根网桥。请注意，如果设置了 `max-message-age=20`，则很难预测第 21 个网桥上的哪些端口会成为指定端口，这可能导致流量无法正常转发。

:::warning
使用网桥过滤规则时，请确保允许 DST-MAC 地址为 **01:80:C2:00:00:00** 的数据包，因为这些数据包携带的 BPDU 对 STP 正常工作至关重要。
:::

### 选举过程 {#election-process}

要在网络中正确配置 STP，需要了解选举过程，以及各参数参与的先后顺序。在 RouterOS 中，根网桥将按以下特定顺序，根据最小的优先级和最小的 MAC 地址进行选举：

1. 网桥优先级（最低）。
2. 网桥 MAC 地址（最低）。

在 RouterOS 中，根端口按以下特定顺序，根据最低的根端口路径开销、最低的网桥标识符和最低的网桥端口 ID 选举：

1. 根端口路径开销（最低）
2. 网桥标识符（最低）
3. 网桥端口 ID（最低）

首先，当设备考虑从其端口中选举根端口时，会检查各端口看到的 **根路径开销**。如果两个或多个端口的根路径开销相同，则检查 **上游** 设备的 **网桥标识符**，连接到最低网桥标识符的端口将成为根端口。如果在两个或多个端口上看到相同的网桥标识符，则检查 **上游** 设备的 **网桥端口 ID**。

## 属性说明 {#explanation-of-attributes}

根路径开销：所有网桥都有根路径开销。根网桥的根路径开销为 0。对于其他所有网桥，它是通往根网桥的最小开销路径上各端口路径开销之和。可在 `/interface/bridge/port` 下修改本地端口路径开销。
网桥标识符由“bridge priority”和“bridge MAC”组合而成，可在 `/interface/bridge` 下配置。

网桥端口 ID 由“unique ID”和“bridge port priority”组合而成。将网桥端口添加到网桥时，系统会自动分配 unique ID，且无法编辑。在 WinBox 中，可在“Bridge Port”的“Port ID”列中查看，也可通过 `/interface/bridge/port/monitor` 以 `port-id` 查看。

:::tip 理解 STP 端口选举
确保将路径开销和优先级应用到正确的端口：

- **路径开销**影响*朝向*根网桥的端口。（在根网桥端口上设置路径开销不会产生效果。）
- **端口优先级**影响*背向*根网桥的端口。
- **网桥标识符**不影响设备自身的根端口选举；它会影响*下游*设备的根端口选举。
:::

:::warning 网桥优先级兼容性
RouterOS 允许将网桥优先级设置为 0 到 65535 之间的任意值。然而，IEEE 802.1W 标准严格要求网桥优先级以 4096 为步长。为避免与其他厂商的设备不兼容，请**仅**使用以下优先级值：
`0, 4096, 8192, 12288, 16384, 20480, 24576, 28672, 32768, 36864, 40960, 45056, 49152, 53248, 57344, 61440`
:::

### 示例 {#examples}

#### 根路径开销示例 {#root-path-cost-example}

![Root Path](/img/3683697e750a8f2f.webp)

本示例说明根路径开销的工作方式。SW1 将成为根桥，因为它的优先级最低，为 0x1000。每台网桥都会计算到根桥的路径开销。计算根路径开销时，网桥会考虑其端口上配置的路径开销以及邻居网桥通告的根路径开销。

**SW1**：由于它是根网桥，因此它向邻居通告的根路径开销为 0，尽管其配置的路径开销为 10。

**SW2:****ether1** 的根路径开销为 0 + 25=**25**。在 **ether2** 路径上，开销将为 10+10+10+0=**30**

**SW3:** **ether2** 的根路径开销为 0 + 10=**10**。在 **ether4** 路径上，路径开销将为 10+5+25+0=**40**

**SW4:** **ether1** 的根路径开销为 0+25+5=**30**。在 **ether4** 上，路径开销将为 10+10+0=**20**。

路径开销最低的端口将被选举为根端口。STP 拓扑中的每个网桥都需要一条通往根桥的路径。找到最佳路径后，冗余路径将被阻塞；在本例中，即 SW2 与 SW4 之间的路径。

:::warning
可以在根网桥上配置路径开销，但只有当网桥失去根状态时才会计入该开销。
:::

#### STP example

![STP Example 1](/img/4c8bc04b481c916d.webp)

在本示例中，我们要确保 ServerA 到 ServerB 的连接具备二层冗余。如果某个端口连接到既不是网桥、也未运行 (R)STP 的设备，则该端口被视为边缘端口。在此情况下，ServerA 和 ServerB 连接到边缘端口。在网络中使用 STP 即可实现。以下是各交换机的配置示例：

- SW1 的配置：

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

- SW2 的配置：

```ros
/interface/bridge
add name=bridge priority=0x2000
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
add bridge=bridge interface=ether3
```

- SW3 的配置

```ros
/interface/bridge
add name=bridge priority=0x3000
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
add bridge=bridge interface=ether3
```

- SW4 的配置：

```ros
/interface/bridge
add name=bridge priority=0x4000
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2 path-cost=20
add bridge=bridge interface=ether3
```

在此示例中，**SW1** 是根网桥，因为它的网桥优先级最低。**SW2** 和 **SW3** 的 ether1、ether2 连接到根网桥，ether3 连接到 **SW4**。当所有交换机正常工作时，流量将从 ServerA 经 SW1\_ether2、SW2 和 SW4 流向 ServerB。如果 **SW1** 发生故障，**SW2** 将因优先级次低而成为根网桥，如图中虚线所示。下面列出各交换机的端口及其角色：

- **root-port** - SW2\_ether2, SW3\_ether2, SW4\_ether1
- **alternate-port** - SW2\_ether1, SW3\_ether1, SW4\_ether2
- **designated-port** - SW1\_ether1, SW1\_ether2, SW1\_ether3, SW1\_ether4, SW1\_ether5, SW2\_ether3, SW3\_ether3, SW4\_ether3

:::note
**注意：**根据 802.1Q 的建议，网桥优先级应以 4096 为步长。要设置推荐的优先级，使用十六进制表示更方便，例如 0 为 0x0000，4096 为 0x1000，8192 为 0x2000，依此类推（0..F）。
:::

## 多重 Spanning Tree Protocol {#multiple-spanning-tree-protocol}

---

Multiple Spanning Tree Protocol（MSTP）用于网桥接口，以确保跨多个 VLAN 的无环拓扑。MSTP 还可以提供二层冗余，并且由于它能够在不同 VLAN 上使用不同的路径，因此可用作 VLAN 的负载均衡技术。MSTP 的运行方式与 (R)STP 非常相似，许多 (R)STP 中的概念也适用于 MSTP；强烈建议在使用 MSTP 之前先理解 (R)STP 的原理，但在设计启用了 MSTP 的网络时，必须考虑到一些差异。

当使用 (R)STP 时，BPDU 会通过网桥中的所有物理接口发送，以确定环路，并在端口转发流量会造成环路时阻止这些端口转发。如果某个 VLAN 内存在环路，(R)STP 可能无法检测到。某些 STP 变体通过在每一个 VLAN 上运行一个 STP 实例（PVST）来解决此问题，但事实证明这种方式效率低下；另一些 STP 变体通过在所有 VLAN 上运行单个 STP 实例（CST）来解决此问题，但它无法为每个 VLAN 或 VLAN 组执行负载均衡。MSTP 倾向于通过使用 MST 实例来同时解决这两个问题：MST 实例可定义一组 VLAN（VLAN 映射），用于负载均衡和冗余，这意味着每个 VLAN 组都可以有不同的根网桥和不同的路径。请注意，将多个 VLAN 分组到单个实例中有利于减少每次网络拓扑变化时的 CPU 周期数。

:::danger
在启用 MSTP 的 RouterOS 中，网桥优先级就是 CIST 的根网桥优先级；根据 IEEE 802.1Q 标准，网桥优先级必须以 4096 为步长，最低的 12 位会被忽略。以下为有效的网桥优先级：0、4096、8192、12288、16384、20480、24576、28672、32768、36864、40960、45056、49152、53248、57344、61440。设置无效的网桥优先级时，RouterOS 会发出警告并将该值截断为有效值，但仍会将原始值保存在配置中，因为无效的网桥优先级值仍可在运行 RouterOS 的设备之间的 (R)STP 中使用；不过，建议改用有效的网桥优先级。
:::

### MSTP Regions

MSTP 以称为“区域”的组为单位工作。每个区域都会有一个区域根网桥，而区域之间会选举一个根网桥。MSTP 使用内部生成树（IST）构建区域内部的网络拓扑，并使用公共生成树（CST）构建多个区域之间的网络拓扑。MSTP 将这两个协议合并为公共和内部生成树（CIST），CIST 保存区域内部及区域之间的拓扑信息。从 CST 的角度看，一个区域看起来就像单个虚拟网桥，因此 MSTP 被认为对大型网络具有很好的可扩展性。网桥要属于同一区域，其配置必须匹配。BPDU 不会包含 VLAN 映射，因为映射可能很大，而是传输计算得到的哈希值。如果网桥通过某个端口收到 BPDU，而配置不匹配，MSTP 会将该端口视为边界端口，并认为它可用于到达其他区域。以下是 MSTP 将 BPDU 视为来自同一区域所需匹配的参数列表：

- 区域名称
- 区域修订号
- VLAN 到 MST 实例 ID 的映射（计算所得哈希值）

可以在没有区域的情况下创建启用 MSTP 的网络，但要按 VLAN 组进行负载均衡，网桥必须从与其相连、且使用上述相同参数的网桥接收 BPDU。在 RouterOS 中，默认的区域名称为空，区域修订号为 0，这些都是有效值，但必须确保它们一致，才能让多个网桥处于同一个 MSTP 区域。如果区域内的网桥分散在网络各处，该区域就无法存在；这些网桥必须至少通过一种方式相连，使它们能够在不离开该区域的情况下发送和接收 BPDU。例如，如果具有不同区域相关参数的网桥位于两个具有相同区域相关参数的网桥之间，那么至少会存在 3 个不同的 MSTP 区域。

![MSTP Topology](/img/77a9b366354f5ae5.webp)

让每个网桥都运行在同一个 MSTP 区域中的缺点是会消耗过多的 CPU 周期。相比之下，PVST(+) 会为网络中存在的每个 VLAN ID 创建一个生成树实例；由于网络中可能存在的路径非常有限，这种方式会产生大量开销和不必要的 CPU 周期。这也意味着这种方式的可扩展性很差，可能会使 CPU 性能不强的交换机过载。MSTP 通过将网络划分为 MSTP 区域来解决该问题：区域内的每个网桥都会交换并处理同一区域内存在的 VLAN 信息，但在后台只运行一个 Spanning Tree Protocol 实例来维护区域之间的网络拓扑。实践证明，这种方式更为有效，也更具可扩展性。因此，在较大的网络中应使用区域以减少 CPU 周期。

在区域中，可以定义 MST 实例，用于按 VLAN 组配置负载均衡以及选举区域根网桥。值得一提的是，每个区域中都存在一个预定义的 MST 实例，在大多数文档中它被称为 **MSTI0**。该 MST 实例被视为默认的 MST 实例。有一些参数仅适用于这个特殊的 MST 实例。当流量经过启用了 MSTP 的网桥时，MSTP 会查找具有匹配 VLAN 映射的 MST 实例；但如果某个 VLAN ID 不存在 VLAN 映射，则流量将归属到 **MSTI0**。

:::warning
由于 MSTP 要求在网桥接口上启用 VLAN 过滤，因此请确保已在 `/interface/bridge/vlan` 中允许所有必需的 VLAN ID，否则流量将不会被转发，看起来像是 MSTP 配置错误，但实际上是 VLAN 过滤配置错误。
:::

### 选举过程 {#election-process-1}

MSTP 中的选举过程可分为两部分：区域内和区域间。为使 MSTP 正常工作，始终需要一个区域根桥（regional root），即区域内部的根网桥，以及一个 CIST 根桥，即区域之间的根网桥。区域根桥是区域内部的根网桥，需要借助区域根桥来为区域内的 VLAN 组正确设置负载均衡。CIST 根桥用于配置哪些端口为替代/备份端口（非活动），哪些端口为根端口（活动）。

:::warning
在区域之间，不存在按 VLAN 组的负载均衡，也没有根端口选举过程，MSTP 区域之间的端口阻塞方式与 (R)STP 相同。如果 CIST 阻塞了 MSTP 区域内的某个端口，以防止 MSTP 区域之间出现流量环路，那么该端口对 IST 仍然有效，以便在 MSTP 区域内按 VLAN 组进行负载均衡。
:::

- 以下参数用于在 MSTP 区域内选举区域根网桥或根端口：

| Property | Description |
| :-- | :-- |
| **priority** (*integer: 0..65535 decimal format or 0x0000-0xffff hex format*; Default: **32768 / 0x8000**) | `/interface/bridge/msti`, MST Instance priority, used to elect a regional root inside an MSTP region. Must be set in steps of 4096 (0x1000); the 12 lowest bits are ignored. Valid values: 0x0000, 0x1000, 0x2000, ..., 0xf000 (or decimal equivalents: 0, 4096, 8192, ..., 61440). |
| **internal-path-cost** (*integer: 1..200000000*; Default: ) | `/interface/bridge/port`, path cost to the regional root for unknown VLAN IDs (MSTI0), used on a root port inside an MSTP region. |
| **priority** (*0x00 \| 0x10 \| 0x20 \| 0x30 \| 0x40 \| 0x50 \| 0x60 \| 0x70 \| 0x80 \| 0x90 \| 0xa0 \| 0xb0 \| 0xc0 \| 0xd0 \| 0xe0 \| 0xf0*; Default: **0x80**) | `/interface/bridge/port/mst-override`, MST port priority for a defined MST Instance, used on a bridge port on the regional root bridge. Must be set in steps of 16 (0x10). |
| **internal-path-cost** (*integer: 1..200000000*; Default: ) | `/interface/bridge/port/mst-override`, MST port path cost for a defined MST Instance, used on a non-root bridge port inside an MSTP region. |

- 以下参数用于选举 CIST 根网桥或 CIST 根端口：

| Property | Description |
| :-- | :-- |
| **priority** (*integer: 0..65535 decimal format or 0x0000-0xffff hex format*; Default: **32768 / 0x8000**) | `/interface/bridge`, CIST bridge priority, used to elect a CIST root bridge. Must be set in steps of 4096 (0x1000); the 12 lowest bits are ignored. |
| **priority** (*0x00 \| 0x10 \| 0x20 \| 0x30 \| 0x40 \| 0x50 \| 0x60 \| 0x70 \| 0x80 \| 0x90 \| 0xa0 \| 0xb0 \| 0xc0 \| 0xd0 \| 0xe0 \| 0xf0*; Default: **0x80**) | `/interface/bridge/port`, CIST port priority, used on a CIST root bridge to elect CIST root ports. Must be set in steps of 16 (0x10). |
| **path-cost** (*integer: 1..200000000*; Default: ) | `/interface/bridge/port`, CIST port path cost, used on a CIST non-root bridge port to elect CIST root ports. |

:::warning
MSTP 检查并选举根桥/端口时所依据的参数顺序与 (R)STP 相同，详情请参阅 (R)STP 选举过程一节。
:::

### MST Instance

**Sub-menu:** `/interface/bridge/msti`

本节用于将多个 VLAN ID 分组到单个实例中，以便为 MSTP 区域内的每个 VLAN 组创建不同的根桥。

| 属性 | 说明 |
| :-- | :-- |
| **bridge**（*text*；默认值：） | MST 实例所分配到的网桥。 |
| **identifier**（*integer：1..31*；默认值：） | MST 实例标识符。 |
| **priority**（*integer：0..65535 十进制格式或 0x0000-0xffff 十六进制格式*；默认值：**32768 / 0x8000**） | MST 实例优先级用于确定 MSTP 区域中一组 VLAN 的根网桥。 |
| **vlan-mapping**（*integer：1..4094*；默认值：） | 要分配给 MST 实例的 VLAN ID 列表。该设置接受 VLAN ID 范围以及逗号分隔值。例如：`vlan-mapping=100-115,120,122,128-130` |

### MST Override

**Sub-menu:** `/interface/bridge/port/mst-override`

本节用于为 MSTP 区域内的每个 VLAN 映射选择所需路径。

| 属性 | 说明 |
| :-- | :-- |
| **disabled**（*yes \| no*；默认：**no**） | 条目是否已禁用。 |
| **internal-path-cost**（*integer: 1..200000000*；默认：） | MST 实例 VLAN 映射的路径开销，用于朝向根网桥的 VLAN，以影响路径选择；路径开销越低越优先。 |
| **identifier**（*integer: 1..31*；默认：） | MST 实例标识符。 |
| **priority**（*integer: 0..240*；默认：**128**） | MST 实例 VLAN 的优先级，用于背向根网桥的 VLAN，以影响路径选择；优先级越低越优先。 |
| **interface**（*name*；默认：） | 要在其上使用已配置的 MST 实例 VLAN 映射以及已定义的路径开销和优先级的端口名称。 |

### 监控 {#monitoring-1}

与 (R)STP 类似，也可以监控 MSTP 状态。通过监控网桥接口本身，可以查看当前 CIST 根网桥以及 MSTI0 的当前区域根网桥。还可以查看 MST 实例标识符和 VLAN 映射的计算出的哈希值。当需要确认某些网桥是否处于同一 MSTP 区域时，此信息很有用。以下为监控 MSTP 网桥的示例：

```ros
/interface/bridge/monitor bridge
                    state: enabled
      current-mac-address: 6C:3B:6B:7B:F0:AA
                bridge-id: 0x8000.6C:3B:6B:7B:F0:AA 
              root-bridge: no
           root-bridge-id: 0x1000.64:D1:54:24:23:72
  regional-root-bridge-id: 0x4000.6C:3B:6B:7B:F0:AA
           root-path-cost: 10
                root-port: ether4
               port-count: 5
    designated-port-count: 3
         topology-changes: 4
     last-topology-change: 24s
                  max-age: 20s
               hello-time: 2s
            forward-delay: 15s
        mst-config-digest: 74edbeefdbf82cf63a70cf60e43a56f3
             fast-forward: no                              
         multicast-router: yes                             
             igmp-querier: none                            
              mld-querier: none                            
        declared-vlan-ids: 1                               
      registered-vlan-ids: 1
```

在 MSTP 中，可以监控 MST 实例。此信息可用于确定某个 MST 实例和 VLAN 组的当前区域根网桥。以下为监控 MST 实例的示例：

```ros
/interface/bridge/msti/monitor 1
                    state: enabled
               identifier: 2
      current-mac-address: 6C:3B:6B:7B:F0:AA
                bridge-id: 0x8000.6C:3B:6B:7B:F0:AA
              root-bridge: no
           root-bridge-id: 0.00:00:00:00:00:00
  regional-root-bridge-id: 0x1002.6C:3B:6B:7B:F9:08
           root-path-cost: 0
                root-port: ether2
               port-count: 5
    designated-port-count: 1
         topology-changes: 4
     last-topology-change: 24s
```

也可以监控某个 MST Override 条目。在 MSTP 区域中配置根端口和替代/备份端口时，这有助于确定某个 MST Instance 的端口角色。下面是一个监控 MST Override 条目的示例：

```ros
/interface/bridge/port/mst-override/monitor 1
                      port: ether3
                    status: in-bridge
                identifier: 2
                   port-id: 0x80.1     
                      role: alternate-port
                  learning: no
                forwarding: no
   internal-root-path-cost: 15
         designated-bridge-id: 0x1002.6C:3B:6B:7B:F9:08
  designated-internal-cost: 0
        designated-port-id: 0x80.1  
 designated-remaining-hops: 20                      
                tx-rx-bpdu: 3/7991                  
       discard-transitions: 0                       
       forward-transitions: 1                       
                  tx-rx-tc: 2/2                     
          topology-changes: 1                       
```

### MSTP example

假设需要设计一个拓扑，并按如下方式配置 MSTP：VLAN 10,20 通过一条路径转发，而 VLAN 30,40 通过另一条路径转发，所有其他 VLAN ID 则通过其中一条路径转发。只需设置 MST Instance 并分配端口路径开销即可轻松实现。下面是一个示例网络拓扑，该拓扑需要按 VLAN 组进行负载均衡，并包含 3 个独立区域：

![MSTP Example](/img/27652a7629c4268f.webp)

启用 MSTP 并按 VLAN 组进行负载均衡的网络拓扑

首先，将每个接口添加到网桥。初始阶段，应创建一个未启用 VLAN 过滤的 (R)STP 网桥，以避免失去对 CPU 的访问。本示例中的每台设备均以其所在区域（Rx）和设备编号（\_x）命名。对于较大的网络，由于链路和设备数量较多，配置 MSTP 可能会令人困惑。建议使用 The Dude 监控并设计网络拓扑。

- 在 **R1\_1**、**R1\_3**、**R2\_1**、**R2\_3**、**R3\_1**、**R3\_3** 上使用以下命令：

```ros
/interface/bridge
add name=bridge protocol-mode=rstp vlan-filtering=no
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
add bridge=bridge interface=ether3
add bridge=bridge interface=ether4
```

- 在 **R1\_2**、**R2\_2**、**R3\_2** 上使用以下命令。

```ros
/interface/bridge
add name=bridge protocol-mode=rstp vlan-filtering=no
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
```

- 确保在这些设备上允许所需的 VLAN ID。此处假设每台设备都将收到带标签的流量，且需要按 VLAN 组进行负载均衡。在 **R1\_1**、**R1\_3**、**R2\_1**、**R2\_3**、**R3\_1**、**R3\_3** 上使用以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=ether1,ether2,ether3,ether4 vlan-ids=10,20,30,40
```

- 在 **R1\_2**、**R2\_2**、**R3\_2** 上使用以下命令：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=ether1,ether2 vlan-ids=10,20,30,40
```

:::warning
请确保将所有需要的 VLAN ID 和端口添加到网桥 VLAN 表中，否则设备将无法转发所有必需的 VLAN，和/或您将失去对设备的访问权限。
:::

我们需要为每个希望位于同一 MSTP 区域的网桥分配区域名称。您也可以指定区域修订版，但它是可选的，不过这些值需要匹配。在本示例中，如果所有网桥都具有相同的区域名称，那么它们都将位于同一个 MSTP 网桥中。在这种情况下，我们希望将一组 3 个网桥划分到不同的 MSTP 区域，以按 VLAN 组进行负载均衡，并实现多样性和可扩展性：

- 为每个网桥设置合适的 region name（以及 region revision），并在每台设备上执行以下命令（**请更改 region name！**）：

```ros
/interface/bridge
set bridge region-name=Rx region-revision=1
```

创建 3 个不同的 MSTP 区域后，需要确定哪台设备将作为每个 VLAN 组的区域根桥。为保持一致，将每个区域中的第一台设备（\_1）设置为 VLAN 10、20 的区域根桥，并将每个区域中的第三台设备（\_3）设置为 VLAN 30、40 的区域根桥。这可以通过为每个 VLAN 组创建 MST 实例并为其分配网桥优先级来实现。MST 实例标识符仅在 MSTP 区域内相关；在 MSTP 区域外，这些标识符可以不同，并可映射到不同的 VLAN 组。

- 在 **R1\_1**、**R2\_1**、**R3\_1** 上使用以下命令：

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x1000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x3000 vlan-mapping=30,40
```

- 在 **R1\_3**、**R2\_3**、**R3\_3** 上使用以下命令：

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x3000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x1000 vlan-mapping=30,40
```

- 在 **R1\_2**、**R2\_2**、**R3\_2** 上使用以下命令。

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x2000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x2000 vlan-mapping=30,40
```

需要为每个 MST 实例覆盖端口的 `path-cost` 和/或端口优先级。为此，可为每个端口和每个 MST 实例添加一条 MST-Override 条目。若要为某个 MST 实例设置不同的流量路径，只需确保该端口的路径开销和/或优先级更大。对于朝向区域根桥的端口，可以增大或减小端口路径开销。增大还是减小所有值并不重要；重要的是最终一个端口的路径开销要大于另一个端口。

- 在 **R1\_1**、**R2\_1**、**R3\_1** 上使用以下命令：

```ros
/interface/bridge/port/mst-override
add identifier=2 interface=ether1 internal-path-cost=5
add identifier=2 interface=ether2 internal-path-cost=15
```

- 在 **R1\_2**、**R2\_2**、**R3\_2** 上使用以下命令：

```ros
/interface/bridge/port/mst-override
add identifier=1 interface=ether1 internal-path-cost=5
add identifier=2 interface=ether2 internal-path-cost=9
```

- 在 **R1\_3**、**R2\_3**、**R3\_3** 上使用以下命令：

```ros
/interface/bridge/port/mst-override
add identifier=1 interface=ether2 internal-path-cost=5
add identifier=1 interface=ether3 internal-path-cost=9
```

在这种情况下，对于 VLAN 10,20 从第一台设备到达第三台设备，它会在 ether1 和 ether2 之间进行选择，其中一个端口将被阻塞并设置为替代端口，ether1 的路径开销为 `5+9=14`，ether2 的路径开销为 `10`，ether2 将被选举为第三台设备上 MSTI1 的根端口。对于 VLAN 30,40 从第三台设备到达第一台设备的情况，ether1 的路径开销为 `5+9=14`，ether2 的路径开销为 `15`，ether1 将被选举为第三台设备上 MSTI2 的根端口。

现在可以为 **MSTI0** 配置根端口，它将涵盖所有未分配到特定 MST 实例的 VLAN，例如示例中的 VLAN 10,20 和 VLAN 30,40。要配置这个特殊的 MST 实例，需要为网桥端口指定 `internal-path-cost`。该值仅与 MSTP 域相关，在 MSTP 域之外没有任何作用。在本例中，选择让所有未知 VLAN 沿与 VLAN 30,40 相同的路径转发，只需增加其中一个端口的路径开销。

- 在 **R1\_3**、**R2\_3**、**R3\_3** 上使用以下命令：

```ros
/interface/bridge/port
set [find where interface=ether3] internal-path-cost=25
```

至此，可以认为单域 MSTP 已配置完成；总体而言，MSTP 已完全可用。强烈建议配置 CIST 部分，但出于测试目的，可以保留默认值。在进行任何测试之前，需要在所有网桥上启用 MSTP。

- 在 **所有** 设备上使用以下命令：

```ros
/interface/bridge
set bridge protocol-mode=mstp vlan-filtering=yes
```

配置 MSTP 区域后，可以通过转发流量来检查其配置是否正确，例如，从第一台设备向第三台设备发送带标签的流量，并更改该带标签流量的 VLAN ID，以观察基于 VLAN ID 的不同路径。确认其按预期工作后，即可继续配置 CIST 相关参数，以选举 CIST 根网桥和 CIST 根端口。为保持一致性，我们将选择第一个区域中的第一台设备作为 CIST 根网桥；为确保故障情况下的一致性，可以为所有其他网桥设置更高的优先级。

- 在 **R1\_1** 上使用以下命令：

```ros
/interface/bridge
set bridge priority=0x1000
```

- 在 **R1\_2** 上执行以下命令：

```ros
/interface/bridge
set bridge priority=0x2000
```

- ...

- 在 **R3\_3** 上使用以下命令：

```ros
/interface/bridge
set bridge priority=0x9000
```

还需在每个网桥上选举一个根端口；为简化起见，将距离 **R1\_1** 最近且跳数最少的端口选为根端口。此时，根端口的选举过程与 (R)STP 中的过程相同。

- 在 **R3\_3** 上使用以下命令：

```ros
/interface/bridge/port
set [find where interface=ether2] path-cost=30
set [find where interface=ether3] path-cost=40
set [find where interface=ether4] path-cost=20
```

- 在 **R1\_3** 和 **R2\_3** 上使用以下命令：

```ros
/interface/bridge/port
set [find where interface=ether2] path-cost=20
set [find where interface=ether3] path-cost=30
```

- 在 **R1\_2** 上执行以下命令：

```ros
/interface/bridge/port
set [find where interface=ether1] path-cost=30
```
