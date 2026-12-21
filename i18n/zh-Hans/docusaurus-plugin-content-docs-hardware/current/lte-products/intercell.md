---
title: "Intercell"
slug: /intercell
source: https://manual.mikrotik.com/hardware/intercell
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![Intercell 10 B38+B39 outdoor LTE base station.](/img/16dc8e4c820a14bb.jpg)

Intercell 10 B38+B39 是一款室外双载波时分双工 LTE（TDD-LTE）基站。每个载波支持 2×2 MIMO，每个射频（RF）通道的输出功率为 10 W，四个射频通道的总输出功率为 40 W。

## 快速开始 {#quick-start}

1. 将外部天线和以太网线缆连接到 **扩展插槽和端口** 中所述的接口。
2. 按照 **供电** 中所述连接 48 V DC 电源。
3. 将笔记本电脑连接到设备以进行配置。设备支持 DHCP 和静态 IP 地址分配。
4. 如需通过默认维护 IP 地址访问，将笔记本电脑的 IP 地址设置为 `192.168.200.100/24`，并在 Web 浏览器中打开 `https://192.168.200.200`。
5. 使用用户名 `admin` 和密码 `MikroTik` 登录。
6. 按照 **配置** 中所述配置网络、回传和无线参数。

## 供电 {#powering}

电源接口接受 **48 V DC**。包装内含电源线和接头，但**不含电源**。最大负载下功耗可达 **200 W**。

1. 将随附的电源线连接到 48 V DC 电源。
2. 将电源线接头连接到设备。

以太网连接请使用随附的 RBGESP 浪涌保护器。

## 配置 {#configuration}

通过设备的 Web 界面进行配置。安装和配置必须由具备资质的人员执行。

### 网络架构 {#network-architecture}

![Small-cell network architecture with an LTE base station, management system, HeNB gateway, and EPC.](/img/21c6e7c105370179.webp)

网络组件具有以下作用：

- **Home eNodeB（HeNB）：** LTE 基站为用户设备（UE）提供服务。
- **网络管理系统（NMS）/ HeNB 管理系统（HeMS）：** 管理系统提供小基站生命周期管理，并支持 TR-181 和 TR-196 数据模型。
- **HeNB-GW：** HeNB 与移动性管理实体（MME）之间的网关，用于汇聚控制面和用户面流量，并提供 S1/X2 代理功能。

### 配置流程 {#configuration-flow}

先配置网络接入，再配置回传和射频参数。完成配置后启用射频发射。

![Configuration sequence: sign in to the web interface, configure backhaul parameters, then configure radio parameters.](/img/e5900ccff294301a.webp)

**WAN** 接口为 SFP 端口，在网络配置中标识为 **ID1**。**LAN** 接口为以太网端口，标识为 **ID2**。若设备通过 DHCP 获取 IP 地址，请使用 MAC 扫描查找该地址。

静态 IP 地址分配：

1. 将计算机的 IP 地址设置为 `192.168.200.100/24`。
2. 直接连接到 HeNB WAN 接口并打开 `https://192.168.200.200`。使用用户名 `admin` 和密码 `MikroTik` 登录。
3. 在网络配置中，将 **Address Type** 设置为 **Static**，然后输入网络的 **IPv4 address** 和 **Mask**。

   ![Network configuration with static IPv4 address and mask fields.](/img/01a219db677e79dc.webp)

4. 检查已配置的接口和 IP 地址。

   ![IP interface list showing DHCP and static address assignments.](/img/28b49dd898601c00.webp)

5. 选择 **Submit**。HeNB 将重启以应用配置。
6. 将 HeNB WAN 接口重新连接到网络，并通过 HTTPS 使用其配置的 IP 地址登录。

### 回传参数 {#backhaul-parameters}

打开 **Management → Cell**，将 **S1SigLinkServer** 设置为 MME 或 HeNB 网关的 IP 地址。

![Cell configuration with the S1SigLinkServer backhaul address highlighted.](/img/3baf82dbfd4fe798.webp)

### 无线参数 {#radio-parameters}

本节中的数值仅为示例。根据实际 LTE 网络设置网络标识符和无线参数。

#### 计算发射功率 {#calculate-transmit-power}

根据 **ReferenceSignalPower** 和与带宽相关的基础值计算发射功率：

- **每个天线：** `ReferenceSignalPower + Base`，单位为 dBm。
- **两个天线合并：** `ReferenceSignalPower + Base + 3`，单位为 dBm。

| Bandwidth | Base (dB) |
| --- | --- |
| 1 MHz | 19 |
| 3 MHz | 23 |
| 5 MHz | 25 |
| 10 MHz | 28 |
| 15 MHz | 30 |
| 20 MHz | 31 |

:::warning
每个天线不得超过 **40 dBm**。启用射频发射前请先计算发射功率；功率过高可能损坏功率放大器。
:::

在 20 MHz 下，**ReferenceSignalPower** 为 `-14` 时，每个天线的功率为 `-14 + 31 = 17 dBm`。值为 `9` 时，功率为 `9 + 31 = 40 dBm`，即该产品的最大值。

在 **Management → Cell** 中配置通用参数：

| Parameter | Example value |
| --- | --- |
| Duplex Mode | `TDD` |
| TAC | `10` |
| PLMNID | `00666` |

![Common cell configuration with duplex mode, TAC, and PLMNID.](/img/05fffcdd62825b0a.webp)

#### 配置 Cell 1 射频参数 {#configure-cell-1-radio-parameters}

打开 **Cell1** 选项卡，并配置以下示例值：

| Parameter | Example value |
| --- | --- |
| CellIdentity | `257` |
| CandidateARFCNList | `38400` |
| CandidatePCIList | `0..503` |
| FreqBandIndicator | `39` |
| DL Bandwidth | `100` |
| UL Bandwidth | `100` |
| ReferenceSignalPower | `-14` |

![Cell1 radio parameters for LTE band 39.](/img/6dc0e27d1efa168b.webp)

**CandidateARFCNList** 指定下行 E-UTRA 绝对射频信道号（EARFCN）；HeNB 会自动配置上行 EARFCN。HeNB 从 **CandidatePCIList** 中选择物理小区标识（PCI），范围为 `0..503`。

带宽字段使用资源块值：**20 MHz → 100**，**15 MHz → 75**，**10 MHz → 50**，**5 MHz → 25**。将 **UL Bandwidth** 设置为与 **DL Bandwidth** 相等。

#### 配置 Cell 2 无线参数 {#configure-cell-2-radio-parameters}

打开 **Cell2** 选项卡并配置以下示例值。EARFCN、PCI 和带宽的约定与 Cell1 相同。

| Parameter | Example value |
| --- | --- |
| CellIdentity | `258` |
| CandidateARFCNList | `37900` |
| CandidatePCIList | `0..503` |
| FreqBandIndicator | `38` |
| DL Bandwidth | `100` |
| UL Bandwidth | `100` |
| ReferenceSignalPower | `-14` |

![Cell2 radio parameters for LTE band 38.](/img/6afda40fe0976bfb.webp)

配置两个小区并检查发射功率后，启用 **AdminState** 以开启射频发射。选择 **Submit**；HeNB 将重启以应用配置。

#### 检查 RF 状态 {#checking-the-rf-status}

打开 **Management → Cell**，在 **Cell1** 和 **Cell2** 选项卡上检查 **OpState**。值为 **True** 表示无线小区已成功建立。

![Cell status showing OpState and the radio parameters in use.](/img/da38d2ba9ac1851c.webp)

## 安装 {#mounting}

设备专为户外使用设计，防护等级为 **IP66**。安装时使线缆入口朝下，并使用屏蔽 Cat6 电缆。随附的安装五金件支持壁挂安装或杆式安装，适用杆径为 **50–120 mm**。

:::warning
设备重达 **25 kg**。安装必须由具备资质的人员执行。
:::

1. 拆开安装框架和附件的包装。

   ![Intercell chassis and separate mounting frame.](/img/677940ea2aad1457.webp "Mounting illustration")

2. 杆式安装时，使用四块固定板、四颗 M12 螺栓和四个 M12 螺母固定框架。将每颗螺栓依次穿过安装框架、固定板和托架，然后拧紧固定。

   ![Mounting frame attached to a pole with fixing plates and M12 bolts.](/img/9ce330e0e7350b7d.webp "Mounting illustration")

3. 在机箱下部四个固定螺丝下方留出 **3 mm** 的间隙，使螺丝能够卡入安装框架。

   ![Chassis fixing screws with a 3 mm gap for the mounting frame.](/img/6a8b4a8083d988a8.webp "Mounting illustration")

4. 将机箱放置在框架上，使两侧的螺丝卡入固定孔。

   ![Intercell chassis seated in the mounting frame.](/img/bbc68dda840ffadc.webp "Mounting illustration")

5. 拧紧并固定全部八颗螺丝，完成安装。

   ![Secured chassis with the mounting screw positions marked.](/img/65cd7238d2893837.webp "Mounting illustration")

## 接地 {#grounding}

将安装基础设施（包括塔架和桅杆）和设备都进行接地。将接地线连接到设备的接地螺钉，并将另一端连接到已接地的桅杆。

电源接口防雷标准：**GB/T 17626.5** 和 **IEC 61000-4-5**。

## 扩展插槽和端口 {#expansion-slots-and-ports}

图中的数字标识了连接器和指示灯：

![Intercell connector panel with numbered power, antenna, indicator, Ethernet, and SFP positions.](/img/bc9e352c53b5b238.webp)

1. 电源接口。
2. 天线接口。
3. 电源指示灯 LED。
4. 活动指示灯 LED。
5. GPS 天线接口。
6. SNIFF 天线接口。
7. 以太网接口。
8. SFP 接口。

## 硬件规格 {#hardware-specifications}

| 规格 | 值 |
| --- | --- |
| LTE 频段 | TDD B38：2570–2620 MHz。TDD B39：1880–1920 MHz。 |
| 信道带宽 | 5、10、15 或 20 MHz。 |
| 20 MHz 下每载波的峰值速率 | 下行：140 Mbps（256QAM，SF2）。上行：30 Mbps（64QAM，SF1）。 |
| 20 MHz 下载波聚合的峰值速率 | 下行：280 Mbps（256QAM，SF2）。上行：60 Mbps（64QAM，SF1）。 |
| 用户容量 | 2 × 196 个 RRC 连接用户和 2 × 96 个活跃用户。 |
| 同步 | GPS、IEEE 1588v2 和网络监听。 |
| 回传接口 | 1 个 RJ45 千兆以太网端口和 1 个 SFP 光端口。 |
| 射频接口 | 6 个：4 个天线接口、1 个嗅探器接口和 1 个 GPS/BeiDou 接口。 |
| 最大输出功率 | 每个天线 40 ± 1 dBm。配置发射功率，使其保持在 40 dBm 限制以内。 |

## 配件 {#accessories}

该包装包含：

- 带插头的电源线。不含电源。
- [S-31DLC20D SFP 模块](https://mikrotik.com/product/S-31DLC20D-181)。
- [RBGESP 以太网浪涌保护器](https://mikrotik.com/product/rbgesp)。
- N/SMA-JK 转接头。
- GPS 和 sniffer 连接器的防雷保护。
- 安装支架。
- 大型立杆安装配件。

SFP 模块兼容性请参阅 [MikroTik 有线接口兼容性表](./docs/wired-connections/mikrotik-wired-interface-compatibility/)。

## 升级示例 {#upgrade-example}

[下载固件升级示例（PDF）](./img/intercell-upgrade-example.pdf)，其中包含检查固件版本、选择镜像以及验证升级的截图。

## B38 配置示例 {#b38-configuration-example}

[下载 B38 配置示例（PDF）](./img/intercell-b38-cfg-example.pdf)，其中包含用于将小区配置适配到频段 38 并重启设备的截图。

## Intercell 内置 EPC {#intercell-built-in-epc}

[下载内置 EPC 配置文档（PDF）](./img/intercell-built-in-epc.pdf)，内容涵盖网络拓扑、演进分组核心网（EPC）参数和用户配置。

## 通过串口控制台重置配置 {#reset-configuration-through-the-serial-console}

[下载串口控制台重置说明（PDF）](./img/intercell-reset-serial-console.pdf)，其中包括机箱访问、串口连接和配置文件移除。

:::warning
串口控制台操作会移除配置文件，并在重启后恢复默认配置。
:::

## 配置导入 {#configuration-import}

[下载配置导入示例（PDF）](./img/intercell-cfg-import.pdf)，涵盖数据模型版本匹配，以及 Device 和 Cndata 配置文件的导入。

## 监控 {#monitoring}

[下载协议栈日志查看器文档（PDF）](./img/intercell-monitoring.pdf)，内容涵盖监控工具和日志分析。

## 完整的双载波配置 {#full-dual-carrier-configuration}

[下载完整的双载波配置文档（PDF）](./img/intercell-dual-carrier-configuration.pdf)，内容涵盖初始设置、网络和无线电配置以及维护。

## 操作系统支持 {#operating-system-support}

该设备运行 Intercell HeNB 软件。不支持 RouterOS。
