---
title: "Intercell"
slug: /intercell
source: https://manual.mikrotik.com/hardware/intercell
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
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

1. Power supply connector.
2. Antenna connectors.
3. Power indicator LED.
4. Activity indicator LED.
5. GPS antenna connector.
6. SNIFF antenna connector.
7. Ethernet connector.
8. SFP connector.

## Hardware specifications

| Specification | Value |
| --- | --- |
| LTE bands | TDD B38: 2570–2620 MHz. TDD B39: 1880–1920 MHz. |
| Channel bandwidth | 5, 10, 15, or 20 MHz. |
| Peak rate per carrier at 20 MHz | Downlink: 140 Mbps (256QAM, SF2). Uplink: 30 Mbps (64QAM, SF1). |
| Peak rate with carrier aggregation at 20 MHz | Downlink: 280 Mbps (256QAM, SF2). Uplink: 60 Mbps (64QAM, SF1). |
| User capacity | 2 × 196 RRC-connected users and 2 × 96 active users. |
| Synchronization | GPS, IEEE 1588v2, and network listening. |
| Backhaul interfaces | One RJ45 Gigabit Ethernet port and one optical SFP port. |
| RF connectors | Six: four antenna connectors, one sniffer connector, and one GPS/BeiDou connector. |
| Maximum output power | 40 ± 1 dBm per antenna. Configure transmit power to stay within the 40 dBm limit. |

## Accessories

The package includes:

- Power cable with a plug. The power supply is not included.
- [S-31DLC20D SFP module](https://mikrotik.com/product/S-31DLC20D-181).
- [RBGESP Ethernet surge protector](https://mikrotik.com/product/rbgesp).
- N/SMA-JK converter.
- Lightning protection for the GPS and sniffer connectors.
- Installation bracket.
- Large-pole installation accessories.

See the [MikroTik wired interface compatibility table](./docs/wired-connections/mikrotik-wired-interface-compatibility/) for SFP module compatibility.

## Upgrade example

[Download the firmware upgrade example (PDF)](./img/intercell-upgrade-example.pdf), with screenshots for checking the firmware version, selecting an image, and verifying the upgrade.

## B38 configuration example 

[Download the B38 configuration example (PDF)](./img/intercell-b38-cfg-example.pdf), with screenshots for adapting the cell configuration to band 38 and rebooting the device.

## Intercell built-in EPC 

[Download the built-in EPC configuration document (PDF)](./img/intercell-built-in-epc.pdf), covering network topology, Evolved Packet Core (EPC) parameters, and subscriber configuration.

## Reset configuration through the serial console 

[Download the serial-console reset instructions (PDF)](./img/intercell-reset-serial-console.pdf), including chassis access, serial connection, and configuration-file removal.

:::warning
The serial-console procedure removes configuration files and restores the default configuration after a reboot.
:::

## Configuration import 

[Download the configuration import example (PDF)](./img/intercell-cfg-import.pdf), covering data-model version matching and import of the Device and Cndata configuration files.

## Monitoring 

[Download the protocol-stack log viewer document (PDF)](./img/intercell-monitoring.pdf), covering the monitoring tool and log analysis.

## Full dual-carrier configuration 

[Download the full dual-carrier configuration document (PDF)](./img/intercell-dual-carrier-configuration.pdf), covering initial setup, network and radio configuration, and maintenance.

## Operating system support

The device runs Intercell HeNB software. RouterOS is not supported.
