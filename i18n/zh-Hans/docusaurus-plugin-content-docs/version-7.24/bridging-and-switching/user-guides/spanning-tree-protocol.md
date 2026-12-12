---
title: "Spanning Tree Protocol"
description: 'This page explains the Spanning Tree Protocol (STP) in MikroTik RouterOS, detailing how it prevents network loops by selecting a root bridge and optimizing port usage through Bridge Protocol Data Units (BPDUs). It emphasizes manual configuration for larger networks and provides monitoring commands to check STP status on bridges and ports.'
tags:
  - 'spanning-tree'
  - 'stp'
  - 'rstp'
source: https://manual.mikrotik.com/docs/7.24/bridging-and-switching/user-guides/spanning-tree-protocol
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-12T14:10:57.392Z"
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
                 bpdu-tx-rx: 3/7791             
        discard-transitions: 0                  
        forward-transitions: 1                  
                   tc-tx-rx: 2/2                
           topology-changes: 1                  
       last-topology-change: 4h19m43s           
           multicast-router: no                 
           hw-offload-group: switch1            
          declared-vlan-ids: 1                  
                             100                
        registered-vlan-ids: 1                  
                             100                
                             200-203     
```

注意，`root-bridge-id` 由网桥优先级和网桥的 MAC 地址组成；对于非根网桥，根网桥将显示为 `designated-bridge`。

:::warning
当使用设置为以 802.1Q 作为 EtherType 的网桥时，它们会向 01:80:C2:00:00:00 发送 BPDU，而 MSTP、RSTP 和 STP 会使用这些 BPDU。当使用 802.1ad 作为网桥 VLAN 协议时，BPDU 与 802.1Q 网桥不兼容，并会发送到 01:80:C2:00:00:08。如果二层网络中存在不同的网桥 VLAN 协议，(R/M)STP 将无法正常工作。
:::

## STP 和 RSTP {#stp-and-rstp}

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

- Default bridge priority: **32768** / **0x8000**
- Default bridge port path cost: **based on interface speed**
- Default bridge port priority: **0x80**
- BPDU message age increment: **1**
- HelloTime: **2**
- Default max message age: **20**

网桥接口设置 `port-cost-mode` 会更改桥接端口的 `path-cost` 和 `internal-path-cost` 模式，并采用基于接口速率的自动值。该设置不会影响手动配置了 `path-cost` 或 `internal-path-cost` 属性的桥接端口。以下示例说明了特定数据速率对应的路径开销（中间速率按比例计算）：

| 数据速率 | Long | Short |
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

### Election process

To properly configure STP in your network, you need to understand the election process and which parameters are involved in which order. In RouterOS, the root bridge will be elected based on the smallest priority and the smallest MAC address in this particular order:

1. Bridge priority (lowest).
2. Bridge MAC address (lowest).

In RouterOS root ports are elected based on the lowest Root port path cost, lowest bridge identifier, and lowest bridge port ID in this particular order:

1. Root port path cost (lowest)
2. Bridge identifier (lowest)
3. Bridge port ID (lowest)

First, when the device considers which of its ports to elect as the root port, it will check the **root path cost** seen by its ports. If the root path cost is the same for two or more ports then the **Bridge identifier** of the **upstream** device will be checked and the port connected to the lowest bridge identifier will become the root port. If the same bridge identifier is seen on two or more ports, then the **Bridge port ID** of the **upstream** device will be checked.

## Explanation of attributes

Root path cost: all bridges have a Root Path Cost. The root bridge has a root path cost of 0. For all other Bridges, it is the sum of the Port Path Costs on the least-cost path to the Root Bridge. You can modify the local port path cost under `/interface/bridge/port`.
The bridge identifier is a combination of "bridge priority" and "bridge MAC", configurable under `/interface/bridge`.

Bridge port ID is a combination of "unique ID" and "bridge port priority". The unique ID is automatically assigned to the bridge port upon adding it to the bridge. It cannot be edited. It can be seen in WinBox under the "Bridge Port" "Port Number" column, or with `/interface/bridge/port/monitor`, as `port-number`.

:::tip Understanding STP Port Election
Make sure you apply path cost and priority to the correct ports:

- **Path Cost** affects ports facing *towards* the root bridge. (Setting path cost on a root bridge port has no effect).
- **Port Priority** affects ports facing *away* from the root bridge.
- **Bridge Identifier** does not impact the device's own root port election; it affects the root port election for *downstream* devices.
:::

:::warning Bridge Priority Compatibility
RouterOS allows setting any bridge priority value between 0 and 65535. However, the IEEE 802.1W standard strictly requires bridge priorities to be in steps of 4096. To avoid incompatibility with other vendors' equipment, use **only** these priority values:
`0, 4096, 8192, 12288, 16384, 20480, 24576, 28672, 32768, 36864, 40960, 45056, 49152, 53248, 57344, 61440`
:::

### Examples

#### Root path cost example

![Root Path](/img/3683697e750a8f2f.webp)

This example outlines how the root path cost works. SW1 will be the root bridge, due to it having the lowest priority of 0x1000, as the root bridge. Each bridge will calculate the path cost to the root bridge. When calculating root path cost, bridges take into account the configured path cost on their ports + root path cost advertised by neighboring bridges.

**SW1**: due to it being the root bridge, it advertises a root path cost of 0 to its neighbors, even though it has a configured path cost of 10.

**SW2:****ether1** has a root path cost of 0 + 25=**25**. On the **ether2** path the cost will be 10+10+10+0=**30**

**SW3:** **ether2** has a root path cost of 0 + 10=**10**. On the **ether4** path, the path cost will be 10+5+25+0=**40**

**SW4:** **ether1** has a root path cost of 0+25+5=**30**. On **ether4**, path cost will be 10+10+0=**20**.

The Port with the lowest path cost will be elected as the root port. Every bridge in the STP topology needs a path to the root bridge. After the best path has been found, the redundant path will be blocked, in this case, the path between SW2 and SW4.

:::warning
You can configure path cost on the root bridge, but it will only be taken into account when the bridge loses its root status.
:::

#### STP example

![STP Example 1](/img/4c8bc04b481c916d.webp)

In this example, we want to ensure Layer2 redundancy for connections from ServerA to ServerB. If a port is connected to a device that is not a bridge and not running (R)STP, then this port is considered as an edge port. In this case, ServerA and ServerB are connected to an edge port. This is possible by using STP in a network. Below are configuration examples for each switch:

- Configuration for SW1:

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

- Configuration for SW2:

```ros
/interface/bridge
add name=bridge priority=0x2000
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
add bridge=bridge interface=ether3
```

- Configuration for SW3

```ros
/interface/bridge
add name=bridge priority=0x3000
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
add bridge=bridge interface=ether3
```

- Configuration for SW4:

```ros
/interface/bridge
add name=bridge priority=0x4000
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2 path-cost=20
add bridge=bridge interface=ether3
```

In this example, **SW1** is the root bridge since it has the lowest bridge priority. **SW2** and **SW3** have ether1,ether2 connected to the root bridge, and ether3 is connected to **SW4**. When all switches are working properly, the traffic will be flowing from ServerA through SW1\_ether2, through SW2, and through SW4 to ServerB. In the case of **SW1** failure, **SW2** becomes the root bridge because of the next lowest priority, indicated by the dotted line in the diagram. Below is a list of ports and their role for each switch:

- **root-port** - SW2\_ether2, SW3\_ether2, SW4\_ether1
- **alternate-port** - SW2\_ether1, SW3\_ether1, SW4\_ether2
- **designated-port** - SW1\_ether1, SW1\_ether2, SW1\_ether3, SW1\_ether4, SW1\_ether5, SW2\_ether3, SW3\_ether3, SW4\_ether3

:::note
**Note:** According to the 802.1Q recommendations, you should use bridge priorities in steps of 4096. To set a recommended priority, it is more convenient to use hexadecimal notation, for example, 0 is 0x0000, 4096 is 0x1000, 8192 is 0x2000, and so on (0..F).
:::

## Multiple Spanning Tree Protocol

---

Multiple Spanning Tree Protocol (MSTP) is used on a bridge interface to ensure loop-free topology across multiple VLANs. MSTP can also provide Layer2 redundancy and can be used as a load balancing technique for VLANs since it has the ability to have different paths across different VLANs. MSTP is operating very similarly to (R)STP and many concepts from (R)STP can be applied to MSTP and it is highly recommended to understand the principles behind (R)STP before using MSTP, but there are some differences that must be taken into account when designing an MSTP-enabled network.

In case (R)STP is used, the BPDUs are sent across all physical interfaces in a bridge to determine loops and stop ports from being able to forward traffic if it causes a loop. In case there is a loop inside a certain VLAN, (R)STP might not be able to detect it. Some STP variants solve this problem by running an STP instance on every single VLAN (PVST), but this has been proven to be inefficient, and some STP variants solve this problem by running a single STP instance across all VLANs (CST), but it lacks the possibility to do load balancing for each VLAN or VLAN group. MSTP tends to solve both problems by using MST instances that can define a group of VLANs (VLAN mapping) that can be used for load balancing and redundancy, which means that each VLAN group can have a different root bridge and a different path. Note that it is beneficial to group multiple VLANs in a single instance to reduce the number of CPU cycles for each network topology change.

:::danger
In RouterOS with MSTP enabled the bridge priority is the CIST's root bridge priority, as stated in the IEEE 802.1Q standard the bridge priority must be in steps of 4096, the 12 lowest bits are ignored. These are valid bridge priorities: 0, 4096, 8192, 12288, 16384, 20480, 24576, 28672, 32768, 36864, 40960, 45056, 49152, 53248, 57344, 61440. When setting an invalid bridge priority, RouterOS will warn you about it and truncate the value to a valid value, but will save the original value in the configuration since invalid bridge priority values can still be used in (R)STP between devices running RouterOS, though it is recommended to use a valid bridge priority instead.
:::

### MSTP Regions

MSTP works in groups called regions. For each region there will be a regional root bridge, and between regions, there will be a root bridge elected. MSTP will use an Internal Spanning Tree (IST) to build the network topology inside a region and a Common Spanning Tree (CST) outside a region to build the network topology between multiple regions. MSTP combines these two protocols into Common and Internal Spanning Tree (CIST), which holds information about topology inside a region and between regions. From CST's perspective, a region will seemingly be a single virtual bridge, because of this MSTP is considered very scalable for large networks. For bridges to be in the same region, their configuration must match. BPDUs will not include VLAN mappings since they can be large, rather a computed hash is being transmitted. If a bridge receives a BPDU through a port and the configuration does not match, then MSTP will consider that port as a boundary port and that it can be used to reach other regions. Below is a list of parameters that need to match for MSTP to consider a BPDU from the same region:

- Region name
- Region revision
- VLAN mappings to MST Instance IDs (computed hash)

It is possible to create an MSTP enabled network without regions, though to be able to do load balancing per VLAN group it is required for a bridge to receive a BPDU from a bridge that is connected to it with the same parameters mentioned above. In RouterOS the default region name is empty and the region revision is 0, which are valid values, but you must make sure that they match to get multiple bridges in a single MSTP region. A region cannot exist if its bridges are scattered over the network; these bridges must be connected in at least one way, in which they can send and receive BPDUs without leaving the region, for example, if a bridge with different region related parameters is between two bridges that have the same region related parameters, then there will exist at least 3 different MSTP regions.

![MSTP Topology](/img/77a9b366354f5ae5.webp)

The downside of running every single bridge in a single MSTP region is the excess CPU cycles. In comparison, PVST(+) creates a Spanning Tree Instance for each VLAN ID that exists on the network, since there will be very limited paths that can exist in a network, this approach creates a lot of overhead and unnecessary CPU cycles. This also means that this approach does not scale very well and can overload switches with not very powerful CPUs. MSTP solves this problem by dividing the network into MSTP regions, where each bridge inside this region will exchange and process information about VLANs that exist inside the same region, but will run a single instance of Spanning Tree Protocol in the background to maintain the network topology between regions. This approach has been proven to be much more effective and much more scalable. This means that regions should be used for larger networks to reduce CPU cycles.

In regions, you can define MST Instances, which are used to configure load balancing per VLAN group and to elect the regional root bridge. It is worth mentioning that in each region there exists a pre-defined MST Instance, in most documentation, this is referred to as **MSTI0**· This MST Instance is considered as the default MST Instance. There are certain parameters that apply to this special MST Instance. When traffic passes through an MSTP-enabled bridge, MSTP will look for an MST Instance that has a matching VLAN mapping, but if a VLAN mapping does not exist for a certain VLAN ID, then traffic will fall under **MSTI0**.

:::warning
Since MSTP requires VLAN filtering on the bridge interface to be enabled, then make sure that you have allowed all required VLAN IDs in `/interface/bridge/vlan`, otherwise, the traffic will not be forwarded and it might seem as if MSTP is misconfigured, although this is a VLAN filtering misconfiguration.
:::

### Election process

The election process in MSTP can be divided into two sections, intra-region and inter-region. For MSTP to work properly there will always need to be a regional root, that is the root bridge inside a region, and a CIST root, that is the root bridge between regions. A regional root is the root bridge inside a region, and the regional root bridge will be needed to properly set up load balancing for VLAN groups inside a region. The CIST root will be used to configure which ports will be alternate/backup ports (inactive) and which ports will be root ports (active).

:::warning
Between regions, there is no load balancing per VLAN group, no root port election process, and port blocking between MSTP regions is done the same way as in (R)STP. If CIST has blocked a port that is inside an MSTP region to prevent traffic loops between MSTP regions, then this port can still be active for IST to do load balancing per VLAN group inside an MSTP region.
:::

- The following parameters are involved in electing a regional root bridge or root ports inside an MSTP region:

| Property | Description |
| :-- | :-- |
| **priority** (*integer: 0..65535 decimal format or 0x0000-0xffff hex format*; Default: **32768 / 0x8000**) | `/interface/bridge/msti`, MST Instance priority, used to elect a regional root inside an MSTP region. Must be set in steps of 4096 (0x1000); the 12 lowest bits are ignored. Valid values: 0x0000, 0x1000, 0x2000, ..., 0xf000 (or decimal equivalents: 0, 4096, 8192, ..., 61440). |
| **internal-path-cost** (*integer: 1..200000000*; Default: ) | `/interface/bridge/port`, path cost to the regional root for unknown VLAN IDs (MSTI0), used on a root port inside an MSTP region. |
| **priority** (*0x00 \| 0x10 \| 0x20 \| 0x30 \| 0x40 \| 0x50 \| 0x60 \| 0x70 \| 0x80 \| 0x90 \| 0xa0 \| 0xb0 \| 0xc0 \| 0xd0 \| 0xe0 \| 0xf0*; Default: **0x80**) | `/interface/bridge/port/mst-override`, MST port priority for a defined MST Instance, used on a bridge port on the regional root bridge. Must be set in steps of 16 (0x10). |
| **internal-path-cost** (*integer: 1..200000000*; Default: ) | `/interface/bridge/port/mst-override`, MST port path cost for a defined MST Instance, used on a non-root bridge port inside an MSTP region. |

- The following parameters are involved in electing a CIST root bridge or CIST root ports:

| Property | Description |
| :-- | :-- |
| **priority** (*integer: 0..65535 decimal format or 0x0000-0xffff hex format*; Default: **32768 / 0x8000**) | `/interface/bridge`, CIST bridge priority, used to elect a CIST root bridge. Must be set in steps of 4096 (0x1000); the 12 lowest bits are ignored. |
| **priority** (*0x00 \| 0x10 \| 0x20 \| 0x30 \| 0x40 \| 0x50 \| 0x60 \| 0x70 \| 0x80 \| 0x90 \| 0xa0 \| 0xb0 \| 0xc0 \| 0xd0 \| 0xe0 \| 0xf0*; Default: **0x80**) | `/interface/bridge/port`, CIST port priority, used on a CIST root bridge to elect CIST root ports. Must be set in steps of 16 (0x10). |
| **path-cost** (*integer: 1..200000000*; Default: ) | `/interface/bridge/port`, CIST port path cost, used on a CIST non-root bridge port to elect CIST root ports. |

:::warning
The sequence of parameters in which MSTP checks to elect root bridge/ports is the same as in (R)STP, you can read more about it in the (R)STP Election Process section.
:::

### MST Instance

**Sub-menu:** `/interface/bridge/msti`

This section is used to group multiple VLAN IDs into a single instance to create a different root bridge for each VLAN group inside an MSTP region.

| Property | Description |
| :-- | :-- |
| **bridge** (*text*; Default: ) | Bridge to which the MST instance is assigned. |
| **identifier** (*integer: 1..31*; Default: ) | MST instance identifier. |
| **priority** (*integer: 0..65535 decimal format or 0x0000-0xffff hex format*; Default: **32768 / 0x8000**) | MST instance priority is used to determine the root bridge for a group of VLANs in an MSTP region. |
| **vlan-mapping** (*integer: 1..4094*; Default: ) | The list of VLAN IDs to assign to the MST instance. This setting accepts the VLAN ID range, as well as comma-separated values. E.g. `vlan-mapping=100-115,120,122,128-130` |

### MST Override

**Sub-menu:** `/interface/bridge/port/mst-override`

This section is used to select the desired path for each VLAN mapping inside an MSTP region.

| Property | Description |
| :-- | :-- |
| **disabled** (*yes \| no*; Default: **no**) | Whether the entry is disabled. |
| **internal-path-cost** (*integer: 1..200000000*; Default: ) | Path cost for an MST instance's VLAN mapping, used on VLANs that are facing towards the root bridge to manipulate path selection; lower path cost is preferred. |
| **identifier** (*integer: 1..31*; Default: ) | MST instance identifier. |
| **priority** (*integer: 0..240*; Default: **128**) | The priority of an MST instance's VLAN, used on VLANs that are facing away from the root bridge to manipulate path selection; lower priority is preferred. |
| **interface** (*name*; Default: ) | Name of the port on which to use configured MST instance's VLAN mappings and defined path cost and priority. |

### Monitoring {#monitoring-1}

Similarly to (R)STP, it is also possible to monitor MSTP status. By monitoring the bridge interface itself it is possible to see the current CIST root bridge and the current regional root bridge for MSTI0. It is also possible to see the computed hash of MST Instance identifiers and VLAN mappings. This is useful when making sure that certain bridges are in the same MSTP region. Below you can find an example of monitoring an MSTP bridge:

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
        mst-config-digest: 74edbeefdbf82cf63a70cf60e43a56f3
             fast-forward: no                              
         multicast-router: yes                             
             igmp-querier: none                            
              mld-querier: none                            
        declared-vlan-ids: 1                               
      registered-vlan-ids: 1
```

In MSTP it is possible to monitor the MST Instance. This is useful to determine the current regional root bridge for a certain MST Instance and VLAN group. Below you can find an example to monitor an MST Instance:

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
```

It is also possible to monitor a certain MST Override entry. This is useful to determine the port role for a certain MST Instance when configuring root ports and alternate/backup ports in an MSTP region. Below you can find an example to monitor an MST Override entry:

```ros
/interface/bridge/port/mst-override/monitor 1
                      port: ether3
                    status: active
                identifier: 2
                   port-id: 0x80.1     
                      role: alternate-port
                  learning: no
                forwarding: no
   internal-root-path-cost: 15
         designated-bridge: 0x1002.6C:3B:6B:7B:F9:08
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

Let's say that we need to design a topology and configure MSTP in a way that VLAN 10,20 will be forwarded in one path, but VLAN 30,40 will be forwarded in a different path, while all other VLAN IDs will be forwarded in one of those paths. This can easily be done by setting up MST Instances and assigning port path costs. Below you can find a network topology that needs to do load balancing per VLAN group with 3 separate regions as an example:

![MSTP Example](/img/27652a7629c4268f.webp)

The topology of an MSTP-enabled network with load balancing per VLAN group

Start by adding each interface to a bridge. Initially, you should create a (R)STP bridge without VLAN filtering enabled. This is to prevent losing access to the CPU. Each device in this example is named by the region that it is in (Rx) and a device number (\_x). For larger networks configuring MSTP can be confusing because of the number of links and devices. We recommend using The Dude to monitor and design a network topology.

- Use the following commands on **R1\_1**, **R1\_3**, **R2\_1**, **R2\_3**, **R3\_1**, **R3\_3**:

```ros
/interface/bridge
add name=bridge protocol-mode=rstp vlan-filtering=no
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
add bridge=bridge interface=ether3
add bridge=bridge interface=ether4
```

- Use the following commands on **R1\_2**, **R2\_2**, **R3\_2**.

```ros
/interface/bridge
add name=bridge protocol-mode=rstp vlan-filtering=no
/interface/bridge/port
add bridge=bridge interface=ether1
add bridge=bridge interface=ether2
```

- Make sure you allow the required VLAN IDs on these devices. Here we will consider that each device will receive tagged traffic that needs to be load balanced per VLAN group. Use these commands on **R1\_1**, **R1\_3**, **R2\_1**, **R2\_3**, **R3\_1**, **R3\_3**:

```ros
/interface/bridge/vlan
add bridge=bridge tagged=ether1,ether2,ether3,ether4 vlan-ids=10,20,30,40
```

- Use the following commands on **R1\_2**, **R2\_2**, **R3\_2**:

```ros
/interface/bridge/vlan
add bridge=bridge tagged=ether1,ether2 vlan-ids=10,20,30,40
```

:::warning
Make sure you add all the needed VLAN IDs and ports to the bridge VLAN table, otherwise, your device will not forward all required VLANs, and/or you will lose access to the device.
:::

We need to assign a region name for each bridge that we want to be in a single MSTP region. You can also specify the region revision, but it is optional, though they need to match. In this example, if all bridges have the same region name, then they will all be in a single MSTP bridge. In this case, we want to separate a group of 3 bridges in a different MSTP region to do load balancing per VLAN group and to create diversity and scalability:

- Set the appropriate region name (and region revision) for each bridge, and use the following commands on each device (**change the region name!**):

```ros
/interface/bridge
set bridge region-name=Rx region-revision=1
```

After we have created 3 different MSTP regions, we need to decide which device is going to be a regional root for each VLAN group. For consistency, we are going to set the first device (\_1) in each region as the regional root for VLAN 10,20 and the third device (\_3) in each region as the regional root for VLAN 30,40. This can be done by creating an MST Instance for each VLAN group and assigning a bridge priority to it. The MST Instance identifier is only relevant inside an MSTP region, outside an MSTP region, these identifiers can be different and mapped to a different VLAN group.

- Use the following commands on **R1\_1**, **R2\_1**, **R3\_1**:

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x1000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x3000 vlan-mapping=30,40
```

- Use the following commands on **R1\_3**, **R2\_3**, **R3\_3**:

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x3000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x1000 vlan-mapping=30,40
```

- Use the following commands on **R1\_2**, **R2\_2**, **R3\_2**.

```ros
/interface/bridge/msti
add bridge=bridge identifier=1 priority=0x2000 vlan-mapping=10,20
add bridge=bridge identifier=2 priority=0x2000 vlan-mapping=30,40
```

Now we need to override the port `path-cost` and/or port priority for each MST Instance. This can be done by adding an MST-Override entry for each port and each MST Instance. To achieve that for a certain MST Instance the traffic flow path is different, we simply need to make sure that the port path cost and/or priority is larger. We can either increase the port path cost or decrease the port path cost for ports that are facing toward the regional root bridge. It doesn't matter if you increase or decrease all values; it is important that in the end, one port's path cost is larger than the other's.

- Use the following commands on **R1\_1**, **R2\_1**, **R3\_1**:

```ros
/interface/bridge/port/mst-override
add identifier=2 interface=ether1 internal-path-cost=5
add identifier=2 interface=ether2 internal-path-cost=15
```

- Use the following commands on **R1\_2**, **R2\_2**, **R3\_2**:

```ros
/interface/bridge/port/mst-override
add identifier=1 interface=ether1 internal-path-cost=5
add identifier=2 interface=ether2 internal-path-cost=9
```

- Use the following commands on **R1\_3**, **R2\_3**, **R3\_3**:

```ros
/interface/bridge/port/mst-override
add identifier=1 interface=ether2 internal-path-cost=5
add identifier=1 interface=ether3 internal-path-cost=9
```

In this case for VLAN 10,20 to reach the third device from the first device, it would choose between ether1 and ether2, one port will be blocked and set as an alternate port, and ether1 will have path cost as `5+9=14` and ether2 will have path cost as `10`, ether2 will be elected as the root port for MSTI1 on the third device. In case for VLAN 30,40 to reach the first device from the third device, ether1 will have path cost as `5+9=14` and ether2 will have path cost as `15`, ether1 will be elected as the root port for MSTI2 on the third device.

Now we can configure the root ports for **MSTI0**, which will fall under all VLANs that are not assigned to a specific MST Instance, like in our example VLAN 10,20, and VLAN 30,40. To configure this special MST Instance, you will need to specify `internal-path-cost` for a bridge port. This value is only relevant to MSTP regions, it does not have any effect outside an MSTP region. In this example we will choose that all unknown VLANs will be forwarded over the same path as VLAN 30,40, we will simply increase the path cost on one of the ports.

- Use the following commands on **R1\_3**, **R2\_3**, **R3\_3**:

```ros
/interface/bridge/port
set [find where interface=ether3] internal-path-cost=25
```

At this point, a single region MSTP can be considered configured, and in general, MSTP is fully functional. It is highly recommended to configure the CIST part, but for testing purposes, it can be left with the default values. Before doing any tests, you need to enable MSTP on all bridges.

- Use the following commands on **all** devices:

```ros
/interface/bridge
set bridge protocol-mode=mstp vlan-filtering=yes
```

When MSTP regions have been configured, you can check if they are properly configured by forwarding traffic, for example, sending tagged traffic from the first device to the third device and changing the VLAN ID for the tagged traffic to observe different paths based on VLAN ID. When this is working as expected, then you can continue to configure CIST-related parameters to elect a CIST root bridge and CIST root ports. For consistency, we will choose the first device in the first region to be the CIST root bridge and to ensure consistency in case of failure, we can set a higher priority to all other bridges.

- Use the following commands on **R1\_1:**

```ros
/interface/bridge
set bridge priority=0x1000
```

- Use the following commands on **R1\_2**:

```ros
/interface/bridge
set bridge priority=0x2000
```

- ...

- Use the following commands on **R3\_3**:

```ros
/interface/bridge
set bridge priority=0x9000
```

We also need to elect a root port on each bridge; for simplicity, we will choose the port that is closest to **R1\_1** as the root port and has the fewest hops. At this point, the procedure to elect root ports is the same as the procedure in (R)STP.

- Use the following commands on **R3\_3:**

```ros
/interface/bridge/port
set [find where interface=ether2] path-cost=30
set [find where interface=ether3] path-cost=40
set [find where interface=ether4] path-cost=20
```

- Use the following commands on **R1\_3** and **R2\_3:**

```ros
/interface/bridge/port
set [find where interface=ether2] path-cost=20
set [find where interface=ether3] path-cost=30
```

- Use the following commands on **R1\_2**:

```ros
/interface/bridge/port
set [find where interface=ether1] path-cost=30
```
