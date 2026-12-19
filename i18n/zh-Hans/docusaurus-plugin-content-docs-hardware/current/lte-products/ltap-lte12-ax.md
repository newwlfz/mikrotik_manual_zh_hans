---
title: "LtAP LTE12 ax"
slug: /ltap-lte12-ax
source: https://manual.mikrotik.com/hardware/ltap-lte12-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:57:25.311Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LtAP LTE12 ax black outdoor case, front view](/img/1a1314d7c7747634.webp)

## [LtAP LTE12 ax](https://mikrotik.com/product/ltap_lte12) (LtAP-5HaxT2HaxD&EG120K-EA)

LtAP LTE12 ax 是一款坚固型无线接入点，配备 LTE Category 12 调制解调器、双频 Wi-Fi 6，支持 eSIM，并内置 GPS。

## 安全警告 {#safety-warnings}

- 在处理任何 MikroTik 设备之前，请了解与电路相关的危险，并熟悉防止事故的常规做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 本设备应由经过培训且符合资质的人员按照这些安装说明进行安装。安装人员负责确保设备的安装符合当地和国家的电气规范。
- 请勿尝试拆卸、维修或改装设备。如需维修服务，请联系 MikroTik 支持。
- 本产品可在室内和室外使用。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作步骤可能导致人员处于危险境地并损坏系统。在室外安装时，请确保使用防护等级至少为 IP54 的外壳。
- 我们无法保证不会因设备的错误使用而导致事故或损坏。使用本产品时请小心谨慎，风险自负。
- 插座应安装在设备附近，且应便于插拔。
- 如果设备发生故障，请断开其电源。最快的断电方式是从电源插座上拔下电源适配器。
- 本产品为 A 类产品。在居住环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全的方式处置，例如在指定区域处置。请熟悉将设备妥善运送至您所在地区指定收集点的流程。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境设定的辐射暴露限值。本 MikroTik 设备安装和运行时，应与您的身体、职业用户或公众保持 20 cm 以上的距离。

## 快速入门 {#quickstart}

- 打开底部盖板；
- 按照设备上的指示将 SIM 卡插入卡槽；
- 将设备连接到电源；
- 转到计算机的网络连接部分，找到名为“MikroTik-...”的无线网络。继续连接到该网络（查看贴纸上的无线密码）；
- 使用移动应用建立连接。或者，在 Web 浏览器中使用 WebFig，或在 https://mt.lv/winbox 使用“WinBox”配置工具。**提供多种配置方法以确保可访问性**；
- 下载并打开“WinBox”，然后选择“Neighbors”选项卡查找设备；
- 单击 MAC 地址。用户名为“admin”，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，然后在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单中，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择您的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 扩展槽和端口 {#extension-slots-and-ports}

![LtAP LTE12 ax connector panel with Ethernet ports, terminal blocks and USB](/img/5ef489a0fdd2f670.webp)

- 双频 Wi-Fi 6 接入点模块：2.4 GHz 802.11b/g/n/ax 2x2 和 5 GHz 802.11a/n/ac/ax 3x3；支持 AP/station/bridge/p2p 模式。板载天线为内置（2.4 GHz 下 6 dBi，5 GHz 下 7.5 dBi）；预留专用钻孔位，可加装 SMA 连接器以连接外置天线。
- 一个 miniPCIe 插槽和两个 Nano SIM 插槽，支持 eSIM。
- 内置 GNSS 模块。
- 三个千兆以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X）。连接其他网络设备时，直通线或交叉线均可使用。
- RJ45 串口控制台端口，配置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。
- 一个 USB type A 端口，用于存储设备或蜂窝调制解调器。

## 规格 {#specifications}

| **Parameter** | **Value** |
| --- | --- |
| **Product name** | LtAP-5HaxT2HaxD&EG120K-EA |
| **CPU** | Dual-Core EN7562CT 950 MHz |
| **CPU architecture** | ARM 32bit |
| **RAM type** | DDR3 |
| **Size of RAM** | 512 MB |
| **Storage** | NAND 128 MB |
| **Number of 1G Ethernet ports** | 3 |
| **MiniPCIe slots** | 1 |
| **Number of USB slots** | 1 USB type A |
| **SIM slots** | Dual Nano SIM, eSIM |
| **Switch chip model** | EN7562CT |
| **Wireless interface model** | MT7916AN (2.4 GHz), MT7976AN (5 GHz) |
| **Wireless** | 2.4 GHz 802.11b/g/n/ax, 5 GHz 802.11a/n/ac/ax, triple-chain 5 GHz radio |
| **GNSS standard** | GPS, GLONASS, Galileo, BeiDou, QZSS |
| **GNSS interface model** | AG3352Q |
| **LTE modem** | EG120K-EA |
| **TAC** | 86056104 |
| **MIMO DL** | 4x4 |
| **MIMO UL** | 1x1 |
| **LTE category** | 12 (600 Mbps downlink, 150 Mbps uplink) |
| **3G category** | R8 (DL: 42.2 Mbps; UL: 5.76 Mbps) |
| **LTE FDD bands** | 1 (2100 MHz) / 3 (1800 MHz) / 5 (850 MHz) / 7 (2600 MHz) / 8 (900 MHz) / 20 (800 MHz) / 28 (700 MHz) / 32 (1500 MHz) |
| **LTE TDD bands** | 38 (2600 MHz) / 40 (2300 MHz) / 41 (2500 MHz) |
| **3G bands** | 1 (2100 MHz) / 3 (1800 MHz) / 5 (850 MHz) / 8 (900 MHz) |
| **Number of DC inputs** | 3 (DC jack, PoE in, 2-pin terminal) |
| **DC jack input voltage** | 12–57 V |
| **PoE in input voltage** | 18–57 V |
| **2-pin terminal input voltage** | 12–57 V |
| **Power adapter nominal voltage** | 24 V |
| **Power adapter nominal current** | 1.2 A |
| **PoE in** | 802.3af/at |
| **Max power consumption (without attachments)** | 15 W |
| **Max power consumption** | 21 W |
| **Operating system** | RouterOS v7, License level 4 |
| **Operating temperature** | -40 °C to +70 °C |
| **Ingress protection** | IP66 |
| **Certifications** | CE, EAC, RoHS |

有关本产品的更多信息、规格、图片、下载和测试结果，请访问我们的网页：https://mikrotik.com/product/ltap_lte12

## 安装 {#mounting}

使用随附的安装配件，可将设备水平或垂直安装在墙壁或立柱上。

### 墙壁安装 {#wall-mounting}

1. 将设备贴靠在墙壁上，并标记安装点。
2. 在标记的位置钻孔，必要时插入墙壁膨胀管。
3. 使用合适的螺钉和随附的安装配件，将设备固定到墙壁上。

![LtAP LTE12 ax rear with heat sink fins for wall mounting](/img/44e062a66d935e0b.webp)

### 垂直立柱安装 {#vertical-pole-mounting}

1. 使用随附的螺钉将安装支架固定到设备背面的指定安装点。
2. 将喉箍穿过安装支架上的开口。
3. 将设备贴靠到杆上，并将喉箍环绕杆体。
4. 拧紧喉箍，将设备牢固固定到位。

![LtAP LTE12 ax with mounting brackets next to a vertical pole](/img/a1415e397d7e9d12.webp)

### 水平杆安装 {#horizontal-pole-mounting}

1. 使用随附的螺钉将安装支架固定到设备背面的指定安装点。
2. 将喉箍穿过安装支架上的开口。
3. 将设备贴靠到杆上，并将喉箍环绕杆体。
4. 拧紧喉箍，将设备牢固固定到位。

![LtAP LTE12 ax with mounting brackets next to a horizontal pole](/img/b4492c89058777d6.webp)

本设备的安装和配置应由具备资质的人员完成。

## 配置 {#configuration}

可以通过 WebFig（使用网页浏览器）、[WinBox](https://mt.lv/winbox) 工具或 MikroTik 移动应用进行配置。提供多种方式以确保可访问性。

- 要访问 WebFig，请在浏览器中打开 http://192.168.88.1。
- 对于 WinBox，请下载该工具，转到 Neighbors 选项卡，然后选择 MAC 地址。
- 对于移动应用，请连接到设备的无线网络，然后选择 Connect。默认 IP 地址和用户名已预先填入。

默认用户名为 "admin"。请在设备贴纸上查找密码。

应经常检查更新，以确保 RouterOS 软件保持最新，从而获得最佳性能和稳定性。在 WinBox 或 WebFig 中选择“Check for updates”按钮，即可更新到最新版本。

必须插入有效的 SIM 卡或设置 eSIM，并保持互联网连接处于活动状态，更新才能生效。

RouterOS 提供的配置选项远不止本文档所述内容。请参阅 [RouterOS 文档](https://mt.lv/help) 了解这些功能。

出于恢复目的，可以将设备引导进入重新安装模式。详情请参阅 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 文档。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择首选操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择“连接”以通过无线网络与设备建立连接。
- 选择“快速设置”，应用程序将通过几个简单步骤引导您完成所有基本配置设置。
- 高级菜单可用于完整配置所有必要设置。

## GPS

内置 GNSS 模块（AG3352Q）支持 GPS、GLONASS、Galileo、BeiDou 和 QZSS。需要外部有源 GPS 天线；将其连接到端口盖板后面的 SMA 连接器。

**重要：** 仅在设备断电时连接和断开有源天线。

必须安装 `gps` 软件包。使用 `/system package print` 检查。如果缺少该软件包，请下载对应 RouterOS 版本的额外软件包，使用 WinBox 或 WebFig 上传该软件包，然后重启设备。

启用并配置 GPS：

```ros
/system gps set enabled=yes
/system gps set gps-antenna-select=external
/system gps print
```

有关配置示例，请参阅 [GPS 手册](./docs/mobile-networking/gps/#basic-examples)。

## 供电 {#powering}

设备支持三路直流输入：

- DC jack（外径 5.5 mm、内径 2 mm，母头，正极插针）接受 12–57 V DC ⎓。包装内附 24 V、1.2 A 电源适配器。
- 以太网端口上的 PoE 输入符合 802.3af/at，接受 18–57 V DC ⎓。
- 2 针接线端子接受 12–57 V DC ⎓，例如用于 12/24 V ⎓ 车载连接。

设备还提供模拟输入和数字输出，用于外部传感器和继电器控制。

最大功耗为 21 W，无附件时为 15 W。将接地（大地）线连接到端口盖下方的螺钉上。

### 连接 PoE 适配器（不包含） {#connecting-to-a-poe-adapter-not-included}

- 将以太网线从设备连接到 PoE 适配器的 PoE out 端口。
- 将以太网线从 LAN 连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 正面状态 LED 行为 {#front-status-led-behavior}

- WIFI LED – 显示 Wi-Fi 接口状态。
- GNSS LED – 显示 GNSS 模块状态。
- USER LED – 用户自定义 LED，可在系统设置中配置。
- LTE LED – 显示 LTE 接口状态和活动。
- PWR LED – 设备已通电。

![LtAP LTE12 ax black case with front status LEDs](/img/0d6be1b22aac32a2.webp)

## miniPCIe slot

### SIM 卡连接 {#sim-card-connectivity}

设备有两个 SIM 插槽。SIM 插槽 1 连接焊接在板上的调制解调器，SIM 插槽 2 连接 miniPCIe 插槽中的卡。该连线方式固定，无法在 RouterOS 中更改。

miniPCIe 插槽支持 PCIe 和 USB 2.0 卡。它与 USB 2.0 type A 端口共用同一连接，因此只能使用 USB 端口或 miniPCIe 插槽中的一种，不能同时使用。要将 miniPCIe 插槽用于 USB 类型的 miniPCIe 卡，请将 USB 连接切换至该插槽：

```ros
/system routerboard usb set type=mini-PCIe
```

这会禁用设备正面的 USB 2.0 type A 端口。

使用 SIM 取卡针弹出 SIM 卡托，然后插入 SIM 卡，芯片朝下。板载调制解调器使用 SIM 插槽 1，miniPCIe 插槽中的卡使用 SIM 插槽 2。卡托支持 nanoSIM（4FF）。

内置 eSIM 模块可连接到板载调制解调器或 miniPCIe 插槽中的调制解调器。通过 `sim-link` 选择目标：

```ros
/interface/lte/settings/set sim-link=esim-to-onboard
/interface/lte/settings/set sim-link=esim-to-expansion
```

默认值 `esim-disconnected` 不会将 eSIM 连接到任何插槽。

### 调制解调器安装 {#modem-installation}

LtAP LTE12 ax 有一个焊接在板上的调制解调器，miniPCIe 插槽中没有调制解调器。内置天线仅用于板载调制解调器，且已连接。安装 miniPCIe 模块应由合格人员执行；处理电气设备时，请遵循安全注意事项。设备有一个 miniPCIe 插槽。

1. 拆包和处理电气组件时，请使用接地腕带，以避免静电放电（ESD）损坏。
2. 拆下机壳前顶部段的两颗螺丝，然后取下盖子。
3. 拆下机壳背面的 11 颗螺丝，然后取下机壳的其余部分。
4. 在设备正面朝向自己的情况下，抬起内框右侧的铰链段。
5. 找到 miniPCIe 插槽，并拆下出厂时固定的两颗螺丝。
6. 将随附的厚导热垫贴到卡上，然后将卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 与卡之间。
7. 用之前拆下的两颗螺丝固定卡。
8. 将内置天线线缆连接到调制解调器。如果安装外置天线，请敲出 GNSS 接头上方的塑料敲落孔，并将天线线缆穿过开口。
9. 在天线接头上涂抹硅橡胶，将其固定到位。
10. 使用外置天线时，将接头安装在前盖或机壳背面。使用 6.5 mm 钻头开孔。
11. 按相反顺序重新组装。PCB 螺丝的拧紧扭矩为 0.5 Nm，机壳盖/外壳螺丝的拧紧扭矩为 1 Nm。将设备重新装入机壳并用之前拆下的螺丝固定后，将移动运营商的 SIM 卡滑入 SIM 插槽，芯片朝下，且 SIM 卡与插槽齐平。该插槽支持 nanoSIM（4FF）。SIM 插槽 1 连接到焊接在板上的调制解调器，插槽 2 连接到 PCIe 模块。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

1. 在启动期间按住此按钮，直到绿色 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置。
2. 继续按住 Reset 按钮，直到 LED 变为常亮，然后松开按钮以启用 CAP 模式。设备随后开始搜索 CAPsMAN 服务器。
3. 要使用 Netinstall 工具重新安装 RouterOS，请让设备进入 BOOTP 模式。提供两个 booter 选项：Regular Booter 和 Backup Booter。如果其中一个选项不起作用，请验证这两个选项。
   - Regular Booter：要进入 Etherboot 模式，请在设备开机后按 Reset 按钮，并等待 1–2 秒。
   - Backup Booter：关闭设备电源。按住 Reset 按钮，然后打开设备电源。等待 LED 状态序列（闪烁、常亮、熄灭），然后松开按钮。设备将启动进入 BOOTP 模式，准备好使用 Netinstall 重新安装 RouterOS。具体取决于型号，这可能会由 USR、USER、System 或 ACT LED，或者 SFP 端口 LED 来指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装内包含设备随附的配件：

- 24 V、1.2 A 电源适配器。
- 软管卡箍。
- K-97 紧固套件。
- SIM 卡取卡针。

![LtAP LTE12 ax accessories: 24V 1.2A power adapter, 2 hose clamps, SIM ejector tool, K-97 fastening set](/img/24b724355f4f126b.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
