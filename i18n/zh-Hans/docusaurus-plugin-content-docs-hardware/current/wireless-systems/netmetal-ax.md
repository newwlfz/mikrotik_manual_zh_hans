---
title: "NetMetal ax"
slug: /netmetal-ax
source: https://manual.mikrotik.com/hardware/netmetal-ax
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-20T00:21:49.328Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![NetMetal ax](/img/968aa8d79379672b.jpg)

## [NetMetal ax](https://mikrotik.com/product/netmetal_ax) (L23UGSR-5HaxD2HaxD-NM)

网络领域的火星探测器。最坚固耐用的远距离室外接入点——现已支持 Wi-Fi 6！完整规格和宣传册请参阅 [NetMetal ax 产品页面](https://mikrotik.com/product/netmetal_ax)。

## 安全警告 {#safety-warnings}

- 处理任何设备之前，请先了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家和地区的法律法规执行。
- 在任何墙面上安装接入点的所有安装方式均需获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于在室外立杆上安装。开始安装前，请仔细阅读安装说明。使用错误的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请先阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的断开方式是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 这是 A 类设备。在居住环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

配置与 AP 模式下的 PTP Bridge 相同，PTMP 设置的无线模式同样设置为 AP。可直接使用该地址访问路由器。如果设备连接到启用了 DHCP Server 的网络，则在网桥接口上配置的 DHCP Client 将获取 IP 地址，该地址可用于访问路由器。

按照以下简要步骤设置设备：

- 打开上盖（请参阅[拆卸上盖和底盖](./hardware/netmetal-ax/#removing-upper-and-bottom-covers)）；
- 将外置天线连接到 SMA 连接器（请参阅[天线使用](./hardware/netmetal-ax/#antenna-usage)）；
- 打开底盖（请参阅[拆卸上盖和底盖](./hardware/netmetal-ax/#removing-upper-and-bottom-covers)）；
- 将 ISP 线缆连接到设备，确保 ISP 允许硬件变更并会自动分配 IP 地址；
- 将设备连接到电源（请参阅[供电](./hardware/netmetal-ax/#powering)）；
- 导航到计算机上的网络连接部分，找到名为“*MikroTik-...*”的无线网络。连接该网络（请查看贴纸上的无线密码）；
- 配置应通过无线网络使用移动应用程序进行，也可以使用 **WinBox** 配置工具 [https://mt.lv/winbox](https://mt.lv/winbox)；
- 下载并打开 **WinBox**，选择 **Neighbors** 选项卡以查找设备；
- 点击 MAC 地址。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WinBox** 的“**Files**”菜单并重启设备。将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在 wifi-interface 菜单中设置以下内容：选择所在国家/地区以应用国家/地区法规设置；SSID；模式；请参阅手册页：[WiFi](./docs/wireless/wifi/)
- 设置无线网络安全配置文件；
- 如需使用 SIM 卡，请打开外壳并将所需调制解调器安装到 miniPCIe 插槽中；
- 将 Nano SIM 卡插入插槽。

## 供电 {#powering}

设备可通过以下方式供电：

- Ethernet 端口支持被动 PoE，输入电压 18-28 V DC；
- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插头）支持 12-28 V DC。

未连接附件时的最大功耗为 12 W，在最大负载下可达 25 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线从本地网络 (LAN) 连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 点击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导你完成所有基本配置设置。
- 可使用高级菜单全面配置所有必要设置。

## 拆卸上盖和底盖 {#removing-upper-and-bottom-covers}

- 拆卸上盖：拧松两个手拧螺钉，然后将上盖从主体上滑出。不要完全取下螺钉；组装时，紧固扭矩为 0.2 Nm。
- 拆卸底盖：松开两个固定件的卡扣，底盖即可打开。

![NetMetal ax underside with numbered arrows at the top and bottom cover screws and clips](/img/26178b9c61788031.webp)

## 安装 {#mounting}

NetMetal ax 专为户外使用设计，可安装在立杆或 DIN 导轨上。

安装时，请确保线缆引入口朝下。
本设备的 IP 防护等级为 IP66。建议使用 Cat6 屏蔽线缆。
警告！本设备安装和运行时，设备与人体之间应保持至少 20 cm 的距离。在住宅环境中运行本设备可能造成无线电干扰。本设备的安装和配置应由具备资质的人员完成。包装内随附安装用喉箍。

![NetMetal ax on a pole with a hose clamp, TOP and BOTTOM marked](/img/888d0d7f203dd8db.webp)

- 将喉箍穿过设备背面的开口。
- 将其固定到立杆或桅杆上。
- 使用 PH2 螺丝刀对准并拧紧喉箍螺丝。
- 设备放置时应始终使顶盖朝上。

![NetMetal ax on a pole, hose clamp through the opening on the back of the device](/img/f15a01cb176e5195.webp)

- 安装在 DIN 导轨上时，请在包装中找到专用支架，并用四颗螺丝将其固定到设备背面。

![Back of the NetMetal ax with the DIN rail bracket secured by four screws](/img/40aa019a9c63ef9b.webp)

使用随附的安装支架，即可将设备滑入 DIN 导轨。

## 接地 {#grounding}

安装基础设施（铁塔和桅杆）以及路由器本身必须正确接地。设备配有接地线固定螺钉。将接地线连接到接地螺钉，然后将接地线的另一端连接到已接地的桅杆。

![NetMetal ax grounding screw with the grounding wire attachment point on the housing](/img/b3a6ace755736ed2.webp)

请将所有松散的以太网线和天线线缆固定在距设备约 30cm 的杆或桅杆上，以免线缆重量拉扯端口和连接器。

## 正面状态 LED 行为 {#front-status-led-behavior}

RouterOS 允许按用户意愿配置每个 LED 的活动状态。可将 LED 配置为显示无线信号强度、在接口有流量活动时闪烁，以及许多其他选项。详情请参阅 [LEDs](./docs/hardware/leds/) 页面。
该设备的出厂默认配置：

![Status LED panel: numbered LEDs 1 to 8 labeled PWR, USR, SFP, ETH and four signal strength bars](/img/526195de166b417d.webp)

- 蓝色常亮 – 设备已通电。
- 绿色常亮 – SFP 端口处于活动状态。
- 绿色常亮 – 以太网端口处于活动状态。
- 绿色常亮 – 五个绿色 LED 的组合，显示信号强度。

## 配置 {#configuration}

该设备配置为无线接入点，以太网端口配置为 DHCP Client，用于连接 ISP 路由器或交换机。无线接口上已配置 DHCP Server。
建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备将要使用的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，所有来自 Internet 端口的访问均被阻止）。
如需恢复，可引导设备以重新安装，请参阅 [Reset button](./hardware/netmetal-ax/#reset-button) 章节。

## 扩展槽和端口 {#extension-slots-and-ports}

- 千兆以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X）。直通线或交叉线均可用于连接其他网络设备。
- SFP 端口（支持 2.5G）。
- 外置 SMA 天线接头。
- MiniPCIe 插槽。
- 集成无线模块，工作频率 2.4 GHz，支持 802.11b/g/n/ax 协议。
- 集成无线模块，工作频率 5 GHz，支持 802.11a/n/ac/ax 协议。
- USB type-A。
- Nano SIM 插槽。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 启动时按住此按钮，直到 LED 开始闪烁，松开按钮即可重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- EU 开关电源 24 V ⎓ 1,2 A。
- 千兆 PoE 供电器。
- K-27 DIN 导轨支架安装套件。
- 软管卡箍 40/60 w2 A2 9 mm。
支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## MiniPCIe 插槽使用 {#minipcie-slot-usage}

此 NetMetal ax 版本未安装调制解调器。安装模块时，需要拆下上盖并打开底盖（参见 [拆卸上盖和底盖](./hardware/netmetal-ax/#removing-upper-and-bottom-covers)）。安装 miniPCIe 模块应由具备资质的人员完成。处理电气设备时，请遵循安全注意事项：

- 拆包和处理电气组件时，使用腕部接地带，以避免静电放电（ESD）损坏。
- 使用螺丝刀拆下四颗螺钉。

![NetMetal ac² with the top cover lifted and arrows at the four screws to remove](/img/3d63a4287bb06b8b.webp)

- 向上提起以拆下顶盖。
- 在 PCB 上找到 miniPCIe 插槽，并拆下两颗出厂时已安装的螺钉。

![NetMetal ac² board with the miniPCIe slot marked by an arrow](/img/d6c2929801f06cb6.webp)

- 将随附的厚导热垫贴到卡上，然后将卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 和卡之间。
- 使用之前拆下的两颗螺钉将卡固定到位。
- 将灰色 uFL 连接器连接到调制解调器的 MAIN 天线连接器，将黑色线缆连接到辅助（或 AUX）连接器。
- 将较薄的导热垫贴到卡的顶部。

![NetMetal ac² housing with two cable holes marked for SMA connectors](/img/5c2c2beff2ec1921.webp)

- 为 SMA 连接器钻孔。
- 将线缆穿过卡孔。
- 重新组装。

组装时，确保橡胶密封圈牢固地贴合机壳周围并均匀展开，以防进水。机壳螺钉扭矩 2,5 Nm。
为已安装的网卡安装天线时，请确保天线之间相互分开，并与无线天线保持足够的距离。

## 天线使用 {#antenna-usage}

天线安装。警告：安装人员有责任确保在美国（或适用 FCC 规则的地方）使用经授权的天线时，仅使用经该产品认证的天线。根据 FCC 规则 CFR47 第 15.204 部分，明确禁止使用未经该产品认证的任何其他天线。安装人员应根据国家法规和天线类型配置天线的输出功率级别。带接头的设备需要由专业人员安装，以确保符合健康与安全要求。
经批准的 2GHz 天线列表：

- 5 dBi Dipole ACOMNIRPSMA
LIST OF APPROVED 5GHz ANTENNAS:

- 30 dBi 抛物面天线 MTAD-5G-30D3
- 19 dBi 扇区天线 MTAS-5G-19D120
可使用与上述类型相同且增益更低的天线，以符合认证要求。
有关 WiFi 接口的更多信息：[WiFi](./docs/wireless/wifi/)

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | L23UGSR-5HaxD2HaxD-NM |
| **Architecture** | ARM 32-bit |
| **CPU** | IPQ-5010, 2 core, 800 MHz |
| **RAM** | 256 MB |
| **Storage** | 128 MB, NAND |
| **Operating System** | RouterOS v7 (license level 4) |
| **Wireless 2.4 GHz** | 802.11b/g/n/ax, 2 chains, 574 Mbit/s |
| **Wireless 5 GHz** | 802.11a/n/ac/ax, 2 chains, 2400 Mbit/s |
| **Antenna** | 2 × RP-SMA female, antennas not included |
| **10/100/1000 Ethernet ports** | 1 |
| **SFP ports** | 1 (2.5G supported) |
| **USB port** | 1 × USB type-A |
| **SIM slots** | 1 × Nano SIM |
| **miniPCIe slots** | 1 |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **PoE-in** | Passive PoE, 18-28 V |
| **DC jack input voltage** | 12-28 V |
| **Max power consumption** | 25 W |
| **Max power consumption without attachments** | 12 W |
| **Cooling type** | Passive |
| **Dimensions** | 143 × 247 × 48 mm |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 200,000 hours at 25 °C |
| **Certification** | CE, FCC, IC, EAC, ROHS |
| **IP rating** | IP66 |

有关本产品的更多信息、规格、图片、下载和测试结果，请访问我们的网页：https://mikrotik.com/product/netmetal_ax

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
