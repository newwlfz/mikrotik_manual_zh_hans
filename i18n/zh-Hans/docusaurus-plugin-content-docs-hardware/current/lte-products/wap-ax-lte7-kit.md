---
title: "wAP ax LTE7 kit"
slug: /wap-ax-lte7-kit
source: https://manual.mikrotik.com/hardware/wap-ax-lte7-kit
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![wAP ax LTE7 kit front view](/img/ab28db28cb8aebf8.webp) ![wAP ax LTE7 kit rear with the mounting plate and cooling fins](/img/3f5b27411dbd2efd.webp)

## [wAP ax LTE7 kit](https://mikrotik.com/product/wap_ax_lte7) (wAPGR-5HaxD2HaxD&R11e-LTE7)

新的 wAP LTE7 kit 是广受欢迎的 wAP ac LTE6 的升级产品。现在配备 Wi-Fi 6、CAT7 LTE、更强大的 ARM 平台和改进的天线增益。该设备采用我们改进的新一代 IP66 全天候防护外壳。

## 安全警告 {#safety-warnings}

- 在操作任何 MikroTik 设备之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 本设备应由经过培训且合格的人员按照这些安装说明进行安装。安装人员负责确保设备安装符合当地和国家的电气规范。
- 请勿尝试拆卸、维修或改装设备。如需维修，请联系 MikroTik 支持。
- 本产品可在室内和室外使用。开始安装前，请仔细阅读安装说明。使用错误的硬件和配置或未遵循正确的程序，可能会对人员造成危险并损坏系统。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担风险！
- 电源插座应安装在设备附近，且应便于触及。
- 如果设备发生故障，请将其断开电源。最快的方法是拔下电源适配器与电源插座的连接。
- 本产品为 A 类产品。在家庭环境中，本产品可能会造成无线电干扰，在这种情况下，用户可能需要采取适当的措施。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全方式进行处置，例如在指定区域处置。了解所在地区将设备正确运送至指定收集点的相关程序

## 快速入门 {#quickstart}

- 打开底部盖板；
- 按设备上的指示将 SIM 卡插入卡槽；
- 使用以太网线将设备连接到随附的 PoE 供电器 *“data+power”* 端；
- 将 PoE 供电器的数据端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 在计算机上进入网络连接部分，找到名为 *“MikroTik-...”* 的无线网络。然后连接到该网络（查看贴纸上的无线密码）；
- 使用移动应用程序建立连接。或者，在网页浏览器中使用 WebFig，或使用位于 https://mt.lv/winbox/ 的“WinBox”配置工具；**提供多种配置方式，以确保可访问性；**
- 在所选工具中使用默认 IP 地址 192.168.88.1 开始配置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡来查找设备；
- 然后使用 MAC 地址进行连接。用户名为“admin”，密码为空（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 单击“Check for updates”按钮，将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，然后在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您所在的国家/地区，以应用该国家/地区的法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 安装 {#mounting}

设备可以通过多种方式安装：墙壁、天花板、立柱，或放置在包装内附带的设计专用的 MikroTik 固定座中。包装内含带说明的钻孔模板，可帮助您安装以太网线缆并将其固定到天花板或墙壁上。包装中还包含一块钢制支架，用于放在吊顶板的另一侧，以及两颗螺丝和墙锚。设备可以使用扎带或钢夹固定到立柱上。
为防止底盖打开，可使用不同的螺丝。附带一颗 Torx T20 安全螺丝供选用。使用附带的 L 型扳手将其固定到底盖上。更换螺丝的详细说明位于包装内。

使用和安装本设备时，请注意最大允许暴露（MPE）安全距离，辐射体与身体之间至少保持 31 cm。

### 立柱安装 {#pole-mounting}

![Drawing of the wAP ax LTE7 kit rear with an UP arrow, with a strap routed through the bracket](/img/6bf6bbf7b0406e6a.webp)

![Drawing of the wAP ax LTE7 kit mounted on a pole with a metal clamp](/img/fdfbab7b78baa4b2.webp)

** 建议使用电工胶带增加材料之间的摩擦力。

- 将塑料扎带穿过孔安装到钢制支架上。
- 将支架安装到设备上。
- 用螺丝固定。
- 将设备安装到杆或桅杆上并调整对齐。
- 将以太网线缆穿过开口，连接到以太网端口。
- 合上底部卡扣，并用螺丝固定。
 建议使用扎带将以太网线缆固定在杆上，与设备的距离约为 30 cm。

### 壁挂/吸顶安装 {#wallceiling-mounting}

- 将安装模板放在墙壁或天花板上，并标记钻孔位置。

![Drawing of the wAP ax LTE7 kit wall mounting with 162.5 mm between the drill holes](/img/35a51811319757d0.webp)

- 安装孔之间的距离：**162.5 mm**
- 钻安装孔：为随附的膨胀管钻 **Ø 6 mm** 孔，或
- 如果直接安装到线缆导管中，则钻 **Ø 5 mm** 孔。
- 如有需要，插入随附的膨胀管。
- 使用 K-95 套件中随附的螺丝固定安装支架。
- 取下设备上的橡胶密封圈。
- 使用 PH2 螺丝刀拧松外壳螺丝。

![Drawing of the wAP ax LTE7 kit enclosure with the cover closed and then open](/img/8609dec5cac4198e.webp)

- 打开外壳，将以太网线缆穿过线缆入口。

![Drawing of the wAP ax LTE7 kit with the enclosure cover swung open](/img/8ac132d065ca3e3e.webp)

- 如果安装 ETH 插孔，请使用 **13 mm** 钻头钻孔。
- 如果仅布放线缆，请使用 **8 mm** 钻头钻孔。*（注意：此改装会降低设备的 IP 防护等级分类。）*

![Drawing of the wAP ax LTE7 kit enclosure with drill sizes for the ETH jack, cable inlet and wall holes](/img/f133af5d59e03f30.webp)

- 将设备安装到支架上：

![Drawing of the wAP ax LTE7 kit mounted on a wall, with two views of the wall bracket](/img/45f2457de4a5f3ce.webp)

将上部安装点挂到支架上。

- 向下滑动设备，直至其锁定到位。
- 安装 K-95 kit 中的橡胶密封圈以提供环境防护。

![Drawing of the wAP ax LTE7 kit with the cover open and a screw and washer being fitted](/img/a1668db5586e2165.webp)

- 连接 Ethernet 线缆并完成安装。
- 拧紧外壳螺丝并重新安装橡胶密封圈。
- 对于室外安装，使用防护密封件以确保环境防护。

:::warning

- 钻孔前，确保墙内没有隐藏的金属物体或管线。
- 确认安装表面能够承受设备的重量。
- 对于室外安装，在适用情况下使用随附的防风雨配件。

这种格式比逐张描述图片更简洁，也更容易遵循。
:::

### 线缆安装 {#cable-installation}

#### 准备线缆入口 {#preparing-the-cable-entry}

- 打开设备外壳。
- 确定橡胶密封件上所需的线缆入口位置。
- 使用锋利的刀或手术刀，沿标示的切割槽小心切开橡胶密封件。
- 仅切开所安装线缆所需的切口，以保持尽可能高的防护等级。

![Drawing of the wAP ax LTE7 kit cable entry with the cutting grooves labeled](/img/8fe181a0b4aeb3b0.webp)

#### 安装以太网线缆 {#installing-ethernet-cables}

- 将以太网线缆穿过橡胶密封圈上预先准备好的开孔。

![Drawing of the open wAP ax LTE7 kit enclosure with a thin tool passing through the rubber seal opening](/img/2f48d1f9ed3ba351.webp)

- 在将线缆穿过密封圈后，使用合适的连接器压接以太网线缆。

![Drawing of an Ethernet cable connected to a port inside the wAP ax LTE7 kit](/img/69d804249a2be452.webp)

- 将以太网线缆连接到设备内部所需的以太网端口。

### 备选线缆布线 {#alternative-cable-routing}

#### 裸线缆安装 {#bare-cable-installation}

- 若裸线缆直接从墙面引入，请在标注位置钻一个 **Ø 8 mm** 的孔穿透外壳。

![Drawing of the open wAP ax LTE7 kit enclosure with a bare cable routed through the hole](/img/ddd63d074a6b9255.webp)

- 将线缆穿过该孔，并在设备内部完成端接。

![Drawing of an Ethernet cable routed through the rubber seal of the open wAP ax LTE7 kit, connector at the port](/img/52353b9ff4063257.webp)

#### 预端接以太网线缆安装 {#pre-terminated-ethernet-cable-installation}

- 如果使用带有预装 RJ45 连接器的线缆，请在指示位置处钻一个 **Ø 13 mm** 的孔，穿透外壳。
- 将连接器穿过该孔，并连接到所需的以太网端口。
钻额外的孔会降低防护等级（IP 等级）。使用合适的硅胶或密封剂密封所有开口。钻孔后确保设备内部没有残留金属碎屑。

### 安装 microSIM 卡（如适用） {#installing-a-microsim-card-if-applicable}

- 将 microSIM 卡插入 SIM 卡槽。

![Drawing of a microSIM card being inserted into the SIM holder](/img/1e958da5a0b0e5d5.webp)

- 使用 SIM 卡座拨杆将卡推入到位，直至听到咔哒声。

![Drawing of the microSIM card pushed into the holder with the lever](/img/1c6297692e476c24.webp)

- 确认拨杆已完全锁定。

![Drawing of the SIM holder lever locked over the microSIM card](/img/e1c548d4aa737f81.webp)

#### 固定安装 {#securing-the-installation}

- 使用扎带整理并固定设备内部的所有线缆。

![Drawing of cables fixed inside the wAP ax LTE7 kit with zip ties](/img/6ced9a6e29c10bed.webp)

- 合上外壳盖。
- 使用 PH2 螺丝刀将外壳螺钉拧紧至 **0.8 Nm**。

![Drawing of the closed wAP ax LTE7 kit enclosure with four cables leaving the lower edge](/img/e413f73ee3e29b9e.webp)

- 重新将橡胶塞安装到螺钉上。

### 最终检查 {#final-check}

- 确保所有电缆入口均已妥善密封。
- 安装时确认标有 **“This side faces the wall”** 的一侧朝向正确。

## 扩展槽和端口 {#extension-slots-and-ports}

| **参数** | 值 |
| --- | --- |
| **产品代码** | wAPGR-5HaxD2HaxD&R11e-LTE7 |
| **架构** | ARM 64bit |
| **CPU** | IPQ-5010 |
| **CPU 核心数** | 2 |
| **CPU 线程数** | 2 |
| **CPU 频率** | 800 MHz |
| **RAM** | 256 MB |
| **存储** | 128 MB NAND |
| **1G 以太网端口** | 2 |
| **SIM 插槽** | 1 × Micro SIM 插槽 |
| **MiniPCIe 插槽** | 1 × MiniPCIe 插槽，已被 LTE 调制解调器占用 |
| **3G 类别** | R8 (DL 42.2 Mbps / UL 5.76 Mbps) |
| **3G 频段** | 1 (2100 MHz) / 3 (1800 MHz) / 5 (850 MHz) / 8 (900 MHz) |
| **LTE 类别** | 7 (DL 300 Mbps / UL 100 Mbps) |
| **LTE 调制解调器** | R11e-LTE7 |
| **TAC** | 35312597 |
| **MIMO 下行** | 2×2 |
| **MIMO 上行** | 1×1 |
| **LTE 频段（FDD）** | 1 (2100 MHz) / 3 (1800 MHz) / 5 (850 MHz) / 7 (2600 MHz) / 8 (900 MHz) / 20 (800 MHz) / 28 (700 MHz) / 32 (1500 MHz) |
| **LTE 频段（TDD）** | 38 (2600 MHz) / 40 (2300 MHz) / 41 (2500 MHz) |
| **无线 2.4 GHz** | 574 Mbit/s，2 条空间流，802.11b/g/n/ax，6.9 dBi，IPQ-5010，Wi-Fi 6 |
| **无线 5 GHz** | 1200 Mbit/s，2 条空间流，802.11a/n/ac/ax，7 dBi，QCN-6102，Wi-Fi 6 |
| **天线（2.4 GHz）** | 集成天线，增益 6.9 dBi |
| **天线（5 GHz）** | 集成天线，增益 7 dBi |
| **LTE 天线** | 集成定向 LTE 天线 |
| **复位按钮** | 用于配置复位、CAP 模式和 Netinstall 的多功能复位按钮 |
| **模式按钮** | 可通过软件配置的按钮 |
| **LED 指示灯** | 用户 LED 和接口状态 LED |
| **PoE-In** | 以太网端口 1 支持 802.3af/at PoE-In |
| **直流电源输入** | DC 插孔，输入范围 12–57 V |
| **防护等级** | IP66 |

![wAP ax LTE7 kit with the cover open, showing the Ethernet ports and the SIM and mounting area](/img/2f2676f1070e6fe5.webp)

## 配置 {#configuration}

完整 RouterOS 文档位于此处：https://mt.lv/help。设备预配置为 LTE CPE 路由器：**LTE 接口**充当受保护的 WAN 并启用 DHCP，而 LAN 网桥 `192.168.88.1/24` 提供 DHCP 和 DNS 服务。已启用双频室外 Wi‑Fi（2.4 GHz 和 5 GHz ax），采用 WPA2/WPA3 安全机制。

要访问设备，可通过任意以太网端口连接，或加入名为“MikroTik‑…”的默认 Wi‑Fi 网络。Wi‑Fi 密码印在贴在设备上的标签上。

可通过移动应用、网页浏览器中的 WebFig 或 WinBox 工具（可从 https://mt.lv/winbox/ 获取），使用默认 IP 地址 **192.168.88.1** 管理设备。如果该地址无法访问，请打开 WinBox，转到 `Neighbors` 标签页，然后发现设备。

如需恢复，可使用 Reset 按钮通过网络重新安装固件。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住 Reset 按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 要使用 [Netinstall](./docs/tags/netinstall/) 工具重新安装 RouterOS，请使设备进入 BOOTP 模式。有两种 booter 选项可用：**Regular Booter** 和 **Backup Booter**。建议对两个选项都进行验证，以防其中一个无法使用。
  - **Regular Booter:** 要进入 etherboot 模式，请在设备上电后等待 1–2 秒，然后按下 **Reset** 按钮。
  - **Backup Booter:** 关闭设备电源。按住 **Reset** 按钮，然后给设备上电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好通过 Netinstall 重新安装 RouterOS。根据型号不同，这可能由 **USR, USER, System** 或 **ACT** LED 指示，也可能由 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 随附部件 {#included-parts}

![wAP ax LTE7 kit included parts: power adapter, Gigabit PoE injector, hose clamp, K-95 kit and plastic tie straps](/img/16ac040953ba53be.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本列于 **`/system resource`** 中。其他操作系统尚未经过测试。
