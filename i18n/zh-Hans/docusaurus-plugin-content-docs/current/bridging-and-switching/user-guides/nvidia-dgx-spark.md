---
sidebar_key: "bridging-and-switching/user-guides/nvidia-dgx-spark"
title: "NVIDIA DGX Spark clusters"
description: 'Plan an NVIDIA DGX Spark cluster with a MikroTik switch: choose the hardware, configure the switch and the units, and find example model servers for a small team.'
tags:
  - 'qos'
  - 'roce'
  - 'pfc'
  - 'mtu'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/nvidia-dgx-spark
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T15:14:54.193Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

NVIDIA DGX Spark 是一台配备 128 GB 内存的桌面 AI 计算机。将多台设备连接成集群，即可运行单台设备无法容纳的模型，或与团队共享本地 AI 助手。当多台设备分担工作时，即使模型能在一台设备上运行，回答速度也会更快。

按本页所述配置的 MikroTik 交换机，可让模型跨多台设备运行，速度与设备间直连电缆相当，并具备直连电缆所不具备的能力。每台设备都通过一根高速电缆与其他设备互通，因此无需重新布线，即可增加设备或将它们拆分为独立的模型服务器。同一网络还可分发模型文件、在模型运行时承载其他传输，并在保留可用端口的情况下将设备连接到存储服务器或路由器。

本页帮助您选择设备数量和交换机。随后介绍两个四台设备的网络：每台设备 100 Gbit/s 的 CRS504，以及每台设备 200 Gbit/s 的 CRS804。[示例配置](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#example-setups) 在任一网络上运行 DeepSeek V4.1 Flash，作为小型团队的编程助手，源代码保留在办公室内。

## 规划集群 {#plan-the-cluster}

选择足够多的单元来容纳要运行的模型，然后决定如何在用户之间共享这些单元。模型服务器是运行模型并响应请求的软件；一台服务器可以使用多个单元。

| 目标 | 单元数 | 交换机示例 | 模型服务器 |
| :-- | :-- | :-- | :-- |
| 运行单个单元无法容纳的模型 | 2 到 4，具体取决于模型的内存需求 | CRS504 或 CRS804 | 一台服务器使用全部单元 |
| 为一个或少数用户提供更快的响应 | 4 | CRS504 或 CRS804 | 一台服务器使用全部四个单元 |
| 在用户较多时提高总吞吐量 | 4 | CRS504 或 CRS804 | 如果模型可容纳于两个单元，考虑使用两台服务器，每台各两个单元 |
| 在模型运行时于单元之间复制大文件 | 4 | CRS804 | 将模型流量与批量流量分开 |

例如，DeepSeek V4 Flash（167 GB）可在两个单元上运行。更大的 DeepSeek V4.1 Flash（510 GB）无法容纳于两个单元；[示例配置](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#example-setups)使用四个单元，并在每个单元的磁盘上放置一份模型副本。

### 集群规模与服务器布局 {#cluster-size-and-server-layout}

对于可容纳在两个单元上的模型，四个单元既可以运行一台共享服务器，也可以运行两台独立服务器：

- 一台四单元服务器可为单个用户提供更快的回复。例如，DeepSeek V4 Flash 在两个单元上为单个用户生成约 54 tok/s，在四个单元上生成 82 tok/s。
- 在大量并发请求下，两台两单元服务器可以生成更多文本。这种做法在何种情况下有帮助取决于模型、提示长度和服务器设置；请根据你的工作负载比较两种布局。
- 在决定拆分集群之前，请检查服务器的请求上限（`--max-num-seqs`）。超过该上限的请求会在队列中等待。提高上限有助于共享服务器服务更多用户，前提是内存足以容纳这些用户的上下文。

## 选择交换机 {#choose-a-switch}

在仅承载集群流量的网络中，CRS504 适合四个单元。CRS804 为每个单元提供 200 Gbit/s，适合还承载批量传输的网络。

本页示例在 CRS504 或 CRS804 上使用四台设备。下表列出各交换机在所述链路速率下可连接的设备数量。

| 交换机 | 用于设备的端口 | 以所列速率连接的设备 | 每台设备链路速率 |
| :-- | :-- | :-- | :-- |
| CRS504-4XQ-IN | 4 × 100G QSFP28 | 4 | 100 Gbit/s |
| CRS520-4XS-16XQ-RM | 16 × 100G QSFP28 | 16 | 100 Gbit/s |
| CRS804-4DDQ-hRM | 4 × 400G QSFP56-DD | 4；使用 400G 转 2 × 200G 分支线缆时为 8 | 200 Gbit/s |
| CRS812-8DS-2DQ-2DDQ-RM | 2 × 400G QSFP56-DD，2 × 200G QSFP56 | 6；在 400G 端口上使用分支线缆 | 200 Gbit/s |

- **文本生成：** [DeepSeek V4.1 Flash 示例](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash)的模型服务器在 100 和 200 Gbit/s 下运行速度相近。更快的网络链路本身并不意味着更快的回答。更快的 [spark-ds41f](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/spark-ds41f) 服务器在 200 Gbit/s 下读取长提示词约快 13%，并发处理 16 个请求时快 8% 到 13%。
- **网络容量：** 200 Gbit/s 链路使模型加载、存储流量和长提示词获得两倍容量。任务完成速度能提升多少取决于工作负载。NVIDIA 的交换式 DGX Spark 配置规定每台设备为 200 Gbit/s。
- **其他设备：** 存储服务器或通往另一台交换机的链路也要占用一个端口。四台设备会占用 CRS504 的全部四个 QSFP 端口。
- **线缆：** 每台设备使用一根 QSFP 线缆连接到交换机，速率与交换机端口一致（参见[线缆与链路](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#cables-and-links)）。表中的分支线缆选项将一个 400 Gbit/s 交换机端口拆分为两个 200 Gbit/s 连接，每台设备一个。还需计入每台设备单独连接办公网络的 Ethernet 连接，以及对交换机管理端口的访问。
- **共享流量：** CRS504 和 CRS804 均支持 Priority-based Flow Control (PFC)，可在与批量传输共享的网络中保护模型流量。仅用于集群的 100 Gbit/s 网络无需流控，如 CRS504 示例所示。CRS804 示例使用 PFC。CRS812 与 CRS804 使用相同的交换芯片（98DX7335）。各交换机型号的支持情况请参阅 [QoS 设备支持](/docs/bridging-and-switching/quality-of-service#qos-device-support)。

## 示例配置 {#example-setups}

两个示例均在四个单元上运行 DeepSeek V4.1 Flash，使用本页的 CRS504 或 CRS804 网络，作为小型团队的编码助手。两个模型服务器通过 RDMA 在每对单元之间直接交换数据；交换机通过一根线缆将每个单元连接到其余所有单元。

| 示例 | 单用户速度 | 八用户时每用户速度 | 配置 |
| :-- | --: | --: | :-- |
| [面向小型团队的 DeepSeek V4.1 Flash](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash) | 75–80 tok/s | 26 tok/s | 现成的 vLLM 镜像 |
| [使用 spark-ds41f 加速 DeepSeek V4.1 Flash](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/spark-ds41f) | 97–99 tok/s | 32–33 tok/s | 从源码构建的镜像，需更改每个单元 |

上述速度包含模型的思考 token。

## 开始之前 {#before-you-begin}

每台 DGX Spark 都有一个带两个 QSFP 端口的 ConnectX-7 网络适配器。集群网络也称为交换网络；示例将其与办公网络分开。

- 每台设备都有一根线缆，从其第一个 QSFP 端口（即带有接口 `enp1s0f0np0` 和 `enP2p1s0f0np0` 的那个端口）连接到交换机。
- 所连接端口的两个网络接口在 NetworkManager 配置文件中均具有持久 IPv4 地址。
- 管理流量（SSH、模型下载、模型服务器的用户）使用设备的另一个网络端口，而不是集群交换网络。
- 本页中的命令使用 `nmcli`、`mlnx_qos`、`ethtool`、`show_gids` 和 `ib_write_bw`。DGX OS 已包含这些命令。
- 交换机的 QSFP 端口不承载其他配置，可通过其管理端口访问交换机。

对于全新设备，请遵循 NVIDIA 的[手动集群设置](https://build.nvidia.com/spark/connect-multiple-sparks/advance)，并选择交换式拓扑。在运行 NVIDIA 的设置助手之前，先创建交换机示例中所述的网桥。下表列出了本页通篇使用的地址。如果您的设置分配了不同的地址，请在网络检查、模型复制命令和服务器脚本中替换这些地址，包括其子网范围。

| Unit | `enp1s0f0np0` (RDMA device `rocep1s0f0`) | `enP2p1s0f0np0` (RDMA device `roceP2p1s0f0`) |
| :-- | :-- | :-- |
| 1 | 192.168.100.21/24 | 192.168.101.21/24 |
| 2 | 192.168.100.22/24 | 192.168.101.22/24 |
| 3 | 192.168.100.23/24 | 192.168.101.23/24 |
| 4 | 192.168.100.24/24 | 192.168.101.24/24 |

这两个接口是同一 QSFP 端口的两个 PCIe 功能，因此一根线缆同时承载二者。每个接口的速率约为 100 Gbit/s。在 100 Gbit/s 链路上，仅第一个接口即可达到链路速率。在 200 Gbit/s 链路上，应用程序必须同时使用两个接口。

```mermaid
graph TB
    lan["<b>Office LAN switch</b><br />SSH, model downloads,<br />model server users"]
    s1["<b>DGX Spark 1</b><br />192.168.100.21<br />192.168.101.21"]
    s2["<b>DGX Spark 2</b><br />192.168.100.22<br />192.168.101.22"]
    s3["<b>DGX Spark 3</b><br />192.168.100.23<br />192.168.101.23"]
    s4["<b>DGX Spark 4</b><br />192.168.100.24<br />192.168.101.24"]
    sw["<b>MikroTik switch: cluster fabric</b><br />bridge1, jumbo frames,<br />PFC on the CRS804"]
    lan -.- s1 & s2 & s3 & s4
    s1 & s2 & s3 & s4 --- sw
```

实线是集群互连网络的 QSFP 线缆。虚线是各单元通过办公室自有交换机连接到办公网络的以太网连接。两个网络保持隔离：互连网络仅承载各单元之间的流量。

### 线缆与链路 {#cables-and-links}

DGX Spark 的 QSFP 端口最高支持 200 Gbit/s。使用与交换机端口速率匹配的直连铜缆（DAC）将每个单元连接到交换机：

| 交换机 | 每单元链路速率 | 每个单元所用线缆 |
| :-- | :-- | :-- |
| CRS504、CRS520 | 100 Gbit/s | 100G QSFP28 DAC，例如 MikroTik XQ+DA0001（1 m）或 XQ+DA0003（3 m） |
| CRS804、CRS812 | 200 Gbit/s | 200G QSFP56 DAC（200GBASE-CR4），或用于一个交换机端口上两个单元的 400G QSFP56-DD 转 2 × 200G QSFP56 分支线缆 |

100G QSFP28 线缆也适用于 CRS804 和 CRS812 的 400G 端口，此时该单元以 100 Gbit/s 连接。

交换机和各单元会自动建立链路。完成布线后，检查每个连接单元的交换机端口，例如：

```routeros
/interface/ethernet/monitor qsfp28-1-1 once
```

正常工作的链路会显示 `status: link-ok` 和 `rate: 100Gbps`，在 CRS804 上则为 `200Gbps`。`sfp-vendor-part-number` 行标明了线缆的型号。在单元上，`ethtool enp1s0f0np0` 显示相同的速率和 `Link detected: yes`。如果链路无法建立，请参阅[故障排查](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#troubleshoot)。

### 集群网络的工作原理 {#how-the-cluster-network-works}

这些设备通过基于 Converged Ethernet version 2（RoCEv2）的远程直接内存访问（RDMA）交换数据。RoCEv2 可恢复丢失的数据包，但速度较慢：当多台设备同时向一台设备发送批量流量时，未启用流控的交换机会丢弃数据包，传输速度会急剧下降。

模型服务器自身的流量远低于链路速率（参见[模型服务器的网络负载](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#network-load-of-a-model-server)），因此仅承载集群推理流量的网络无需流控。CRS504 示例仅使用巨型帧。基于优先级的流控（PFC）会暂停某一流量类别的发送方，而不是丢弃其数据包，并且不影响其他类别。CRS804 示例将 PFC 与 ECN 结合使用，使推理流量在 200 Gbit/s 下保持无损且高速，即使同时存在批量传输也是如此。

## 以 100 Gbit/s 将四台设备连接到 CRS504 {#connect-four-units-to-a-crs504-at-100-gbits}

一个团队在四台 DGX Spark 设备上运行编程助手，每台设备通过一根 100 Gbit/s 线缆连接到 CRS504-4XQ。该网络仅承载集群的推理流量，因此配置无需流控：硬件卸载网桥、巨型帧和前向纠错。要在同一网络上承载存储或其他批量传输，请按 CRS804 示例使用 PFC。

### 配置交换机 {#configure-the-switch}

将连接各设备的四个端口加入同一个网桥。硬件卸载会以线速转发这些端口的流量。将集群的所有端口保留在同一个网桥中：在此交换机上，只有一个网桥会进行硬件卸载（请参阅[单个交换芯片上的网桥](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#bridges-on-a-single-switch-chip)）。如果交换机已有包含这些端口的网桥，请跳过此步骤。

```routeros
/interface/bridge/add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=qsfp28-1-1
add bridge=bridge1 interface=qsfp28-2-1
add bridge=bridge1 interface=qsfp28-3-1
add bridge=bridge1 interface=qsfp28-4-1
```

为巨型帧设置 L2MTU，并在四个端口上启用 Reed-Solomon 前向纠错（RS-FEC）：

```routeros
/interface/ethernet
set [find name~"qsfp28-"] l2mtu=9500
set [find name~"qsfp28-.-1"] fec-mode=fec91
```

网桥在硬件中转发各设备的帧，`l2mtu` 设置端口可接受的最大帧。端口保留默认的 `mtu` 1500，该值仅适用于交换机自身路由或发送的数据包。

在默认 `fec-mode=auto` 下，100 Gbit/s 端口不启用前向纠错。设备也以这种方式连接，但链路随后会损坏部分数据包，因此在交换机上设置 `fec91`；设备会自动跟随。在 200 Gbit/s 下（如 CRS804 上），交换机和设备会自动协商使用 RS-FEC。

:::note
更改 `l2mtu` 或 `fec-mode` 会使链路重启几秒钟。请在启动模型服务器之前完成更改。
:::

### 配置设备 {#configure-the-units}

在已连接端口的两个网络接口上将 MTU 设置为 9000。以下命令会在每个接口的 NetworkManager 配置文件中设置该值，使其在重启后仍然保留，并将每个配置文件绑定到对应接口：

```bash
for i in enp1s0f0np0 enP2p1s0f0np0; do
  c=$(nmcli -g GENERAL.CONNECTION device show $i)
  sudo nmcli connection modify "$c" 802-3-ethernet.mtu 9000 \
      connection.interface-name $i
  sudo ip link set $i mtu 9000
done
```

在 100 Gbit/s 速率下，模型服务器使用第一个接口：向其 Container 传入 `NCCL_IB_HCA=rocep1s0f0`。

### 检查网络 {#check-the-network}

从每台设备向其他每台设备的两个地址各发送一个全尺寸数据包。当该路径上的某个端口或某台设备的 MTU 较小时，Ping 就会失败，因此一对能通并不能证明其他各对也能通。例如，从设备 1 到设备 2：

```bash
ping -c 3 -M do -s 8972 192.168.100.22
ping -c 3 -M do -s 8972 192.168.101.22
```

在交换机上，检查四个网桥端口是否带有 `H`（硬件卸载）标志：

```routeros
/interface/bridge/port/print
```

## 使用 PFC 将四台设备以 200 Gbit/s 连接到 CRS804 {#connect-four-units-to-a-crs804-at-200-gbits-with-pfc}

同一团队还在各设备之间复制模型文件，并在集群上运行第二个作业。四台设备连接到 CRS804-4DDQ，每台各用一条 200 Gbit/s 线缆。PFC 在流量类别 3 中保持推理流量无损，并且只暂停向繁忙端口发送数据的设备。显式拥塞通知（ECN）使这些设备在交换机不得不暂停它们之前先降速，因此队列保持较短，推理流量不会排在批量数据之后等待。批量 RDMA 传输可以共享流量类别 3：它们不丢包，文本生成也能保持大部分速度（参见 [批量传输与文本生成](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#bulk-transfers-and-text-generation)）。将其他批量流量（例如通过 TCP 进行的文件复制）留在默认类别：交换机在拥塞时会丢弃这些流量，而其协议会自动恢复。所有流量仍共享链路带宽和各设备的网络适配器。代价是需要在交换机和每台设备上配置 QoS，并且模型服务器必须标记其 RDMA 流量。

PFC 在两个方向上都会生效。交换机暂停向繁忙端口发送数据的设备，而接收设备也会暂停交换机：其两个网络接口各承担约 100 Gbit/s，因此无法总是在单个接口上承受 200 Gbit/s 的突发流量。如果没有 PFC，例如仅使用 ECN，接收设备会在其网络适配器中丢弃数据包。应将 ECN 与 PFC 配合使用，而不是用 ECN 取代 PFC。

Fabric 网桥上的其他设备（例如路由器或存储服务器）在默认类别中发送流量。此类流量即使只有几个 Gbit/s，对文本生成的影响也很小。如果这些设备发送组播，请启用 IGMP snooping，以免网桥将其泛洪到每台设备和交换机 CPU（参见 [Bridge IGMP/MLD snooping](/docs/bridging-and-switching/user-guides/bridge-igmp-mld-snooping)）。

### 配置交换机 {#configure-the-switch-1}

将这四个端口加入同一个网桥，并为巨型帧设置 L2MTU，与 CRS504 上的做法相同：

```routeros
/interface/bridge/add name=bridge1
/interface/bridge/port
add bridge=bridge1 interface=qsfp56-dd-1-1
add bridge=bridge1 interface=qsfp56-dd-2-1
add bridge=bridge1 interface=qsfp56-dd-3-1
add bridge=bridge1 interface=qsfp56-dd-4-1
/interface/ethernet
set [find name~"qsfp56-dd-"] l2mtu=9500
```

将 RoCEv2 流量（DSCP 26）映射到流量类别 3，将拥塞通知数据包（DSCP 48）映射到流量类别 6。为流量类别 3 创建 PFC 配置文件，暂停阈值为 10%，恢复阈值为 5%，并将其应用到这四个端口。这些端口信任数据包的 DSCP 值（`trust-l3=keep`）。为流量类别 3 开启 ECN 标记，并设置 `wred-threshold=high`，使交换机在配置允许的范围内尽可能早地标记。交换机使用其 WRED 机制，在 WRED 原本会丢弃数据包的位置改为标记，因此 WRED 阈值同样适用于 ECN 标记。此处的队列都不会通过 WRED 丢弃数据包。在本示例的 10% 暂停阈值下，无论 `wred-threshold` 取何值，CRS804 都在同一水平进行标记。当取值映射到不同的填充水平时，`high` 标记得最早。

```routeros
/interface/ethernet/switch/qos/profile
add dscp=26 name=roce traffic-class=3
add dscp=48 name=cnp traffic-class=6
/interface/ethernet/switch/qos/priority-flow-control
add name=pfc-tc3 rx=yes traffic-class=3 tx=yes \
    pause-threshold=10% resume-threshold=5%
/interface/ethernet/switch/qos/port
set [find name~"qsfp56-dd-.-1"] pfc=pfc-tc3 trust-l3=keep
/interface/ethernet/switch/qos/tx-manager/queue
set [find traffic-class=3] ecn=yes
/interface/ethernet/switch/qos/settings
set wred-threshold=high
```

当流量类别 3 的队列增长时，交换机会用 ECN 标记其数据包。接收单元用拥塞通知数据包进行应答，发送方在其数据达到暂停阈值之前减慢速度。PFC 仅在突发流量来得更快时，才暂停向繁忙端口发送的单元：在空闲无损缓冲区的 10% 处暂停，并在低于该值 5% 时允许该单元再次发送。其他单元继续发送。PFC 接收还需要队列 3 的出向速率，交换机会在这些端口上自行设置该速率。其他取值请参阅 [PFC 阈值与 ECN](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#pfc-thresholds-and-ecn)。

The queue schedule stays at its default, which sends traffic class 3 before the default class and gives traffic class 6 strict priority (see [Traffic classes](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#traffic-classes)).

### Configure the units {#configure-the-units-1}

Set the MTU to 9000 on both interfaces as for the CRS504. Then make each unit trust the DSCP value, run PFC on priority 3 and stop 802.3x pause frames. A unit maps DSCP 26 to priority 3. The units answer ECN marks and slow down by themselves: their RoCE congestion control is on by default.

These settings do not stay after a restart, so a service applies them at every start of the unit, before Docker starts. Create and start the service on every unit:

```bash
sudo tee /etc/systemd/system/fabric-qos.service > /dev/null <<EOF
[Unit]
Description=PFC on priority 3 for the cluster fabric
Requires=sys-subsystem-net-devices-enp1s0f0np0.device
After=sys-subsystem-net-devices-enp1s0f0np0.device
Requires=sys-subsystem-net-devices-enP2p1s0f0np0.device
After=sys-subsystem-net-devices-enP2p1s0f0np0.device
Before=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=mlnx_qos -i enp1s0f0np0 --trust=dscp --pfc=0,0,0,1,0,0,0,0
ExecStart=mlnx_qos -i enP2p1s0f0np0 --trust=dscp --pfc=0,0,0,1,0,0,0,0
ExecStart=-ethtool -A enp1s0f0np0 rx off tx off
ExecStart=-ethtool -A enP2p1s0f0np0 rx off tx off

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl enable --now fabric-qos
```

Check that `mlnx_qos -i enp1s0f0np0` prints `Priority trust state: dscp` and, in its PFC section, `enabled 0 0 0 1 0 0 0 0`.

### Mark the traffic and use both interfaces

Pass these settings to the model server's container on every unit, for example with `docker run -e`:

| Setting | Value | What it does |
| :-- | :-- | :-- |
| `NCCL_IB_HCA` | `rocep1s0f0,roceP2p1s0f0` | NCCL uses both RDMA devices of the port. |
| `NCCL_IB_MERGE_NICS` | `1` | NCCL combines the two devices into one 200 Gbit/s connection. |
| `NCCL_IB_TC` | `106` | NCCL marks its RDMA traffic with DSCP 26. |
| `B12X_ROCE_TRAFFIC_CLASS` | `106` | NVIDIA's RDMA all-reduce in the vLLM image of the [DeepSeek V4.1 Flash example](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash) marks its traffic the same way. |

The value 106 is DSCP 26 with the ECN-capable bits set, which the switch maps to traffic class 3. Other RDMA software, also for bulk transfers, has its own traffic class setting; set it to 106 too. Leave other bulk traffic unmarked.

### Check the network {#check-the-network-1}

Check jumbo frames and the bridge as for the CRS504. Then print the QoS port settings:

```routeros
/interface/ethernet/switch/qos/port/print
```

A `;;;` comment line under a port names a setting that the port is missing.

### Test PFC under load

Pause frames appear only under congestion: with no traffic, or with one sender for each receiver, the pause counters stay at 0. This test creates congestion on purpose. Units 2 and 3 send to unit 1 at the same time on both interfaces, so that unit 1's port receives twice its link rate, and the switch must pause the senders instead of dropping their packets. The test traffic is marked for the lossless class (`--tclass=106 -S 3`).

1. Reset the counters on the switch:

   ```routeros
   /interface/ethernet/reset-counters [find name~"qsfp56-dd-.-1"]
   ```

2. On each unit, find the RoCEv2 GID index of both RDMA devices: the line of `show_gids` with `v2` and the IPv4 address of the interface. Use the index of `rocep1s0f0` as `<GID1>` and that of `roceP2p1s0f0` as `<GID2>` in the following commands.
3. On unit 1, start one receiver for each sender on each interface:

   ```bash
   for p in 18601 18602; do
     ib_write_bw -d rocep1s0f0 -x <GID1> -F --report_gbits \
         --tclass=106 -S 3 -s 65536 -q 4 -D 10 -p $p &
   done
   for p in 18603 18604; do
     ib_write_bw -d roceP2p1s0f0 -x <GID2> -F --report_gbits \
         --tclass=106 -S 3 -s 65536 -q 4 -D 10 -p $p &
   done
   wait
   ```

4. On units 2 and 3, start the senders at the same time. Unit 2 uses ports 18601 and 18603, as here; unit 3 uses 18602 and 18604:

   ```bash
   ib_write_bw -d rocep1s0f0 -x <GID1> -F --report_gbits \
       --tclass=106 -S 3 -s 65536 -q 4 -D 10 -p 18601 192.168.100.21 &
   ib_write_bw -d roceP2p1s0f0 -x <GID2> -F --report_gbits \
       --tclass=106 -S 3 -s 65536 -q 4 -D 10 -p 18603 192.168.101.21 &
   wait
   ```

5. Read the counters on the switch:

   ```routeros
   /interface/ethernet/print stats where name~"qsfp56-dd-.-1"
   ```

On a working configuration, the receivers on unit 1 together report about 196 Gbit/s, `tx-pause` grows on the ports of units 2 and 3 and stays at 0 on the ports of units 1 and 4, and `tx-drop-queue3-packet` stays at 0. `rx-pause` can also grow on the port of unit 1: unit 1 pauses the switch when one of its interfaces receives faster than it can take. On units 2 and 3, `rx_prio3_pause` grows:

```bash
ethtool -S enp1s0f0np0 | grep prio3_pause
```

On unit 1, the count of ECN-marked packets grows:

```bash
cat /sys/class/infiniband/rocep1s0f0/ports/1/hw_counters/np_ecn_marked_roce_packets
```

The drop counters of both interfaces of unit 1 do not grow:

```bash
for i in enp1s0f0np0 enP2p1s0f0np0; do
  ethtool -S $i | grep -e rx_discards_phy -e rx_out_of_buffer
done
```

While the senders run, the switch's lossless buffer holds a few hundred KiB, far below its capacity:

```routeros
/interface/ethernet/switch/qos/monitor once
```

A `lossless-pool-byte-use` above 1 MiB means higher thresholds than those of the example.

## Recommended network settings

The two switch examples apply these settings:

| Choice | Recommended setting | Reason |
| :-- | :-- | :-- |
| Flow control on a 100 Gbit/s fabric with only the cluster's inference traffic | None, as in the CRS504 example | The model server's traffic stays far below the link rate. |
| Flow control on a CRS804, or on a fabric shared with bulk transfers | PFC on traffic class 3 with a 10% pause threshold and a 5% resume threshold, and ECN on traffic class 3 with `wred-threshold=high` | The senders slow down before the switch has to pause them, so the queues stay short and inference traffic keeps most of its speed next to bulk transfers. |
| Frame size | MTU 9000 on the units, `l2mtu=9500` on the switch | RDMA sends the same data in fewer, larger packets. |

## Troubleshoot

- **A switch port shows `status: no-link`:** check that the monitor output shows `sfp-module-present: yes`, and that the cable is in the unit's first QSFP port: `ip -br link` on the unit shows `NO-CARRIER` on the interfaces of the port without a cable. If the cable is in the other port (`enp1s0f1np1`), move it. If a 100 Gbit/s link still does not come up, set the link speed of the switch port by hand: `/interface/ethernet/set qsfp28-1-1 auto-negotiation=no speed=100G-baseCR4`. Keep auto-negotiation on for the 200 Gbit/s links of the CRS804.
- **A CRS804 port runs at 100 Gbit/s:** the cable is a 100G QSFP28 cable. Use a 200G QSFP56 cable.
- **The full-size ping fails:** a switch port has an `l2mtu` lower than 9000, or a unit has a different MTU.
- **The pause counters stay at 0 on the CRS804:** pause frames appear only when several units send to one. Run the [PFC test](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#test-pfc-under-load).
- **`rx-fcs-error` grows on a 100 Gbit/s port:** set `fec-mode=fec91` on that port. Without forward error correction, the link comes up but corrupts some packets.
- **A 200 Gbit/s link carries only about 100 Gbit/s:** the application uses one interface. Give it both RDMA devices (`NCCL_IB_HCA`, `NCCL_IB_MERGE_NICS`).
- **NCCL finds no RoCE device after a link restart:** check with `ip -br addr` that each address is on its own interface. A NetworkManager profile that is not bound to its interface can come up on the other interface of the port; the MTU commands bind each profile.
- **`tx-drop-queue3-packet` grows on the CRS804:** check that the units trust DSCP and run PFC on priority 3 (`mlnx_qos -i enp1s0f0np0`, `systemctl status fabric-qos`), and that the QoS port print shows no comment line.
- **Text generation slows down by more than 10% while a large transfer runs:** the transfer is not marked, or it is marked for the lossless class and ECN is off on queue 3. Mark RDMA bulk transfers with traffic class 106 and use the PFC and ECN settings of the CRS804 example.

## Technical details

### Traffic classes

| Traffic | DSCP | IP traffic class | Switch traffic class | Unit priority |
| :-- | --: | --: | --: | --: |
| RoCEv2 data | 26 | 106 | 3 | 3 |
| Congestion notification packets | 48 | 192 | 6 | 6 |
| Other traffic | 0 | 0 | default | 0 |

The IP traffic class is the whole IP header byte: DSCP 26 shifted by two bits (104) plus the ECN-capable bits (2).

The default queue schedule of the switch sends traffic class 3, in the high-priority group, before the default class 1, in the low-priority group, and traffic class 6 with strict priority. The CRS804 example keeps this schedule, so inference traffic goes first when other traffic shares a port. On a network where other traffic must keep a share of the bandwidth under RDMA load, ETS can split it instead, as in the RoCE example of [Quality of Service](/docs/bridging-and-switching/quality-of-service#rdma-over-converged-ethernet-roce).

### PFC thresholds and ECN

A pause threshold is set in bytes, for example `pause-threshold=128KiB`, or as a share of the free lossless buffer, as in the CRS804 example. With the default, `auto`, RouterOS chooses thresholds that work in most configurations; the thresholds and ECN of the CRS804 example are tuned for the traffic of these units. On the CRS804, the switch rounds the value to one of a few steps, so close values behave the same. The resume threshold is the distance below the pause threshold at which a paused unit can send again.

Every threshold keeps the class lossless. The switch pauses only the units that send to a busy port, unless its whole lossless buffer reaches a global limit: then it pauses every unit (see [PFC](/docs/bridging-and-switching/quality-of-service#priority-based-flow-control-pfc)). On the CRS504, keep the pause threshold at 25% or less: it has no dynamic buffers, and at 50% two units sending to a third can make it pause all four. The CRS804 reaches its global limit only at a much higher fill level. Without ECN, the switch holds the paused units' data up to the threshold, and inference traffic that shares the class with a bulk transfer waits behind it. With ECN, the senders slow down before they reach the threshold, the queues stay short, and the threshold matters much less. ECN does not replace PFC: without PFC, packets are lost under congestion.

The size of the lossless buffer (`lossless-buffers` in `/interface/ethernet/switch/qos/settings`) and cut-through forwarding can stay at their defaults.

### Bulk transfers and text generation

This example uses a 27-billion-parameter model on four units connected to a CRS804. While two units send bulk RDMA traffic into a third at about 200 Gbit/s, text generation keeps the following share of its speed without the transfer:

| Bulk traffic | Flow control | One user | Eight users | Bulk packets lost |
| :-- | :-- | --: | --: | :-- |
| Marked (traffic class 3) | PFC 10% / 5% and ECN, as in the CRS804 example | 95% | 90% | None |
| Marked (traffic class 3) | PFC with the default thresholds, and ECN | 95% | 88% | None |
| Marked (traffic class 3) | PFC 128 KiB / 64 KiB and ECN | 95% | 81% | None |
| Marked (traffic class 3) | PFC 10% / 5%, no ECN | 90% | 85% | None |
| Marked (traffic class 3) | PFC 25% / 12%, no ECN | 87% | 85% | None |
| Marked (traffic class 3) | PFC 128 KiB / 64 KiB, no ECN | 89% | 87% | None |
| Marked (traffic class 3) | ECN, no PFC | 92% | 87% | Yes, recovered by the senders |
| Unmarked (default class) | PFC | 90% | 69% | Yes, recovered by the senders |

- With PFC and ECN as in the CRS804 example, marked bulk traffic loses nothing and costs text generation the least: the senders slow down before the switch pauses them, so the inference traffic does not wait behind bulk data. The default thresholds work about as well; a low fixed threshold such as 128 KiB costs eight users more.
- With PFC alone, the switch pauses the senders, and their inference traffic waits behind their own bulk traffic. Text generation then keeps 85–90% of its speed, whatever the threshold.
- With ECN alone, the switch drops packets under congestion, and the senders resend them.
- Unmarked bulk traffic loses packets under congestion and costs eight users the most. The senders resend what the switch drops.

### Network load of a model server

The model server of the [DeepSeek V4.1 Flash example](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash) uses NVIDIA's RDMA all-reduce, which requires each unit to communicate directly with every other unit over the cluster network. The switch provides that connectivity through one cable per unit.

A model server split across units exchanges many small messages for each generated token. The traffic stays low: on average a few Gbit/s per unit for one user, and less than 40 Gbit/s per unit for 16 users with speculative decoding. RDMA latency between two units through the switch is under 3 µs, which is a small part of the time each token takes. Link speed and switch latency therefore have little effect on text generation speed. Model loading and storage use the full link.

Long prompts send more: DeepSeek V4.1 Flash with the settings of the example sends 18 to 20 Gbit/s per unit while it reads a 100,000-token prompt, well within a 100 Gbit/s link.

With these settings, long prompts are read at a similar speed at 100 and 200 Gbit/s. A server that mostly reads long prompts can use prompt batches four times larger (`--max-num-batched-tokens 16384`): it then reads them 9 to 16% faster on 200 Gbit/s links than on 100 Gbit/s links, but with several users it pauses the text of the others for 4 to 7 s.

### LLDP and DCBX

With `lldp-dcbx=yes`, the default, the switch announces its PFC, ETS and RoCEv2 application priority settings to the units over LLDP. Set the QoS of the units by hand, as in the CRS804 example.

## Read more

- [Quality of Service](/docs/bridging-and-switching/quality-of-service)
- [Bridges on a single switch chip](/docs/bridging-and-switching/user-guides/layer2-misconfiguration#bridges-on-a-single-switch-chip)
- [MTU in RouterOS](/docs/hardware/mtu-in-routeros)

For all properties, see the CLI reference for [`/interface/ethernet/switch/qos/priority-flow-control`](/docs/cli-reference/interface/ethernet/switch/qos/priority-flow-control), [`/interface/ethernet/switch/qos/port`](/docs/cli-reference/interface/ethernet/switch/qos/port) and [`/interface/ethernet/switch/qos/profile`](/docs/cli-reference/interface/ethernet/switch/qos/profile).
