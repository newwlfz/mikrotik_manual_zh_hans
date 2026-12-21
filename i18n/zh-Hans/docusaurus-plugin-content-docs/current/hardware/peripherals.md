---
sidebar_key: "hardware/peripherals"
sidebar_position: 6
title: "外设"
description: "本文介绍 RouterBOARD 硬件设备支持的附加外设。"
tags:
  - 'cellular-modems'
  - 'peripherals'
  - 'usb'
source: https://manual.mikrotik.com/docs/hardware/peripherals
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "外设"
---

本页列出 RouterBOARD 设备支持的外接附加设备。

## 蜂窝调制解调器 {#cellular-modems}

RouterOS 支持以下蜂窝调制解调器：

- MikroTik 调制解调器。
- 按设备类别/类型支持的第三方调制解调器：
  - MBIM 类 USB 接口。
  - USB-CDC 类 USB 接口。
  - RNDIS 类型 USB 接口。
- 添加了支持的第三方调制解调器（参见支持的调制解调器表）。

## 兼容性说明 {#compatibility-notes}

- 支持的调制解调器表格并未列出所有调制解调器。某些未列出的调制解调器也能工作，因为调制解调器制造商经常复用相同的硬件 ID，反之亦然。
- 定制、本地化或锁定的设备可能存在兼容性问题。
- 第三方调制解调器在与 RouterOS 配合使用前，可能需要进行配置调整。
- 对于带有 USB 3.0 接口的 mini-PCIe 调制解调器，如果插在仅支持 PCIe/USB 2.0 的 mini-PCIe 插槽中，请将 USB 速度限制为 USB 2.0，或隔离 mini-PCIe 共享的 PCIe/USB 3.0 引脚。参见表格后面的图片。

## 支持的调制解调器 {#supported-modems}

| 型号 | vendor-id | device-id | 测试的 RouterOS 版本 | 备注 | 格式 |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Alcatel IK40 |  |  | v6.41RC11 | LTE 接口，只能通过调制解调器的配置 WEB 页面进行配置。 | USB |
| Alcatel IK41 |  |  | v6.48 | 无需配置的 LTE 接口 | USB |
| Android usb tethering interface |  |  | v6.7 | 部分设置会被忽略。 | USB |
| AnyData ADU-E630WH |  |  | v6 | （又名“USB Wireless HSDPA/UMTS 2.1GHz GSM/GPRS/EGPRS 900/17000MHz/CDMA 1x EVDO Rev.A”） | USB |
| Anteniti 3372h-153 |  |  | 7.12 |  | USB |
| BandRich C501 |  |  | v5.25 和 v6.0 |  | USB |
| Cinterion LTE Modem | 0x1e2d | 0x0061 | v7.14 及更高版本 | LTE 接口，部分设置会被忽略。短信功能不完整。 | MiniPCI-e |
| D-link DWM-157 | 0x2001 | 0x7d02 | v6.xx | 可用！Data Channel: 2，Info Channel: 3，Modem Init: AT+CFUN=1，vendor-id="0x2001" device-id="0x7d02"。来自调制解调器的部分信息：> H/W Ver.: B1, F/W Ver.: 2.0.1eu, revision: +CGMR: MOLY.WR8.W1231.DC.WG.MP.V3, 2013/04/09 02:08。不同的硬件版本可能无法与 RouterOS 配合工作 | USB |
| D-link DWM-222 |  |  | 参见备注 <br/> | 存在多个营销名称相同但版本不同的调制解调器：<br/><ul><li>H/W ver: A1 - 从 RoS v6.38 起作为无需配置的 LTE 接口受支持<br/>调制解调器固件版本从“2.1.4EU”开始。</li><li>H/W ver: A3 - 使用调制解调器固件提供的 RNDIS 接口作为无需配置的 LTE 工作（仅 RouterOS v7）</li></ul> | USB |
| Dell DW5821e |  |  | v7.4beta4 及更高版本 | MBIM 驱动。版本：T77W968.F1.0.0.5.2.VZ.013 044 | M.2 |
| Dell DW5821e-eSIM | 0x413c | 0x81e0 | 7.11 及更高版本 | MBIM 驱动。固件：T77W968.F1.0.0.5.2.GC.013。新增“at-chat”支持 | M.2 |
| DELL T99W175 | 0x05c6 | 0x90d5 | 7.16 及更高版本 | MBIM 驱动。固件：T99W175.F0.1.0.0.9.GC.004。新增“at-chat”支持 | M.2 |
| Dell Wireless 5530 HSPA |  |  | v6.1 及更高版本 | Data channel 0，Info channel 0，init: AT+CFUN=1（需要通过命令 AT\*ENAP=1,1 手动更改配置文件） | MiniPCI-e |
| Ericsson F5521gw |  |  | v6.x 及更高版本 |  | MiniPCI-e |
| Fibocom FM150-AE/FM150-NA | 0x2cb7 | 0x0111 | v7.1beta5 | MBIM 驱动。版本：89603.1000.00.01.01.03 | M.2 |
| Fibocom NL-952-EAU |  |  | v7.1beta5 | MBIM 驱动。版本：19600.7000.00.04.01.05 | M.2 |
| Marvell PXA1802 based modems | 0x1286 | 0x4e31 | v7.2.2 |  | mini-PCIe |
| Huawei E153 |  |  | v6.31 及更高版本 |  | USB |
| Huawei E171 |  |  | v6.xx | 可用！ppp 接口，vendorid=0x12d1 deviceid=0x140c | USB |
| Huawei e3131 |  |  | v6.xx 及更高版本 | ppp 接口 | USB |
| Huawei E3372h, E5576h, E8372h | 0x12d1 | 0x14db | v6.8 | 对于 vendor-id="0x12d1" device-id="0x14db" 的调制解调器，为无需配置的 LTE 接口 <br/> 后缀为 -320 和 -608 的型号在 RouterOS v6 下无法工作，请改用 v7 <br/> 后缀为 -325 的型号仅在 arm CPU 上工作 | USB |
| Huawei E3276-150 |  |  | v6.xx | ppp 接口 | USB |
| Huawei E3351 |  |  | v6.24 及更高版本 |  | USB |
| Huawei E3531 |  |  | v6.24 或 6.40RC25 | 该调制解调器存在多个版本。E3531-6 从 6.40RC25 起以 ppp 方式工作，mbim 仅在 RouterOS V7 中受支持 | USB |
| Huawei e398 |  |  | v6.xx 及更高版本 | ppp 接口 | USB |
| Huawei E5377 |  |  | v6.36.1 | MIFI 设备。不支持串口，但可在 LTE 接口上使用 IP | USB |
| Huawei E5673s-609 |  |  | v6.xx | LTE 接口 | USB |
| Huawei K5160 |  |  | v6.37 <br/> v7.0beta6 | v6 和 v7 - 无需配置的 LTE 接口 <br/> v7 - 默认会尝试以 MBIM 模式使用该调制解调器 | USB |
| Huawei K5161 |  |  | v6.47 | 无需配置的 LTE 接口 | USB |
| Huawei ME909s-120 |  |  | v6.28 | 推荐的调制解调器固件版本为 11.617.24.00.00。要将 LTE 接口的 IP 子网掩码缩短为 /32，请使用 at-chat 命令配置调制解调器：`/interface/lte/at-chat [find] input="AT^CUSTFEATURE=3,1"` | MiniPCI-e |
| Huawei ME909u-521 |  |  | v6.11 |  | MiniPCI-e |
| Huawei MU609 |  |  | v6.11 |  | MiniPCI-e |
| Huawei MU709s-2 |  |  | v6.28 |  | MiniPCI-e |
| Huawei MS2372h-517 |  |  | v7.12beta3 | ppp/串口接口 | USB |
| Jaton MT421e |  |  | v6.40RC32 | 带以太网仿真的 LTE 接口（无法配置），支持 LTE 频段 42/43 | MiniPCI-e |
| Netgear Unite Explore 815S |  |  | v6.41 | MIFI 设备。不支持串口，但可在 LTE 接口上使用 IP。 | USB |
| Novatel USB730L |  |  | v6.41RC6 | LTE 接口 | USB |
| Olivetti Olicard 500 |  |  | v6.41RC11 | ppp 接口 | USB |
| Quectel EC20/EC21 |  |  | v6.xx | ppp 接口 | MiniPCI-e |
| Quectel BG77 | 0x2c7c | 0x0700 | v6.47 | 串口/PPP 接口，单个 AT/调制解调器通道 | OEM 模块 |
| Quectel BG95-M3 |  |  | v6.47 | 串口/PPP 接口，单个 AT/调制解调器通道 <br/> 在 wAP R ac 板上无法工作。 | mini-PCIe |
| Quectel BG96 |  |  | v6.45 | 串口/PPP 接口，2 个 AT/调制解调器通道 | mini-PCIe |
| Quectel EC25-EU | 0x2c7c | 0x0125 | v6.42 | ppp/LTE 接口。 <br/> RouterOS v6 CDC-ECM 模式 - LTE 接口获得的是调制解调器内部网络中的地址。 <br/> RouterOS v7 MBIM 模式 - LTE 接口使用 APN IP 地址。 | MiniPCI-e |
| Quectel EG25-G | 0x2c7c | 0x0125 | 6.48.3 | RouterOS v6 CDC-ECM 模式 - LTE 接口获得的是调制解调器内部网络中的地址。 <br/> RouterOS v7 MBIM 模式 - LTE 接口使用 APN IP 地址。 <br/> 在某些板上可能需要禁用 SIM 热插拔检测： <br/><code>/interface/lte/set [find] modem-init="AT+QSIMDET=0,1"</code> | MiniPCI-e |
| Quectel EM12-G | 0x2c7c | 0x0512 | v7.1beta5 | MBIM 驱动 | m.2 |
| Quectel EP06 |  |  | v6.42 | ppp/LTE 接口 | MiniPCI-e |
| Quectel RG255C-GL |  |  | v7.18 | 通过 at-chat 提供基本支持，最低固件版本：RG255CGLABR01A04M4G_A0.004.A0.004 <br/> 调制解调器组合：<code>at+qcfg="usbnet",0</code> | mini-PCIe |
| Quectel RM500Q-GL | 0x2c7c | 0x0800 | v7.1beta6 | MBIM 驱动 | m.2 |
| Quectel RM500Q-AE | 0x2c7c | 0x0800 | v7.1beta6 | MBIM 驱动 | m.2 |
| Quectel RM502Q-AE | 0x2c7c | 0x0800 | v7.1beta5 | MBIM 驱动 | m.2 |
| Quectel RM510Q-GL | 0x2c7c | 0x0800 | 7.9 | MBIM 驱动 | m.2 |
| Quectel UC15 |  |  | v6.xx | 可用，ppp 接口 | MiniPCI-e |
| Quectel UC20 |  |  | v6.xx | 可用，ppp 接口 | MiniPCI-e |
| R11e-4G | 0x2cd2 | 0x0003 | v6.42 | LTE 接口。支持多 APN 透传。 | MiniPCI-e |
| R11e-LTE6 | 0x2cd2 | 0x0004 | v6.39.2 | LTE 接口。支持多 APN 透传。 | MiniPCI-e |
| R11e-LTE | 0x2cd2 | 0x0001 | v6.39.2 | LTE 接口。支持多 APN 透传。 | MiniPCI-e |
| Sierra Netgear AirCard 320U |  |  | 6.41 | 用户已使用固件 03.05.23 测试该调制解调器 | USB |
| Sierra wireless MC73xx |  |  | v6.xx(ppp) v7.xx (LTE) | 可用！PPP 接口。从 v7.xx 起，当调制解调器切换为暴露 MBIM 接口时，将支持 LTE 接口。MC7304 已使用固件 SWI9X15C\_05.05.67.00 测试 | MiniPCI-e |
| Sierra Wireless MC7430 |  |  | v6.xx 及更高版本 | Data channel 2，Info channel 2，Modem init: AT+CGATT=0，拨号命令：AT+CGATT=1;D\*99#，另外需要隔离 3.0 引脚（PINS:23,25,27,31,33） | MiniPCI-e |
| Sierra Wireless MC74xx |  |  | v7.1 | 为具有 MBIM 接口/USB 组合的调制解调器提供基本功能支持 | mini-PCIe |
| Sierra Wireless MC7455 |  |  | v7.3beta37 | MBIM 模式，扩展支持以下 USB 组合： <br/><ul><li>1009 - diag,modem,mbim</li><li>100D - diag,nmea,modem,mbim</li></ul> | mini-PCIe |
| Sierra Wireless MC7710/MC7700/MC7750 |  |  | v5.25、v6.0 和 6.40RC43 | 如果调制解调器使用固件 3.5，应升级到 3.5.23.2 固件版本，才能再次在 RouterOS 中正常工作。 | MiniPCI-e |
| SIMcom SIM5360 |  |  | v6.xx | 可用！使用 PPP 接口，vendor-id="0x05c6" device-id="0x9000" | MiniPCI-e / USB 配转接器 |
| SIMcom SIM7100 | 0x1e0e | 0x9001 | v6.xx(ppp) v7.xx (LTE) | 可用！PPP 接口。从 v7.xx 起将支持 LTE 接口。 | MiniPCI-e / USB 配转接器 |
| SIMCom SIM8202G-M.2 |  |  | v7.11 | 支持 MBIM 驱动：AT+CUSBCFG=usbid,1e0e,901e | m.2 |
| SXT LTE |  |  | v6 | LTE 接口。旧版 SXT LTE | 内置 |
| Tele2.ru LTE-D402 |  |  | v6.47 | 无需配置的 LTE 接口 |  |
| Telecom NZ T-Stick ZTE MF-181 |  |  | v6.0rc13 | Data Channel=2，Info Channel=2，APN internet.telecom.co.nz，PHONE=\*99#。已在 CCR1016-12G 上测试，数据和短信均正常 | USB |
| Telit FN980m |  |  | v7.5 | AT#USBCFG=2 | m.2 |
| Telit LE910 | 0x1bc7 | 0x1201 | v6.xx | ppp 接口 | MiniPCI-e |
| Telit LE910C1 |  |  | v6.46 | 无法从 RouterOS 配置 | MiniPCI-e |
| Telit LM940 |  |  | v6.44 | LTE 接口在某些情况下需要隔离 3.0 引脚（PINS:23,25,27,29,31,33） | MiniPCI-e |
| Telit LM960 |  |  | v6.46 | LTE 接口在某些情况下需要隔离 3.0 引脚（PINS:23,25,27,29,31,33） | MiniPCI-e |
| TPS (Turning Point Solution) GCT450 |  |  | v6.48 | 无需配置的 LTE 接口 | MiniPCI-e |
| Vodafone (Huawei) K4203 |  |  | v7.xx | ROS v6 不支持，但该调制解调器支持 MBIM 驱动，因此在 ROS v7 中可以支持。 | USB |
| Vodafone K4201-Z |  |  | v6.8 | 部分设置会被忽略。LTE 接口。 | USB |
| Vodafone K4305 |  |  | v6.7 | 部分设置会被忽略。 | USB |
| Vodafone K5160 |  |  | v6.37 | 部分设置会被忽略。 | USB |
| Yota LU150 |  |  | v5.22 和 v6.4 | 部分设置会被忽略。 | USB |
| Yota wifi modem |  |  | v6.7 | 部分设置会被忽略。 | USB |
| Yota WLTUBA-107 |  |  | v6.0 | 部分设置会被忽略。 | USB |
| ZTE 821D |  |  | v6.x | 设置 Info channel = 1，Data channel = 3，拨号命令 = ATDT | USB |
| ZTE AC5730 |  |  | v6.x |  | USB |
| ZTE ME3630-E |  |  | v6.40RC26 | ppp 和 LTE 接口 | MiniPCI-e |
| ZTE MF110 |  |  | v6.28 及更高版本 | 设置 info channel = 2，data channel = 2，拨号命令 = ATM1L3DT | USB |
| ZTE MF823 |  |  | v6.8 | 部分设置会被忽略。某些设备需要进入 FACTORY 模式才能更改工作状态。 | USB |
| ZTE MF825A |  |  | v6.7 | 部分设置会被忽略。 | USB |
| ZTE MF827 |  |  | v6.8 | 部分设置会被忽略。 | USB |
| ZTE MF832S |  |  | v7.10 | 无需配置即可支持，可能需要使用 at-chat 或调制解调器初始化字符串设置某些参数 | USB |
| ZTE MF833U1 | 0x19d2 | 0x1405 | v7.20.6 | 无需配置的 LTE 接口 | USB |
| ZTE MF90 |  |  | v6.44beta32 及更高版本 | LTE 接口 | USB |

:::warning
此处并未列出所有调制解调器。本地化版本和锁网的设备可能存在兼容性问题。
:::

某些支持 USB 3.0 的调制解调器在某些情况下需要隔离 USB 3.0 引脚才能正确初始化：

![miniPCIe card edge connector with a red cross over part of the contacts](/img/7181ffafef30e392.webp)

## SFP 模块 {#sfp-modules}

<WideTable>

| 品牌 | 型号 | 速率 | 接口/线缆类型 | 波长 | 测试搭配 | 可用 / 不可用 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| MikroTik | S-85DLC05D | 1,25G | Dual LC, MM | 850nm | \*请查看：  [SFP/SFP+ 兼容性参考表](../wired-connections/mikrotik-wired-interface-compatibility.md) | 原生支持 |
| MikroTik | S-31DLC20D | 1,25G | Dual LC, SM | 1310nm | \*请查看：  [SFP/SFP+ 兼容性参考表](../wired-connections/mikrotik-wired-interface-compatibility.md) | 原生支持 |
| MikroTik | S-35LC20D | 1,25G | BiDi LC, SM | Tx:1310nm/Rx:1550nm | \*请查看：  [SFP/SFP+ 兼容性参考表](../wired-connections/mikrotik-wired-interface-compatibility.md) | 原生支持 |
| MikroTik | S-53LC20D | 1,25G | BiDi LC, SM | Tx:1550nm/Rx:1310nm | \*请查看：  [SFP/SFP+ 兼容性参考表](../wired-connections/mikrotik-wired-interface-compatibility.md) | 原生支持 |
| MikroTik | S-RJ01 | 1000/100/10 | RJ45, Cat5/Cat6 | N/A | \*请查看：  [SFP/SFP+ 兼容性参考表](../wired-connections/mikrotik-wired-interface-compatibility.md) | 原生支持 |
| Axiom | AXG91632 | 1000BASE-LX | Dual LC | 1310nm | CRS125-24G-1S-RM | 可用！ |
| Finisar | FCLF-8521-3 | 10/100/1000 | RJ45, Cat6 | N/A | RB2011LS-IN | 可用！ |
| Finisar | FCLF-8521-3-MD | 10/100/1000 | RJ45, Cat6 | N/A | RB2011LS-IN | 可用！ |
| Finisar | FTRJ8519P1BNL-B1 | 10/100/1000 1.25 Gb/s 1000Base-SX Ethernet | Dual LC, MM | 850nm | RB2011LS-IN | 可用！ |
| Finisar | FTLF8519P2BNL | 10/100/1000 1.25 Gb/s 1000Base-SX Ethernet | Dual LC, MM | 850nm | RB2011LS-IN | 可用！ |
| Finisar | FTRJ1319P1BTL | 1.25Gb/s 1000Base-LX Ethernet | Dual LC, SM | 1310nm | CCR1009-8G-1S-1S+ 和 CCR1009-7G-1C-1S+ | 可用！ |
| Unica | SFP-1.25G-T | 1000M | RJ45, Cat6 | N/A | RB2011LS-IN | 可用！ |
| Dell | FTLX8571D3BCL | 1,25G | Dual LC, MM | 850nm | RB2011LS-IN | 可用！ |
| Unica | GP-3124-L2CD-C | 1,25G | Dual LC, MM | 1310nm | RB2011LS-IN | 可用！ |
| Cisco | GLC-T | 1.25G | RJ45, Cat6 | N/A | RB2011LS-IN | 可用！ |
| Cisco | GLC-SX-MM | 1000BASE-SX SFP transceiver module for MMF, 1.25G | Dual LC, MM | 850nm | RB2011LS-IN | 可用！ |
| Cisco | SFP-GE-L | 1000BASE-LX/LH SFP transceiver module for SMF, 1.25G | Dual LC, SM | 1300nm | 多种 MikroTik 硬件 | 可用！ |
| 6COM | 6C-SFP-T | 10/100/1000 | RJ45, Cat6 | N/A | RB2011LS-IN | 可用！ |
| 6COM | 6C-WDM-0210BSD | 1,25G | BiDi SC, SM | Tx:1550nm/Rx:1310nm | RB2011LS-IN | 可用！ |
| 6COM | 6C-WDM-0210ASD | 1,25G | BiDi SC, SM | Tx:1310nm/Rx:1550nm | RB2011LS-IN | 可用！ |
| 6COM | 6C-SFP-0310D | 1,25G | Dual LC, MM | 1310nm | RB2011LS-IN | 可用！ |
| 6COM | 6C-SFP-0301D | 1,25G | Dual LC, MM | 850nm | RB2011LS-IN | 可用！ |
| Ingellen | INSP-T(10/100/1000) | 10/100/1000 | RJ45, Cat6 | N/A | RB2011LS-IN | 可用！ |
| Ingellen | INSPL-53-BX | 1,25G | BiDi LC, MM | 1550/1310 | RB2011LS-IN | 可用！ |
| Ingellen | INSPL-35-BX | 1,25G | BiDi LC, MM | 1310/1550 | RB2011LS-IN | 可用！ |
| Ingellen | INSP-LX-SM | 1,25G | Dual LC, SM | 1310nm | RB2011LS-IN | 可用！ |
| Ingellen | INSP-SX-MM | 1,25G | Dual LC, MM | 850nm | RB2011LS-IN | 可用！ |
| AXCEN | AXGT-R1T4-05I1 | 10/100/1000 | RJ45, Cat6 | N/A | RB2011LS-IN | 可用！ |
| AXCEN | AXGD-37А4-0531 | 1,25G | BiDi LC, MM | Tx:1550nm/Rx:1310nm | RB2011LS-IN | 可用！ |
| AXCEN | AXGD-16А4-0531 | 1,25G | BiDi LC, MM | Tx:1310nm/Rx:1550nm | RB2011LS-IN | 可用！ |
| AXCEN | AXGD-1354-0531 | 1,25G | Dual LC, MM | 1310nm | RB2011LS-IN | 可用！ |
| AXCEN | AXGD-5854-0511 | 1,25G | Dual LC, MM | 850nm | RB2011LS-IN | 可用！ |
| TP-Link | TL-SM311LS | 1,25G | Dual LC, SM | 1310nm | RB2011LS-IN | 可用！ |
| TP-Link | TL-SM311LM | 1,25G | Dual LC, MM | 850nm | CCR1036 12G-4S | 可用！ |
| OPTIC | OPTIC-SFP-3524S-02-SC | 1,25G | BiDi SC, SM | Tx:1310nm/Rx:1550nm | RB2011UAS-RM, RB260GS | 可用！ |
| OPTIC | OPTIC-SFP-5324S-02-SC | 1,25G | BiDi SC, SM | Tx:1550nm/Rx:1310nm | RB2011UAS-RM, RB260GS | 可用！ |
| OPTIC | OPTIC-SFP-S1203-L3302-LC | 1,25G | BiDi LC, SM | Tx:1310nm/Rx:1550nm | RB2011UAS-RM, RB260GS | 可用！ |
| OPTIC | OPTIC-SFP-S1205-L3302-LC | 1,25G | BiDi LC, SM | Tx:1550nm/Rx:1310nm | RB2011UAS-RM, RB260GS | 可用！ |
| ROBOFiber | SFP-7120-55 | 1,25G | Dual LC, SM | 1550nm | CCR1036-12G-4S, RB2011 | 可用！ |
| ROBOFiber | SFP-7120-WA | 1,25G | BiDi LC, MM | Tx:1490nm/Rx:1550nm | CCR, RB2011 | 可用！ |
| ROBOFiber | SFP-7120-WB | 1,25G | BiDi LC, MM | Tx:1550nm/Rx:1490nm | CCR, RB2011 | 可用！ |
| Enguity | SFP-3647603KM.b1310 XT | 1,25G | BiDi LC, SM | Tx:1310nm/Rx:1550nm | CCR, RB2011, RB260GS | 可用！ |
| Enguity | SFP-3647603KM.b1550 XT | 1,25G | BiDi LC, SM | Tx:1550nm/Rx:1310nm | CCR, RB2011, RB260GS | 可用！ |
| Enguity | SFP-3647610KM.b1490 XT | 1,25G | BiDi LC, SM | Tx:1490nm/Rx:1550nm | CCR, RB2011, RB260GS | 可用！ |
| Enguity | SFP-3647610KM.b1550 XT | 1,25G | BiDi LC, SM | Tx:1550nm/Rx:1490nm | CCR, RB2011, RB260GS | 可用！ |
| AdvOptics MSA | GLC-SX-MM | 1,25G | BiDi LC, MM | Tx:1310nm/Rx:1310nm | CCR, RB2011, RB260GS | 可用！ |
| AdvOptics MSA | GLC-ZX-SM | 1,25G | BiDi LC, SM | Tx:1310nm/Rx:1310nm | CCR, RB2011, RB260GS | 可用！ |
| Proline | GLC-BX-D20-PRO | 1,25G | BiDi LC, SM | Tx:1490nm/Rx:1310nm | CRS125 | 可用！ |
| Proline | GLC-BX-D40-PRO | 1,25G | BiDi LC, SM | Tx:1310nm/Rx:1490nm | CRS125 | 可用！ |
| Foundry Networks | E1MG-BXU-AC | 1,25G | BiDi LC, SM | Tx:1310nm/Rx:1490nm | RB3011UiAS, hAP ac | 可用！ |
| Avago | SFBR-5799APZ | 1,25G | Dual LC, MM | 850nm | CRS326, CRS112 | 在 1Gbps 模式下可用！ |
| Eltex | NTU-SFP-100 | 1,25G | SC | N/A | RB4011iGS+ | 可用！ |

</WideTable>

## SFP+ 模块 {#sfp-modules-1}

<WideTable>

| 品牌 | 型号 | 距离 | 速率 | 接口/线缆类型 | 波长 | 测试搭配 | 可用 / 不可用 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| MikroTik | S+85DLC03D | 300m | 10G | Dual LC, MM | 850nm | 所有带 SFP/SFP+ 接口的 MikroTik 产品 | 原生支持 |
| MikroTik | S+31DLC10D | 10km | 10G | Dual LC, SM | 1310nm | 所有带 SFP/SFP+ 接口的 MikroTik 产品 | 原生支持 |
| MikroTik | S+23LC10D | 10km | 10G | BiDi LC, SM | Tx:1270nm/Rx:1330nm | 所有带 SFP/SFP+ 接口的 MikroTik 产品 | 原生支持 |
| MikroTik | S+32LC10D | 10km | 10G | BiDi LC, SM | Tx:1330nm/Rx:1270nm | 所有带 SFP/SFP+ 接口的 MikroTik 产品 | 原生支持 |
| MikroTik | S+DA0001 | 1m | 10G | Twinax Copper | N/A | 所有带 SFP/SFP+ 接口的 MikroTik 产品 | 原生支持 |
| MikroTik | S+DA0003 | 3m | 10G | Twinax Copper | N/A | 所有带 SFP/SFP+ 接口的 MikroTik 产品 | 原生支持 |
| MikroTik | S+RJ10 | 各不相同，取决于链路速率。详情请参阅产品手册 | 10G/5G/2.5G/1G/100M/10M | RJ45 - Cat5E/Cat6/Cat7 | N/A | 所有带 SFP+ 接口的 MikroTik 产品 | 原生支持 |
| Atop | APSP55B30CDL40 | 40km | 10G | Dual LC, SM | 1550nm | 带 SFP+ 接口的 CRS 系列、CCR 系列设备 | 不可用！ |
| Cisco | SFP-10G-LR | 10km | 10G | Dual LC, SM | 1310nm | RB2011LS-IN | 可用！ |
| Dell (Finisar) | FTLX8571D3BCL | 300m | 10G | Dual LC, MM | 850nm | 大多数 SFP/SFP+ MikroTik 产品 | 可用！ |
| Juniper (Finisar) | FTLX8571D3BCL-J1 | 300m | 10G | Dual LC, MM | 850nm | 大多数 SFP/SFP+ MikroTik 产品 | 可用！ |
| Intel (Finisar) | FTLX8571D3BCV-IT | 300m | 10G | Dual LC, MM | 850nm | 大多数 SFP/SFP+ MikroTik 产品 | 可用！ |
| OEM (Juniper?) | EX-SFP-10GE-SR-OEM | 300m | 10G | Dual LC, MM | 850nm | 大多数 SFP/SFP+ MikroTik 产品 | 可用！ |
| Fiberstore | SFP-10G31-40 | 40km | 10G | Dual LC, SM | 1310nm | 带 SFP+ 接口的 CRS 系列、CCR 系列设备 | 可用！ |
| Fiberstore | SFP-10G55-40 | 40km | 10G | Dual LC, SM | 1310nm | 带 SFP+ 接口的 CRS 系列、CCR 系列设备 | 可用！ |
| Fiberstore | SFP-10G32-40 | 40km | 10G | BiDi LC, SM | Tx:1330nm/Rx:1270nm | 带 SFP+ 接口的 CRS 系列、CCR 系列设备 | 可用！ |
| Fiberstore | SFP-10G23-40 | 40km | 10G | BiDi LC, SM | Tx:1270nm/Rx:1330nm | 带 SFP+ 接口的 CRS 系列、CCR 系列设备 | 可用！ |
| Optech | OPAK-TX1-00-C | 30m | 10G | RJ45 - Cat 6a/7 Cable | N/A | 带 SFP+ 接口的 CCR、CCR、CSS 系列设备 | 自 RouterOS v6.40rc20 版本起可用。 |
| ProLabs | SFP-10G-T-C | 30m | 10G | RJ45 - Cat 6a/7 Cable | N/A | 带 SFP+ 接口的 CCR、CCR、CSS 系列设备 | 自 RouterOS v6.40rc20 版本起可用。 |

</WideTable>

## 用于 RDS 的 U.2 磁盘 {#u2-disks-for-rds}

RDS2216-2XG-4S+4XS-2XQ 支持任意容量的 U.2 SSD，物理高度限制为 7 mm。只要满足该物理要求，硬盘均应受支持。以下型号已经过验证：

- Samsung PM9A3
- Samsung PM983
- Micron 7300 系列
- Micron 7400 系列
- WD DC SN640
- Transcend UTE210T
- Innodisk 4TG2-P
