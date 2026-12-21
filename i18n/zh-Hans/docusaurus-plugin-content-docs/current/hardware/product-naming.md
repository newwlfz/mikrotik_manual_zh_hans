---
sidebar_key: "hardware/product-naming"
sidebar_position: 9
title: "产品命名"
description: "MikroTik 产品命名遵循 RouterBOARD 型号的结构化约定，详细说明板卡系列、有线/无线接口、CPU 核心以及频段和功率等级等无线特性，帮助用户快速识别硬件规格。"
tags:
  - 'routerboard'
  - 'product-naming'
  - 'board-features'
source: https://manual.mikrotik.com/docs/hardware/product-naming
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "产品命名"
---

MikroTik 产品代码初看可能令人困惑，但它们都遵循一套逻辑命名规则。借助这套规则，你可以通过产品代码识别产品的主要功能和规格。本页说明 MikroTik 产品代码各段的含义，并以部分型号为例进行解读。

## RouterBOARD 命名 {#routerboard-naming}

RouterBOARD（简写为 RB）产品代码采用以下格式：

`<board name> <board features>-<built-in wireless> <wireless card features>-<connector type>-<enclosure type>`

### 板卡名称 {#board-name}

板卡名称分为三种类型：

- **3 符号名称**：
  - 第 1 个符号表示系列（数字或字母）。新增：D - Dakota，C - Cypress，S - Chateau，L - Maple，E - Econet，MA - Miami。
  - 第 2 位数字表示潜在有线接口（Ethernet、SFP、SFP+）的数量。
  - 第 3 位数字表示潜在无线接口（内置接口以及 mPCI 和 mPCIe 插槽）的数量。
- **单词**：正在使用的名称包括 **OmniTIK、Groove、SXT、SEXTANT、Metal、LHG、DynaDish、cAP、wAP、LDF、DISC、mANTBox、QRT、hAP、hEX**。如果板卡在硬件上有根本性变化（例如完全不同的 CPU），则在末尾添加修订版本。
- **特殊命名**：600、800、1000、1100、1200、2011、3011 和 4011 板卡是系列的独立代表，或者具有超过 9 个有线接口，因此名称简化为整百数或开发年份。

### 板卡特性 {#board-features}

板卡特性紧跟在板卡名称之后，两者之间没有空格或连字符。例外情况是板卡名称为单词：此时用一个空格将板卡特性与名称分隔开。

这些特性的顺序如下：

- **U** – USB 端口。
- **P** – 带控制器的供电注入。
- **i** – 不带控制器的单端口供电注入器。
- **A** – 额外内存、更高的许可证级别，或两者兼有。
- **H** – 更强大的 CPU。
- **G** – 千兆以太网（可与 U、A 或 H 组合使用，不与 L 一起使用）。
- **L** – 精简版。
- **D** – 额外存储磁盘（SSD 或 M.2）。
- **S** – SFP 端口（SwitchOS 设备的旧式用法）。
- **e** – PCIe 接口扩展卡。
- **xN** – CPU 核心数（例如 x2、x16、x36）。
- **R** – 同时具有 USB 和 PCIe 线路的 MiniPCIe 插槽。
- **M** – 同时具有 USB 和 PCIe 线路的 M.2 插槽。

### 内置无线功能详情 {#built-in-wireless-details}

如果板卡内置无线功能，则其特性按以下格式书写：

`<band><power_per_chain><protocol><number_of_chains>`

- **band**：
  - **6** - 6 GHz。
  - **5** - 5 GHz。
  - **2** - 2.4 GHz。
  - **52** - 双频 5 GHz 和 2.4 GHz。
- **power per chain**：
  - （未使用）-“Normal”- 6 Mbps 802.11a 下 &lt;23 dBm。6 Mbps 802.11g 下 &lt;24 dBm。
  - **H** -“High”- 6 Mbps 802.11a 下 23-24 dBm。6 Mbps 802.11g 下 24-27 dBm。
  - **HP** -“High Power”- 6 Mbps 802.11a 下 25-26 dBm。6 Mbps 802.11g 下 28-29 dBm。
  - **SHP** -“Super High Power”- 6 Mbps 802.11a 下 27+ dBm。6 Mbps 802.11g 下 30+ dBm。
- **protocol**：
  - （未使用）- 适用于仅支持 802.11a/b/g 的板卡。
  - **n** - 适用于支持 802.11n 的板卡。
  - **ac** - 适用于支持 802.11ac 的板卡。
  - **ax** - 适用于支持 802.11ax 的板卡。
  - **be** - 适用于支持 802.11be 的板卡。
  - **bn** - 适用于支持 802.11bn 的接口。
- **number\_of\_chains**：
  - （未使用）- 单链。
  - **D** - 双（2）链。
  - **T** - 三（3）链。
  - **Q** - 四（4）链。
  - **P** - 五（5）链。
  - **H** - 六（6）链。
  - **S** - 七（7）链。
  - **O** - 八（8）链。
  - **N** - 九（9）链。
  - **E** -“Ene”（10）链（表示“deca”的 D 已被占用）。

### 连接器类型 {#connector-type}

- (Not used) - 该型号仅提供一种连接器选项。
- **MMCX** - MMCX 连接器类型。
- **u.FL** - u.FL 连接器类型。

### Enclosure type

- (Not used) - 产品外壳的主要类型。
- **BU** - 板卡单元（无外壳），适用于需要仅板卡选项但主产品带外壳的情况。
- **RM** - 机架式外壳。
- **IN** - 室内外壳。
- **EM** - 扩展内存。
- **LM** - 精简内存。
- **BE** - 黑色版外壳。
- **TC** - 塔式（垂直）外壳（适用于 hEX、hAP 及其他家用路由器）。
- **OUT** - 室外外壳。

### 特定 OUT 外壳类型 {#specific-out-enclosure-types}

- **SA** - 扇区天线外壳（适用于 SXT）。
- **HG** - 高增益天线外壳（适用于 SXT）。
- **BB** - Basebox 外壳（适用于 RB911）。
- **NB** - NetBox 外壳（适用于 RB911）。
- **NM** - NetMetal 外壳（适用于 RB911）。
- **QRT** - QRT 外壳（适用于 RB911）。
- **SX** - Sextant 外壳（适用于 RB911、RB711）。
- **SXTsq** - SXTsq 外壳。
- **PB** - PowerBOX 外壳（适用于 RB750P、RB950P）。
- **XL** - 超大外壳（例如，更大尺寸的 LHG）。
- **LTm** - LtAP mini 机壳。
- **LT** - LtAP 机壳。
- **KN** - KNOT 机壳。

## 产品代码示例 {#product-code-examples}

### RB912UAG-5HPnD

- RB - RouterBOARD。
- 912 - 第 9 系列主板，带有 1 个有线（以太网）接口和两个无线接口（内置和 mini PCIe）。
- UAG - 具有 USB 端口、更多内存和千兆以太网端口。
- 5HPnD - 具有内置 5 GHz 高功率双链无线网卡，支持 802.11n。

### RBD52G-5HacD2HnD-TC

[hAP ac²](https://mikrotik.com/product/hap_ac2) 的产品代码为：

- RB - RouterBOARD（在新产品中已弃用）。
- D - Dakota 系列 CPU。
- 5 - 有线接口。
- 2 - 无线接口。
- G - 千兆。
- 5HacD - 内置 5 GHz 高功率双链无线网卡，支持 802.11ac。
- 2HnD - 内置 2.4 GHz 高功率双链无线网卡，支持 802.11n。
- TC - 塔式机箱。

### C52iG-5HaxD2HaxD-TC

[hAP ax²](https://mikrotik.com/product/hap_ax2) 的产品代码：

- C - Cypress 系列 CPU。
- 5 - 有线接口。
- 2 - 无线接口。
- i - 不带控制器的单端口电源注入器。
- G - 千兆。
- 5HaxD - 内置 5 GHz 高功率双链无线网卡，支持 802.11ax。
- 2HaxD - 内置 2.4 GHz 高功率双链无线网卡，支持 802.11ax。
- TC - 塔式机箱。

## Cloud Core Router 命名 {#cloud-core-router-naming}

Cloud Core Router（简写 CCR）的产品代码采用以下格式：

`<4 digit number>-<list of ports>-<enclosure type>`

- **4 位数字**：
  - 第 1 位表示系列。
  - 第 2 位保留。
  - 第 3 位和第 4 位表示设备上的 CPU 核心总数。
- **端口列表**：
  - -n**G** - 1G 以太网端口数量。
  - -n**P** - 支持 PoE-out 的 1G 以太网端口数量。
  - -n**C** - 1G 以太网/SFP 组合端口数量。
  - -n**S** - 1G SFP 端口数量。
  - -n**G+** - 2.5G 以太网端口数量。
  - -n**P+** - 支持 PoE-out 的 2.5G 以太网端口数量。
  - -n**C+** - 10G 以太网/SFP+ 组合端口数量。
  - -n**S+** - 10G SFP+ 端口数量。
  - -n**XG** - 5G/10G 以太网端口数量。
  - -n**XP** - 支持 PoE-out 的 5G/10G 以太网端口数量。
  - -n**XC** - 10G/25G SFP+ 组合端口数量。
  - -n**XS** - 25G SFP+ 端口数量。
  - -n**Q+** - 40G QSFP+ 端口数量。
  - -n**XQ** - 100G QSFP+ 端口数量。
  - -n**DQ** - 200G QSFP56 端口数量。
  - -n**DDQ** - 400G QSFP-DD 端口数量。
- **机箱类型**：与 RouterBOARD 产品相同。

## Cloud Router Switch 和 Cloud Smart Switch 命名 {#cloud-router-switch-and-cloud-smart-switch-naming}

Cloud Router Switch（简写 CRS，RouterOS 设备）和 Cloud Smart Switch（简写 CSS，SwOS 设备）的产品代码采用以下格式：

`<3 digit number>-<list of ports>-<built-in wireless card>-<enclosure type>`

- **3 位数字**：
  - 第 1 位数字表示系列。
  - 第 2 位和第 3 位数字表示有线接口（以太网、SFP、SFP+）的总数。
- **端口列表**：
  - -n**F** - 100M 以太网端口数量。
  - -n**Fi** - 带 PoE-out 注入器的 100M 以太网端口数量。
  - -n**Fp** - 带受控 PoE-out 的 100M 以太网端口数量。
  - -n**Fr** - 带反向 PoE（PoE-in）的 100M 以太网端口数量。
  - -n**G** - 1G 以太网端口数量。
  - -n**P** - 带 PoE-out 的 1G 以太网端口数量。
  - -n**C** - 组合 1G 以太网/SFP 端口数量。
  - -n**S** - 1G SFP 端口数量。
  - -n**G+** - 2.5G 以太网端口数量。
  - -n**P+** - 带 PoE-out 的 2.5G 以太网端口数量。
  - -n**C+** - 组合 10G 以太网/SFP 端口数量。
  - -n**S+** - 10G SFP+ 端口数量。
  - -n**XG** - 5G/10G 以太网端口数量。
  - -n**XP** - 带 PoE-out 的 5G/10G 以太网端口数量。
  - -n**XC** - 组合 10G/25G SFP+ 端口数量。
  - -n**XS** - 25G SFP+ 端口数量。
  - -n**Q+** - 40G QSFP+ 端口数量。
  - -n**XQ** - 100G QSFP+ 端口数量。
  - -n**DQ** - 200G QSFP56 端口数量。
  - -n**DDQ** - 400G QSFP-DD 端口数量。
  - `-nP` 表示支持 IEEE 802.3af/at 的 PoE-out 端口（PoE 和 PoE+）。
  - `-<n>B` 表示支持 IEEE 802.3af/at/bt 的 PoE-out 端口（包括 PoE++、802.3bt 高功率 PoE）。
- **内置无线网卡**：与 RouterBOARD 产品相同。
- **机壳类型**：与 RouterBOARD 产品相同。
