---
title: "wAP ax"
slug: /wap-ax
source: https://manual.mikrotik.com/hardware/wap-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T18:59:40.157Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/wap-ax-518f9d27fdccdfca622786615b06097b.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![wAP ax](/img/54d372412bde265a.jpg)

## [wAP ax](https://mikrotik.com/product/wap_ax) (wAPG-5HaxD2HaxD)

wAP ax 为您的乡村度假屋或任何其他严苛环境（例如乡村加油站或公交站）带来快速可靠的 Wi-Fi 6。完整规格和宣传册请参阅 [wAP ax 产品页面](https://mikrotik.com/product/wap_ax)。

## 安全警告 {#safety-warnings}

- 在操作任何 MikroTik 设备之前，请了解电路相关的危险，并熟悉预防事故的常规做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 本设备应由经过培训且合格的人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家电气规范。请勿尝试拆卸、维修或改装设备。
- 本产品设计用于室外杆上安装，但也可在室内安装。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作步骤，可能导致人员危险和系统损坏。
- 因设备使用不当，无法保证不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 电源插座应安装在设备附近，且应便于触及。
- 设备故障时，请断开其电源。最快的方法是从电源插座上拔下电源适配器。
- 为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如放入指定区域。请熟悉将设备正确运送至当地指定收集点的相关流程。
- 本产品为 A 类产品。在家庭环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 确保你的 ISP 允许更换硬件并自动分配 IP 地址；
- 打开底部盖板；
- 使用以太网线将设备连接到随附 PoE 注入器的 *“data+power”* 端；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 打开计算机上的网络连接部分，找到名为“*MikroTik-...*”的无线网络，然后连接到该网络（查看标签上的无线密码）；
- 应通过无线网络使用移动应用进行配置，也可以使用 **WinBox** 配置工具 https://mt.lv/winbox。下载并打开 **WinBox**，然后选择 **Neighbors** 选项卡查找设备；
- 选择 MAC 地址。用户名为“**admin**”，无密码（某些型号请查看标签上的用户名和无线密码）；
- 要手动更新设备，请访问 mikrotik.com，选择你的型号，并在“Downloads”部分查找所需的软件包；
- 将下载的软件包上传到 **WinBox** 的 **Files** 菜单，然后重启设备。将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在 **QuickSet** 菜单中设置以下内容：选择所在国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## 安装 {#mounting}

该设备可以安装在墙壁、天花板或立杆上，也可以放置在包装内附带的 MikroTik 支架中。包装内包含带说明的钻孔模板，用于协助安装以太网线缆并将其固定到天花板或墙壁上。包装内还包含一个用于放在吊顶天花板另一侧的钢制支架，以及两颗螺钉和墙锚。可以使用尼龙扎带或钢制卡箍将设备固定到立杆上。
安全螺钉可防止底盖被打开。随附一颗 Torx T20 安全螺钉供选择使用，并附带一把 L 形扳手。更换螺钉的详细说明在包装内。

安装和使用该设备时，辐射器与身体之间应保持至少 31 cm 的距离。

**安装到桅杆或立杆上：**

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](/img/b21639053eb61552.webp)

**使用电工胶带增大材料之间的摩擦力。**

- 将塑料扎带穿过孔安装到钢制支架上。
- 将支架安装到设备上。
- 用螺钉固定。
- 将设备安装到立杆或桅杆上并调整对齐。
- 将以太网线缆穿过开口并连接到以太网端口。
- 关闭底部卡扣并用螺钉固定。
- 建议使用扎带将以太网线缆固定到立杆上，与设备的距离约为 30 cm。

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](/img/42ebcb18fdb0e686.webp)

**将设备安装到墙上：**

- 使用随附的模板标记钻孔位置。如有需要，也为以太网线缆钻孔。按实际情况对齐，具体取决于设备最终的安装方式。
- 如需要，插入膨胀螺栓，具体取决于墙体结构和材质。
- 将随附的钢制支架放置在墙面上。
- 使用螺钉将其固定到位。
- 将以太网线缆穿过开口，并连接到以太网端口。
- 将设备安装到钢制支架上
- 用螺钉将其固定到位。
- 合上底部卡扣。

## 安装到天花板上 {#mounting-on-the-ceiling}

![wAP 60G ceiling mounting diagram with numbered steps for the bracket and screws](/img/35cd19164cabfd89.webp)

包装中随附一个专用支架，用于安装到吊顶上。该支架由两部分组成，分别固定在吊顶板的两侧。

- 使用模板标记孔位。
- 将两个安装支架放在标记位置上。
- 用螺丝将它们固定在一起。
- 如果安装在墙面上，按相同方式继续组装。

- 将以太网线缆延伸穿过开口并连接到以太网端口。
- 将设备安装到钢制支架上。
- 用螺钉将其固定到位。
- 关闭底部卡扣。

## 底部盖板 {#bottom-lid}

- 底盖通过防脱螺钉固定到位。
- 使用 Philips PH2 螺丝刀拧松螺钉，但不要将其完全拆下。

![Bottom lid of the device with the retaining screw](/img/b67c9df3c35b1165.webp)

- 朝背离设备的方向拉动盖板，将其取下。

![wAP ac with a red arrow showing the bottom lid sliding off the case](/img/23a475b4789e443e.webp)

- Reassemble.

## 供电 {#powering}

设备可通过电源插孔或以太网端口供电，两者均在包装中提供：

- 直连电源插孔（5.5 mm 外径、2 mm 内径，母头，中心正极插头）接受 12-57 V ⎓ DC；
- 以太网端口接受 802.3af/at PoE 18-57 V ⎓ DC。

最大负载下的功耗可达 9 W。请将接地线连接到底部盖板下方的螺钉上。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线缆从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线缆从本地网络（LAN）连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。
接地螺钉位于底部盖子下方：

![wAP ac grounding screw and washer above the grounding point under the bottom lid](/img/e459e23d5228cdb3.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 2 个独立的 10/100/1000 Gigabit Ethernet 端口，支持自动纠正交叉/直通线缆（Auto MDI/X），因此连接其他网络设备时可以使用直通线或交叉线。

## 配置 {#configuration}

选择“Check for updates”按钮，将 RouterOS 更新到最新版本，以确保最佳性能和稳定性。

- Internet 连接配置 https://mt.lv/configuration；
- RouterOS 软件升级选项 https://mt.lv/upgrade；
除本文档所述内容外，RouterOS 还包含许多配置选项。建议访问 RouterOS 文档页面以熟悉各种功能：https://mt.lv/help。如果无法建立 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。可以通过网络启动设备，并使用 Netinstall 工具重新安装 RouterOS，以便进行恢复。此操作可通过第一个 Ethernet 端口完成。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到绿色 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住复位按钮，直到 LED 变为常亮，然后松开以启用 CAP 模式。设备随后将开始搜索 CAPsMAN 服务器。
- 如需使用 [Netinstall](./docs/tags/netinstall/) 工具重新安装 RouterOS，请将设备进入 BOOTP 模式。提供两种 booter 选项：**Regular Booter** 和 **Backup Booter**。建议验证这两个选项，以防其中一个无法工作。
  - **Regular Booter:** 要进入 etherboot 模式，请在设备通电并等待 1–2 秒后按下 **Reset** 按钮。
  - **Backup Booter:** 关闭设备电源。按住 **Reset** 按钮，然后给设备通电。等待 **LED** 序列（闪烁 → 常亮 → 熄灭），然后松开按钮。设备将启动进入 **BOOTP** 模式，准备好使用 **Netinstall** 重新安装 RouterOS。具体取决于型号，这可能会通过 **USR, USER, System** 或 **ACT** LED 指示，或通过 SFP 端口 LED 指示。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | wAPG-5HaxD2HaxD |
| **Architecture** | ARM 32bit |
| **CPU** | IPQ-5010, 2 cores, 800 MHz |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 256 MB |
| **Storage** | 128 MB NAND |
| **MTBF** | Approximately 100'000 hours at 25 °C |
| **Wi-Fi speed** | AX3000 |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2x2, 6.9 dBi, Wi-Fi 6, 574 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac/ax, 2x2, 7 dBi, Wi-Fi 6, 2400 Mbit/s |
| **Ethernet** | 2 × 1G |
| **DC inputs** | 2 (DC jack, PoE-IN) |
| **DC jack input voltage** | 12-57 V |
| **PoE in** | 802.3af/at |
| **PoE in voltage** | 18-57 V |
| **Max power consumption** | 9 W |
| **Max power consumption without attachments** | 9 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **IP rating** | IP54 |
| **CPU temperature monitor** | Yes |
| **PCB temperature monitor** | Yes |
| **Voltage monitor** | Yes |
| **Certification** | CE, FCC, IC, EAC, ROHS |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/wap_ax

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描 QR 码并选择所需操作系统。
- 安装并打开应用程序。
- 选择 **Connect**，通过无线网络与设备建立连接。查看贴纸上的无线密码。
- 用户名为“**admin**”，无密码（对于某些型号，请查看贴纸上的用户名和无线密码）。
- 选择 Quick Setup，应用程序将在几个简单步骤中引导你完成所有基本配置设置。
- 可使用高级菜单来完整配置所有必要的设置。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![wAP ax accessories: power adapter, Gigabit PoE injector, desktop stand, K-52 fastening set, ceiling mount bracket, wAP mount, hose clamp](/img/a4537cde5d551f97.webp)
