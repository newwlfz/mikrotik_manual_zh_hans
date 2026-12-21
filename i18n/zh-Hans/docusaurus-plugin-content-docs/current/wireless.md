---
sidebar_key: "wireless"
title: "无线"
description: "从 MikroTik RouterOS 无线功能开始：查找适用于您的设备系列和驱动程序包的章节（wifi-qcom、wifi-qcom-be、wifi-qcom-ac、wireless、W60G）、针对您的任务的指南（接入点、中继器、室外链路、CAPsMAN、Mesh），以及如何为家庭网络或长距离链路选择频段、客户端数量和设备。"
tags:
  - 'wireless'
source: https://manual.mikrotik.com/docs/wireless
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "无线"
---

本节介绍 RouterOS 中的 Wi-Fi (802.11) 和 60 GHz (W60G) 无线功能：适用于家庭和办公室的接入点与客户端、用于管理大量接入点的控制器，以及点对点和点对多点链路。

## 我的设备应查看哪个部分？ {#which-section-is-for-my-device}

MikroTik 无线设备分为多个系列，每个系列都在各自的 RouterOS 菜单中配置：

| Device family | RouterOS menu | Driver package |
| :-- | :-- | :-- |
| [Wi-Fi 6 / 7 (802.11ax/be)](/docs/wireless/wifi) | `/interface/wifi` | `wifi-qcom`, `wifi-qcom-be`, `wifi-mediatek` |
| [Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac) | `/interface/wifi` *or* `/interface/wireless` | `wifi-qcom-ac` *or* `wireless` |
| [802.11 a/b/g/n](/docs/wireless/abgn) | `/interface/wireless` | `wireless` |
| [60 GHz (W60G)](/docs/wireless/w60g) | `/interface/w60g` *or* `/interface/wifi` | `wireless` |

在 Wi-Fi 设备中，只有 802.11ac ARM 设备可以选择驱动包；[Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac) 部分介绍了如何选择。

:::tip[不确定您的设备属于哪个系列？]
型号名称通常能体现标准。例如，**wAP ax** 和 **hAP ax³** 属于 802.11ax（Wi-Fi 6），**hAP be lite** 属于 802.11be（Wi-Fi 7），**hAP ac²** 和 **wAP ac** 属于 802.11ac（Wi-Fi 5），而 Cube **60Pro** 是 60 GHz（W60G）设备。
:::

## 查找适用于您任务的指南 {#find-the-guide-for-your-task}

| 我想要…… | `/interface/wifi` 设备 | `/interface/wireless` 设备 |
| :-- | :-- | :-- |
| 了解菜单、配置文件和工具 | [Wi-Fi](/docs/wireless/wifi) | [无线接口](/docs/wireless/abgn/wireless-interface) |
| 在路由器后方添加接入点 | [独立接入点](/docs/wireless/wifi/configuring-standalone-access-point) | |
| 不使用线缆扩展 Wi-Fi | [中继器](/docs/wireless/wifi/configuring-repeater)、[EasyMesh](/docs/wireless/wifi/configuring-easymesh)、[MeshPoint](/docs/wireless/wifi/configuring-meshpoint) | [HWMP+ 网状网络](/docs/wireless/abgn/hwmpplus-mesh) |
| 管理多个接入点 | [WiFi CAPsMAN](/docs/wireless/wifi/capsman) | [CAPsMAN](/docs/wireless/abgn/capsman) |
| 帮助客户端在接入点之间漫游 | [Steering](/docs/wireless/wifi/configuring-steering) | |
| 为设备提供各自的密码短语或 VLAN | [PPSK](/docs/wireless/wifi/configuring-ppsk) | [无线网络上的 VLAN](/docs/wireless/abgn/vlans-on-wireless) |
| 使用 802.1X/EAP 或 MAC 认证 | [企业级认证和 MAC 认证](/docs/wireless/wifi/configuring-enterprise-and-mac-authentication) | [企业级无线安全](/docs/wireless/user-guides/enterprise-wireless-security-user) |
| 构建长距离室外链路 | [室外 CPE 到 AP 链路](/docs/wireless/wifi/configuring-outdoor-cpe-to-ap-links) | [Nv2](/docs/wireless/abgn/nv2)、[站点模式](/docs/wireless/user-guides/wireless-station-modes) |
| 通告 Hotspot 2.0 | [Interworking](/docs/wireless/wifi/interworking-for-wifi6) | [Interworking 配置文件](/docs/wireless/abgn/interworking-profiles) |
| 设置新的 hAP be³ Media | [初始步骤](/docs/wireless/wifi/first-steps-hap-be3-media)、[多链路操作](/docs/wireless/wifi/multi-link-operation) | |
| 解决无线问题 | [扫描无线环境](/docs/wireless/wifi#scan-the-air) | [无线故障排除](/docs/wireless/abgn/wireless-troubleshooting)、[频谱扫描](/docs/wireless/abgn/spectral-scan) |
| 构建 60 GHz 链路 | [W60G](/docs/wireless/w60g) | [W60G](/docs/wireless/w60g) |

## 选择驱动包 {#choose-the-driver-package}

某些 MikroTik 设备可以使用两种无线驱动程序包中的一种。无论 CPU 架构和驱动程序为何，CAPsMAN 都是 `routeros` 包的一部分，因此任何 MikroTik 设备都可以运行 CAPsMAN。

- CAPsMAN 可在任何 MikroTik 设备上运行。大多数情况下，新 CAPsMAN 和旧 CAPsMAN 可以同时运行。当两者都在 802.11ax 路由器上运行时，其内置射频无法使用。
- MIPS 设备别无选择：它们使用旧版 `wireless` 驱动程序。
- 802.11ac ARM 设备可以使用 `wireless` 或 `wifi-qcom-ac`。

### 802.11ac ARM devices\*

| 功能 | 软件包 | 说明 |
| :-- | :-- | :-- |
| New drivers (WPA3, fast roaming) | `routeros` + `wifi-qcom-ac` | |
| Legacy drivers (Nstreme, Nv2) | `routeros` + `wireless` | |
| New CAPsMAN and own radios | `routeros` + `wifi-qcom-ac` | The built-in radios work with the new drivers. |
| New CAPsMAN, controller only | `routeros` | The built-in radios are not used. |
| Old CAPsMAN | `routeros` + `wireless` | The `wireless` package has both CAPsMANs. The built-in radios work with the legacy drivers. |
| Both CAPsMANs at the same time | `routeros` + `wireless` | The built-in radios work only with the legacy drivers. |

\* `wifi-qcom-ac` 设备：Audience、Audience LTE kit、Chateau（D53 的所有变体）、hAP ac²、hAP ac³、cAP ac、cAP XL ac、LDF 5 ac、LHG XL 5 ac、LHG XL 52 ac、NetMetal ac²、mANTBox 52 15s、wAP ac（RBwAPG-5HacD2HnD）、SXTsq 5 ac。

### 802.11ax 设备 {#80211ax-devices}

| 功能 | 包 | 备注 |
| :-- | :-- | :-- |
| 新驱动程序（WPA3、快速漫游） | `routeros` + `wifi-qcom` | |
| 旧版驱动程序（Nstreme、Nv2） | - | 不可能。 |
| 新 CAPsMAN 和自有射频 | `routeros` + `wifi-qcom` | 内置射频可使用新驱动程序。 |
| 新 CAPsMAN，仅控制器 | `routeros` | 内置射频不使用。 |
| 旧 CAPsMAN | `routeros` + `wireless` | `wireless` 包包含两个 CAPsMAN。内置射频无法使用。 |
| 两个 CAPsMAN 同时运行 | `routeros` + `wireless` | 内置射频无法使用。 |

## 规划无线网络 {#plan-a-wireless-network}

### 频段 {#bands}

MikroTik 设备在 2.4 GHz、5 GHz、6 GHz 和 60 GHz 频段提供射频；例如，hAP be³ Media 具有 6 GHz 射频。

- **2.4 GHz** 是几乎所有客户端（包括 IoT 设备）都支持的频段。它比 5 GHz 更能穿透障碍物、传输距离更远，但吞吐量较低。它只有三个不重叠的信道，且几乎所有接入点都使用它，因此在公寓和共享办公室中经常拥挤。它还用于工业链路。
- **5 GHz** 受大多数较新的手机和笔记本电脑支持。它拥有更多信道和更高吞吐量，但覆盖范围小于 2.4 GHz。其宽频率范围也使其常用于工业链路。
- **60 GHz** 的手机和笔记本电脑客户端非常少，用于点对点链路。在最长 1500 米的清晰视距下，它可提供 1 Gbps 全双工链路：MikroTik *Wireless Wire* 可提供 1 Gbps 线缆的速度。

设备可以配置为默认配置以外的用途：家用接入点可以变成客户端，或点对点链路的一端。不过，设备在其设计用途的角色中表现最佳。

### 家用和办公接入点 {#home-and-office-access-points}

确定有多少客户端连接、接入点覆盖多大面积，以及客户端需要多大速度。

- **客户端：** 接口上的客户端越多，延迟越高，吞吐量越低。为获得最佳性能，每个接口规划 20-50 个客户端；最多 100 个客户端仍可工作。当客户端需要高吞吐量或发送时间敏感流量时，应为每个接入点规划更少的客户端。更多采用更简单硬件、彼此距离更近的接入点，往往效果更好。
- **覆盖范围**取决于天线增益、接入点和客户端的发射功率、干扰、障碍物以及接入点的位置。连接中的每台设备都会限制距离：手机为节省电池而发射功率较低，因此接入点可能从一款自报信号良好的手机接收到微弱信号。一个带手机客户端的接入点最多覆盖几百米；更大的面积需要更多接入点。
  - **天线增益**（单位为 dBi）决定波束的窄度。0 dBi 天线（实际上无法制造）向球面辐射，1.5-5 dBi 的天线几乎向所有方向辐射，而高于 9 dBi 的天线则明显具有方向性。增益更高的天线，指向正确时在该方向上覆盖更远。
  - **发射功率**（单位为 dBm 或 mW）是离开接口的信号强度。
  - **干扰**来自其他设备，会抬高噪声底：信号必须更强，客户端必须更近。同一信道上的接入点共享其空口时间，这会降低吞吐量并提高延迟。
  - **障碍物**（如墙壁、地板、天花板和金属物体）会吸收或反射信号；玻璃和木材也会吸收信号。
  - **位置：**不要用金属物体覆盖接入点，也不要将其放置在金属表面。
- **速度：**要获得最高速度，请使用 5 GHz。

### 建筑之间的链路 {#links-between-buildings}

要连接建筑、客户住宅或其他站点，确定距离、链路是点对点（PtP）还是点对多点（PtMP），以及速率。

- **距离：** 定向天线需要无遮挡的视距和精确对准。在 1500 米以内，60 GHz 设备可提供稳定、快速的链路；天线增益较低的 2.4 GHz 或 5 GHz 设备也可使用，但速率较低。对于更长的链路，天线增益和发射功率决定信号强度，信号越强，可支持的数据速率越高。选择其他链路未使用的频率：在城市中，即使在屋顶以上，也会受到 2.4 GHz 和 5 GHz 链路的干扰。
- **PtP 或 PtMP：** PtMP 接入点通常配有扇区天线，可覆盖更宽的角度，但增益和距离较小。PtMP 链路的接入点需要 RouterOS 许可证级别 4；客户端以及 PtP 链路的两端可以使用级别 3 和更窄的波束。
- **速率：** 短链路要获得最高速率，使用 60 GHz；较长链路使用 5 GHz。

对于大量接入点，使用 CAPsMAN：[WiFi CAPsMAN](/docs/wireless/wifi/capsman) 适用于 `/interface/wifi` 设备，[CAPsMAN](/docs/wireless/abgn/capsman) 适用于 `/interface/wireless` 设备。一台 CCR 设备可控制数百个接入点；要控制数千个，使用 CHR 或 x86 机器。
