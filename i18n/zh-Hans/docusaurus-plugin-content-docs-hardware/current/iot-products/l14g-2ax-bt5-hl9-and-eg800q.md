---
title: "L14G-2ax-BT5-HL9&EG800Q (KNOT Gateway HL9)"
slug: /l14g-2ax-bt5-hl9-and-eg800q
source: https://manual.mikrotik.com/hardware/l14g-2ax-bt5-hl9-and-eg800q
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:30:20.324Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/l14g-2ax-bt5-hl9-and-eg800q-87762c8938cbe57a3dcfaa63cee67b53.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![KNOT Gateway HL9 with the lower part open, showing the board and Ethernet port](/img/f9479f22ec666562.webp) ![KNOT Gateway HL9 closed, white cylindrical outdoor case](/img/cb9a99a1b9413676.webp)

## [KNOT Gateway HL9](https://mikrotik.com/product/knot_gateway_hl) (L14G-2ax-BT5-HL9&EG800Q)

坚固型 IP66 IoT 网关，集成 BLE 5.1、915 MHz Wi-Fi HaLow、Wi-Fi、千兆以太网、LTE Cat 1 bis 和 GNSS。如需了解完整规格和宣传册，请参阅 [KNOT Gateway HL9 产品页面](https://mikrotik.com/product/knot_gateway_hl)。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解电路相关的危险，并熟悉预防事故的标准做法。
- 本产品的最终废弃处置应遵循所有国家法律和法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于室外安装，可安装在墙壁或杆上。开始安装前，请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作流程，可能造成人员危险并损坏系统。
- 仅使用制造商认可的电源和附件，这些电源和附件可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证设备使用不当不会导致事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备故障时，请断开其电源。最快的断开方式是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | L14G-2ax-BT5-HL9&EG800Q |
| **Architecture** | ARM 64-bit |
| **CPU** | IPQ-5010, 2 core, 800 MHz |
| **RAM / Storage** | 256 MB RAM / 128 MB NAND |
| **OS** | RouterOS v7, License Level 4 |
| **Mobile: LTE** | Category 1 bis (10 Mbps ↓ / 5 Mbps ↑) |
| **MIMO** | DL 1×1, UL 1×1 |
| **LTE FDD Bands** | 2 (1900 MHz), 4 (1700 MHz), 5 (850 MHz), 12 (700 MHz), 13 (700 MHz), 66 (1700 MHz) |
| **TAC** | 01688100 |
| **Wireless** | 2.4 GHz 802.11b/g/n/ax, Wi-Fi 6, 1 chain, 287 Mbit/s, 3.9 dBi |
| **Wi-Fi HaLow** | 915 MHz |
| **Bluetooth** | 5.1 |
| **Ethernet** | 1 × 1 GbE RJ45 (PoE-in 802.3af/at, 18-57 V) |
| **SIM** | 1 × Nano-SIM & eSIM |
| **Power** | PoE-in (18-57 V) or 2-pin terminal (12-57 V), max 7 W |
| **Cooling** | Passive |
| **Dimensions** | 254 × 88 × 57 mm |
| **Operating Temp.** | –40 °C … +50 °C |
| **MTBF** | Approximately 200,000 hours at 25 °C |
| **Certification** | FCC, IC, EAC |
| **IP** | IP66 |

## 快速入门 {#quickstart}

- 确保互联网服务提供商（ISP）允许硬件变更并自动分配 IP 地址；
- 将 ISP 网线连接到 Ethernet1 端口；
- 将设备连接到电源；
- 通过除 Ethernet1 以外的任意端口或无线网络“MikroTik-...”连接到设备（在标签上查看无线密码）；
- 使用移动应用程序建立连接。或者，在 Web 浏览器中使用 **WebFig**，或使用位于 https://mt.lv/winbox 的 **WinBox** 配置工具。**提供多种配置方法以确保可访问性；**
- 使用默认 IP 地址 `192.168.88.1` 在所选工具中开始配置。如果该 IP 地址不可用，请使用 **WinBox**，并选择“**Neighbors**”选项卡以查找设备；
- 通过 MAC 地址进行连接。用户名为“**admin**”，没有密码（或者，对于某些型号，请在标签上查看用户密码和无线密码）；
- 点击“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 通过将 RouterOS 软件升级到最新版本，可以确保获得最佳性能、稳定性和安全更新；
- 在 Quick Set 的 WISP AP 菜单中，选择您所在的国家/地区以应用国家/地区法规设置；
- 设置无线网络密码；
- 设置路由器密码。

## 安装 {#mounting}

该设备专为户外使用而设计，可以安装在墙壁或立杆上。

### 将设备安装在墙壁上 {#to-mount-the-device-on-the-wall}

- 钻 6 mm 的孔，与设备背面的安装点相对应，并为安全/锁定点额外钻孔；
- 将螺钉插入膨胀管，使螺钉头露出约 10 mm；

![KNOT Gateway HL9 wall mounting: screws in anchors with the head about 10 mm out, marked B](/img/f6d85d25026306b6.png)

- 放置设备并将其与安装点对齐；

![KNOT Gateway HL9 attachment points with distances 80 mm, 94 mm and 63 mm](/img/b60aa64414031dce.png)

- 拧紧螺钉，将设备固定到墙上。

![KNOT Gateway HL9 attachment points marked and anchors installed, with screws marked A](/img/553b3983a5a2daf1.png) ![KNOT Gateway HL9 mounting hardware: 2x 30 mm screw A, 2x 40 mm screw B, 4x anchors, 2x clamps](/img/88b12c8ab64bceb3.png)

### 将设备安装到立杆上 {#to-mount-the-device-on-a-pole}

- 将软管卡箍插入安装支架的孔中；
- 将设备贴靠立杆放置，并把卡箍绕在立杆上；
- 拧紧卡箍，将设备牢固固定到位。

![KNOT Gateway HL9 on a pole secured with two clamps](/img/1090de71679314c2.png)

:::warning
本设备的安装和操作应保证设备与人体之间至少保持 20 cm 的距离。在居住环境中操作本设备可能会造成无线电干扰。

本设备的安装和配置应由有资质的人员完成。
:::

## 供电 {#powering}

- 2 针端子接受 12-57 V DC⎓；
- 以太网端口支持 802.3af/at Power over Ethernet 18-57 V DC。

最大功耗可达 7 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 用以太网线将设备连接到 PoE 适配器的 **PoE + DATA** 端口；
- 用以太网线将本地网络（LAN）连接到 PoE 适配器的 **DATA** 端口；
- 将电源线连接到适配器，然后将其插入电源插座。

## 蜂窝调制解调器配置 {#cellular-modem-configuration}

Sub-menu: `/interface lte`

有关频段选择、漫游或高级选项，请参阅 [LTE/5G 手册](./docs/mobile-networking/lte-5g/)。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动过程中按住此按钮，直到绿色 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 持续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 要使用 [Netinstall](./docs/tags/netinstall/) 实用工具重新安装 RouterOS，请将设备进入 BOOTP 模式。有两个 booter 选项可用：**Regular Booter** 和 **Backup Booter**。建议验证这两个选项，以防其中一个不可用。
  - **Regular Booter：**要进入 etherboot 模式，请在设备上电并等待 1–2 秒后按下 **Reset** 按钮。
  - **Backup Booter：**关闭设备电源。按住 **Reset** 按钮，然后给设备上电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，可通过 **Netinstall** 重新安装 RouterOS。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- KNOT Gateway HL9。
- 24 V、0.5 A 电源适配器。
- 千兆 PoE 注入器。
- K-66 固定套件。
- 软管卡箍（2 个）。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
