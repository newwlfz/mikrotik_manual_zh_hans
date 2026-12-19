---
title: "RB1100-series"
slug: /rb1100-series
source: https://manual.mikrotik.com/hardware/rb1100-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/rb1100-series-95b337d8967f96ee048bb44c67fe375b.pdf" target="_blank" rel="noopener">PDF 文件</a>。

:::info[本文涵盖]

- **[RB1100AHx4](https://mikrotik.com/product/rb1100ahx4)**
- **[RB1100AHx4 Dude Edition](https://mikrotik.com/product/RB1100Dx4)**
:::

![RB1100AHx4 front panel with Ethernet ports](/img/4053195db135534a.jpg) ![RB1100 series 1U rack unit with a row of Ethernet ports](/img/efb7383277cd62f2.webp)

RB1100 是一款可机架安装的以太网路由器，配备 13 个千兆以太网端口。其中两个端口提供旁路功能。[RB1100AHx4](https://mikrotik.com/product/rb1100ahx4) 和 [RB1100AHx4 Dude Edition](https://mikrotik.com/product/RB1100Dx4) 均采用此平台。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解与电路相关的危险，并熟悉预防事故的标准做法。
- 本产品的最终处置应遵守所有国家法律和法规。
- 设备安装必须符合当地和国家的电气规范。
- 本产品仅供室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证不当使用本设备不会导致事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守所在国家和地区的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 ISP 线缆连接到 Ethernet1 端口，并将本地网络计算机连接到其他端口；
- 将设备连接到电源；
- 将网卡配置为 `192.168.88.0/24` 网络中的地址，因为设备默认未启用 DHCP Server；
- 应使用 Web 浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方法以确保可访问性；**
- 在 Web 浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（或者对于某些型号，请查看贴纸上的用户名和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

设备可通过机箱背面的双路/故障转移 IEC 电源接口供电。可单独使用其中任一接口，也可同时使用两个接口以实现故障转移。设备还支持在以太网端口 13 上接入 12-57V 无源 PoE 或 802.3af/at PoE。设备还配有接线端子，可用于 Telecom -48V DC 供电或 24-57 V 范围内的其他任意 DC 供电。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还包含许多配置选项。建议先查阅 [RouterOS 文档](https://mt.lv/help)，以熟悉相关功能。如果无法建立 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。为便于恢复，可以从网络启动设备，请参阅 [Reset 按钮](./hardware/rb1100-series/#reset-button)。

## 启动过程 {#booting-process}

首先启动 RouterBOOT 加载器。它会在板载 RS232C 异步串口上显示启动信息。该串口默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。

随后加载 RouterOS 系统。两声蜂鸣提示音也会表明这一点。

可通过 SSH、**WinBox** 或 Web 界面连接设备：将计算机插入 Ether1 端口，并使用用户名“**admin**”和无密码连接到 `192.168.88.1`（部分型号请查看贴纸上的用户名和无线密码）。设备默认未启用 DHCP Server，应将该 PC 配置为使用此网络中的地址。

有关连接设备的更多信息：https://mt.lv/help

## 扩展槽和端口 {#extension-slots-and-ports}

- 13x 千兆以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X），因此可使用直通或交叉线缆连接其他网络设备。ETH13 端口接受 PoE 供电，并可用于从网络引导设备，以便使用 Netinstall 实用工具重新安装（请参阅文档）
- DB9 RS232C 异步串行端口
- microSD 插槽
- 2x M.2 插槽，可接受 2280 外形规格的 SATA 类型 M.2 SSD 磁盘（仅 Dx4 型号）
- 2x 2.5 英寸 SATA 接口，可接受标准 2.5" SATA HDD 磁盘（仅 Dx4 型号）

推荐使用无容量限制的 SATA3 M.2 2242mm/2260mm/2280mm B+M key SSD 磁盘。

## Reset 按钮 {#reset-button}

`reset` 按钮具有以下功能：

- 在启动过程中按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器。

bypass 开关允许将端口 11 和 12 绑定为旁路模式，这意味着如果设备断电，这些端口将连接在一起，从而允许数据从一个端口传输到另一个端口，就像设备不存在一样。

无论使用上述哪个选项，如果在设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载程序。这对于 RouterBOOT 调试和恢复很有用。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | RB1100x4 (RB1100AHx4), RB1100Dx4 (RB1100AHx4 Dude Edition) |
| **Architecture** | ARM 32bit |
| **CPU** | AL21400, 4 cores, 1.4 GHz |
| **Switch chip model** | RTL8367 |
| **Operating system** | RouterOS, license 6 |
| **RAM** | 1 GB |
| **Storage** | 128 MB, NAND |
| **Extended storage** | 60 GB M.2 SSD included (Dude Edition) |
| **MTBF** | Approximately 200,000 hours at 25 °C |
| **10/100/1000 Ethernet ports** | 13 |
| **Memory card** | microSD |
| **Number of AC inputs** | 2 |
| **Number of DC inputs** | 2 (PoE-in, 2-pin terminal) |
| **2-pin terminal input voltage** | -48 V, 12-57 V |
| **PoE-in** | 802.3af/at |
| **PoE-in input voltage** | 20-57 V |
| **Max power consumption** | 20 W (RB1100AHx4), 33 W (Dude Edition) |
| **Max power consumption without attachments** | 25 W (Dude Edition) |
| **Cooling type** | Passive |
| **Dimensions** | 443 × 148 × 44 mm |
| **Operating temperature** | -40 °C to +70 °C |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/rb1100ahx4

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

![Electric shock hazard warning symbol](/img/9451b2eb2e7bf01c.webp)

## 安全须知 {#safety-notice}

触电危险。本设备仅限经过培训的人员进行维修。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：未经合规责任方明确批准的任何更改或修改，均可能使用户失去操作本设备的权限。
本设备符合 FCC 规则第 15 部分。操作须满足以下两个条件：（1）本设备不得产生有害干扰；（2）本设备必须接受收到的任何干扰，包括可能导致非预期操作的干扰。
注意：本设备已使用连接外设的屏蔽电缆进行测试。为确保合规，必须将屏蔽电缆与本设备配合使用。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。其运行需满足以下两个条件：(1) 本设备不得造成干扰；(2) 本设备必须接受任何干扰，包括可能导致设备意外运行的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的相关 CNR 要求。其使用须满足以下两个条件：(1) 设备不得产生干扰；(2) 用户必须接受设备所承受的任何无线电干扰，即使该干扰可能影响设备的正常运行。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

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

- 本设备或装置可能不会造成有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products
