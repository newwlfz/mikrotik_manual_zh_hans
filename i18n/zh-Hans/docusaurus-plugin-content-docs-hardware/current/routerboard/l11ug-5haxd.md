---
title: "L11UG-5HaxD"
slug: /l11ug-5haxd
source: https://manual.mikrotik.com/hardware/l11ug-5haxd
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T21:27:17.997Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![L11UG-5HaxD](/img/ec8ebacd87b1d206.jpg)

![L11UG-5HaxD in its black ribbed enclosure](/img/00e8935b6a55ef3c.webp)

## [L11UG-5HaxD](https://mikrotik.com/product/l11ug_5haxd)

打造您自己的定制户外 5 GHz CPE 或 AP，配备 Wi-Fi 6、双核 ARM CPU、PoE-in、千兆以太网和 RouterOS v7！MMCX 连接器可打造多功能全向接入点和强大的点对点链路。完整规格和宣传册请参阅 [L11UG-5HaxD 产品页面](https://mikrotik.com/product/l11ug_5haxd)。

## 安全警告 {#safety-warnings}

- 在操作任何 MikroTik 设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 本产品的最终处置应遵守所有国家法律法规。
- 本产品不含外壳，应由经过培训且具备资质的人员安装到外壳中。安装人员负责确保设备安装符合当地和国家的电气规范。请勿尝试拆卸、维修或改装设备。
- 开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险，并损坏系统。
- 请使本设备远离水、火、潮湿或高温环境。
- 拆包和处理电气组件时，请使用接地腕带，以避免静电放电（ESD）损坏。拆包后，请将路由器放置在防静电垫上。安装设备时，请确保没有可能损坏或接触 PCB 板的物体。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如置于指定区域。请熟悉将设备正确运送至所在地区指定收集点的相关程序。
- 本产品为 A 类产品。在居住环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

按照以下简要步骤设置设备：

- 本产品不含外壳，设计用于安装到用户的终端产品或外壳中。兼容 MikroTik CA411-711 和 CA433U 外壳。
- 设备采用防静电包装。处理电气设备时，请遵守以下安全注意事项：拆包和操作电气组件时使用接地腕带，以避免静电放电（ESD）损坏；
- 拆包后，请将路由器放置在防静电垫上；
- 安装设备时，确保没有可能损坏或接触 PCB 板的物体；
- 可使用设备两侧 PCB 板上的出厂预留孔，将设备安装到所需位置；
- 使用以太网线将设备连接到随附的 PoE 注入器，接入数据+电源端；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 使用 WinBox 配置工具 https://mt.lv/winbox 进行配置。下载并打开 **WinBox**，然后选择“**Neighbors**”选项卡以查找设备；
- 单击 MAC 地址。用户名为“**admin**”，密码为空（或对于某些型号，请查看标签上的用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将已下载的软件包上传到 **WinBox** 的 **Files** 菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在 **QuickSet** 菜单中，设置“PTP Bridge AP”模式并选择您所在的国家，以应用国家法规设置；
- 根据所使用的天线设置天线增益；
- 在底部字段中设置路由器密码。

## 供电 {#powering}

设备可通过以下方式供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母座，插头中心针为正极）支持 12-28 V DC。
- 以太网端口支持无源 PoE 18-28 V DC ⎓。
最大负载下的功耗可达 15 W。

## 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 使用以太网线缆将设备连接到随附的 PoE 注入器的数据+供电端；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器。

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个千兆以太网端口；支持通过无源 PoE 注入器输入 18-28 V DC。
- 1 个 USB 端口。
- 2 个外部 MMCX 天线连接器。
- 集成无线模块，工作于 5 GHz，支持 802.11a/n/ac/ax 协议。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | L11UG-5HaxD |
| **Architecture** | ARM 32-bit |
| **CPU** | IPQ-5010, 2 core, 800 MHz |
| **RAM** | 256 MB |
| **Storage** | 128 MB, NAND |
| **Operating System** | RouterOS v7 (license level 4) |
| **Wireless 5 GHz** | 802.11a/n/ac/ax, 2 chains, 2400 Mbit/s |
| **10/100/1000 Ethernet ports** | 1 |
| **USB port** | 1 × USB type-A |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **PoE-in** | Passive PoE, 18-28 V |
| **DC jack input voltage** | 12-28 V |
| **Max power consumption** | 15 W |
| **Max power consumption without attachments** | 6 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, FCC, IC, EAC, ROHS |
| **IP rating** | IP00 |

有关本产品的更多信息、规格、图片和下载，请访问我们的网页：https://mikrotik.com/product/l11ug_5haxd

## 安装 {#mounting}

你可以将 L11UG-5HaxD 集成到多种场景中，例如自动售货机、ATM、售票亭等，但如果是独立搭建，你可能需要订购一款我们的铝制室内外壳。
这些外壳同样适用于 RB411、911、912 和 922，因此可以重复使用。

## 配置 {#configuration}

建议在 QuickSet 菜单中点击“检查更新”按钮，因为将 RouterOS 软件更新至最新版本可确保最佳性能和稳定性。请确保已选择设备使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉可用功能：https://mt.lv/help 如果无法使用 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。如需更多帮助，请咨询当地培训师，或自行成为培训师：https://mikrotik.com/training/about

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 常亮，此时松开即可启用 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开按钮，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论采用上述哪种选项，如果在设备通电前按下按钮，系统都将加载备份 RouterBOOT 加载程序。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- 欧盟开关电源 24 V DC ⎓，1.2 A，28.8 W。
- 带屏蔽连接器的千兆 PoE 注入器线缆（RBGPOE）。

## 天线使用 {#antenna-usage}

仅在设备关闭时连接和断开天线。

配置信息请参阅 [Wireless Interface](./docs/wireless/abgn/wireless-interface/)。

## 兼容外壳 {#compatible-enclosures}

兼容 CA411-711 和 CA433U MikroTik 外壳。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
