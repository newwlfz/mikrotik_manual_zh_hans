---
title: "RBM33G"
slug: /rbm33g
source: https://manual.mikrotik.com/hardware/rbm33g
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![RBM33G](/img/c3cd190322c3d0c9.jpg)

## [RBM33G](https://mikrotik.com/product/rbm33g)

功能强大的 OEM 板，配备三个千兆 LAN 和两个 miniPCIe 插槽。完整规格和宣传册请参阅 [RBM33G 产品页面](https://mikrotik.com/product/rbm33g)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规进行处理。
- 在墙面上安装接入点的所有安装方法均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品预期安装在室外杆上，但也可在室内安装。请在开始安装前仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商认可的电源和附件，这些均可在本产品的原始包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请小心使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的做法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

## 首次使用 {#first-use}

- （可选）将设备安装到外壳中。
- 将线缆连接到无线网卡和以太网端口。
- 插入电源线（直接连接或通过 PoE 注入器）以开启设备。
- 初始连接必须使用以太网线完成，并使用 MikroTik WinBox 工具。应使用 WinBox 连接到默认 IP 地址 192.168.88.1，用户名为 `admin`，密码为空（或者对于某些型号，查看贴纸上的用户密码和无线密码）。
- 建议点击“检查更新”按钮，将 RouterOS 软件更新至最新版本，以确保最佳性能和稳定性。
- 选择所在国家以应用国家法规设置（如适用），并在随后加载的屏幕上设置密码。

## 组装 {#assembly}

M33G 适用于专业用途。每台设备均采用 ESD 防护包装。处理电气设备时，请遵守以下安全注意事项：

- 拆包和处理电气组件时，请使用接地腕带，以避免静电放电（ESD）损坏。
- 拆包后，将路由器放置在防静电垫上。
- 安装设备时，请确保没有任何可能损坏或接触 PCB 板的物体。
- 请注意，ETH、USB 和其他端口延伸超出 PCB 板的周边。
使用出厂提供的 PCB 板上的四个孔，可将设备安装在所需位置，这些孔位于设备两侧。

## 安装 {#mounting}

本设备的安装和配置应由具备资质的人员执行。

安装基础设施（塔架和桅杆）以及路由器本身必须正确接地。

## 供电 {#powering}

设备支持以下供电方式：

- 通过 J1 以太网端口接入无源 11-28 V DC ⎓ PoE。长线缆会产生功率损耗，因此需要更高电压；建议至少使用 18 V。
- 通过电源插孔直接输入 DC ⎓ 11-28 V。
所有接口满载时的最大总功耗为 24 W。每张扩展卡的最大供电为 3 A。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE 端口。
- 将以太网线从 LAN 连接到 PoE 适配器的 LAN 端口，注意数据流和电流方向的箭头。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 启动过程 {#booting-process}

RouterOS 是所有 RouterBOARD 路由器的操作系统。请参阅文档：https://mt.lv/help 除以太网端口上的 IP 地址外，该设备未进行其他预配置。其他配置需按照上述链接文档中的手册进行应用。
如需从网络启动设备（例如使用 MikroTik Netinstall），请在启动时按住设备的复位按钮，直到 LED 灯熄灭，设备将开始查找 Netinstall 服务器。
如果无法建立 IP 连接，也可以使用 WinBox 实用程序通过设备的 MAC 地址进行连接。详情请参阅文档。

## 扩展槽和端口 {#extension-slots-and-ports}

- 三个千兆以太网端口（支持 Auto MDI/X，因此可使用直通线或交叉线连接其他网络设备）。J1（最左侧第一个）以太网端口支持从无源 PoE 注入器接受 11-30 V DC 供电。
- 两个 miniPCIe 插槽，可用于 802.11 无线网卡或 3G/LTE 调制解调器。Mini-SIM 2FF 插槽供 miniPCIe 3G/LTE 调制解调器使用，未安装调制解调器时不具备功能。
- 一个 M.2（M key）插槽，用于 PCIe SSD 磁盘。安装孔适用于 2242 尺寸的卡；其他尺寸建议使用延长器。任何 M.2 卡均以 1x PCIe 速度运行。
- 一个 microSD 插槽，用于存储卡。
- 一个 DB9 RS232 串口，用于串口控制台访问。配置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | RBM33G |
| **Architecture** | MMIPS |
| **CPU** | MT7621A, 2 core, 880 MHz |
| **RAM** | 256 MB |
| **Storage** | 16 MB, FLASH |
| **Operating System** | RouterOS (license level 4) |
| **10/100/1000 Ethernet ports** | 3 |
| **USB port** | 1 × USB 3.0 type-A |
| **SIM slots** | 2 × Mini SIM |
| **M.2 slots** | 1 |
| **miniPCIe slots** | 2 |
| **Serial console port** | RS232 + GPIO header |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **PoE-in** | Passive PoE, 11-28 V |
| **DC jack input voltage** | 11-28 V |
| **Max power consumption** | 24 W |
| **Max power consumption without attachments** | 5 W |
| **Cooling type** | Passive |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |

有关该产品的更多信息、规格和图片，请访问产品网页：https://mikrotik.com/product/rbm33g

## USB jumper

位于 USB 3.0 端口旁边。装上跳线后，将启用 USB 3.0 端口。取下跳线可将 USB 2.0 线路切换至 J10（中间）miniPCIe 插槽（USB 3.0 线路仍保持启用并连接至 USB 端口）。如果需要在设备中使用两个蜂窝调制解调器，则必须取下跳线。通常，可将 LTE 调制解调器安装在 J8（左侧）插槽，并将 802.11 无线网卡安装在 J10 插槽中。在这种情况下，可以保留跳线，因为大多数无线网卡使用 PCI express 接口。取下跳线后，可在中间的 J10 插槽中使用第二个蜂窝调制解调器，但会禁用 USB 端口的 USB 2.0 功能，而 USB 端口仍可使用 USB 3.0。请参阅下图：

![Block diagram of the RBM33G USB lines: CPU to miniPCIe0 and, through a jumper, to miniPCIe1 and the USB Type A connector](/img/7de67a6d3dcc15ef.webp)

## 启动配置跳线 {#boot-configuration-jumpers}

用于 MikroTik RouterOS 启动的默认跳线配置：

![RBM33G board with a red arrow at the default boot jumper position and a jumper layout diagram](/img/1bd58303e71cd179.webp)

## MiniPCIe 和 SIM 卡槽的使用 {#minipcie-sim-slot-usage}

安装 miniPCIe 模块应由具备资质的人员完成，操作电气设备时请遵守安全注意事项：

- 拆封和操作电气组件时，请使用接地腕带，以避免静电放电（ESD）损坏。
- 将 PCB 板放在防静电垫上。
- 找到 PCB 上的 miniPCIe 插槽，并卸下两颗出厂时安装的螺丝。
- 将卡安装到 miniPCIe 插槽中。
- 使用先前卸下的两颗螺丝将卡固定到位。
- 将灰色 uFL 连接器连接到调制解调器的 MAIN 天线接口，将黑色线缆连接到辅助（或 AUX）接口。
将移动运营商提供的 SIM 卡插入 SIM 插槽。每个 miniPCIe 插槽对应位于其下方的 SIM 插槽。SIM 插槽无法在 RouterOS 中切换。

## GPIO pinout

M33 的引脚定义如下：

![RBM33G board photo next to the GPIO pinout table](/img/5ec065a7d1c7b3ec.webp)

所有输出引脚均为漏极开路。

数字输入电压为 0 至 3.63 V（最大值）。

要在引脚上获得逻辑“0”，电压应在 0 到 1.4 V 之间。

要在引脚上获得逻辑“1”，电压应在 1.41 到 3.63 V 之间。

默认情况下，引脚 12、13、15、16 配置用于第二个 `serial1` 端口：

```ros
/system/routerboard/settings/set gpio-function=serial1
```

可以在 `/iot/gpio/digital` 菜单中使用以下命令将其重新分配给 GPIO 使用：

```ros
/system/routerboard/settings/set gpio-function=""
/system/reboot
```

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 开机时按住此按钮，直到 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式（总计 10 秒）。
- 继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统都将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- K-25 set.

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 单击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导您完成所有基本配置。
- 高级菜单可用于完整配置所有必要设置。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所接电路不同的插座上。
- 向经销商或有经验的无线电/电视技术人员咨询。
FCC 警告：任何未经合规责任方明确批准的更改或修改，都可能导致用户失去操作本设备的权限。
本设备符合 FCC 规则第 15 部分的规定。其运行需满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受收到的任何干扰，包括可能导致意外运行的干扰。
注意：本设备已使用屏蔽线缆连接外围设备进行测试。为确保合规，必须使用屏蔽线缆连接本设备。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。其运行需满足以下两个条件：(1) 本设备不得造成干扰；(2) 本设备必须接受任何干扰，包括可能导致设备意外运行的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的相关 CNR 要求。其使用须满足以下两个条件：(1) 设备不得产生干扰；(2) 用户必须接受设备所承受的任何无线电干扰，即使该干扰可能影响设备的正常运行。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products
