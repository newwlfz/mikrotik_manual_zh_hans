---
title: "CRS112-8G-4S-IN"
slug: /crs112-8g-4s-in
source: https://manual.mikrotik.com/hardware/crs112-8g-4s-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:26:40.876Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS112-8G-4S-IN](/img/4a31c677eec08155.webp)

## [CRS112-8G-4S-IN](https://mikrotik.com/product/CRS112-8G-4S-IN)

该设备是一台网络交换机，具有 8 个千兆以太网端口和 4 个 SFP 端口。设备已完成配置，所有端口均已交换在一起。本机兼容 1.25G SFP 模块。完整规格和宣传册请参阅 [CRS112-8G-4S-IN 产品页面](https://mikrotik.com/product/CRS112-8G-4S-IN)。

## 安全警告 {#safety-warnings}

- 操作任何设备之前，应了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于安装在机架中。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请将本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，可在本产品的原包装中找到这些信息。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的做法是从电源插座中拔出电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

默认情况下，所有接口都处于交换状态，网桥接口的 IP 为 `192.168.88.1/24`。

- 将设备放置在平整的表面上；
- 将 PC 连接到任意以太网端口；
- 将电源适配器连接到 DC 插孔；
- 将 PC 的 IP 地址设置为 `192.168.88.2/24`；
- 应使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方法以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

该板卡可通过直流电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）供电，支持 10-57 V ⎓ DC。Ethernet 端口 1 也支持被动 PoE 供电输入。该设备在最大负载下的功耗最高可达 11 W。可以同时连接两路电源输入，它们将以故障切换模式工作（电压较高的输入将作为主电源）。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

设备已设置为交换机模式，网桥接口的管理 IP 为 192.168.88.1。除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各种功能：https://mt.lv/help。如果无法建立 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）连接到设备的 MAC 地址。
设备配有 RJ45 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无校验。可以使用标准的 RJ45 转 COM 线缆，引脚定义可在文档中查阅（参见上方链接）。
如需恢复，可以将设备启动至重装模式，详情请参阅下一节。

## Reset 按钮 {#reset-button}

`reset` 按钮具有以下功能：

- 在启动时按住此按钮，直到用户 LED 指示灯开始闪烁，然后松开按钮可重置 RouterOS 配置。
- 继续按住按钮 5 秒以上，或直到用户 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器。Netinstall 过程使用第一个以太网端口。

无论使用上述哪种方式，如果在设备接通电源之前按下按钮，系统将加载备份 RouterBOOT 加载器。请在 LED 开始闪烁之前松开按钮，这样只会加载备份 RouterBOOT 而不执行重置。这对于 RouterBOOT 调试和恢复很有用。

## LED indicators

- 当路由器通过 DC 插孔或 PoE 供电时，电源 LED 点亮。
- 用户 LED 可在 RouterOS 中配置。
- 端口 LED 指示各个以太网端口和 SFP 端口活动。

## 安装 {#mounting}

该设备设计用于室内，可使用随附的机架安装件安装在机架式机箱中，也可放置在桌面上。如果预期用途为机架式机箱，请使用十字螺丝刀将机架耳安装到设备两侧：

- 将机架耳安装到设备两侧，拧紧四颗螺丝以固定到位，如下图所示。
![机架耳通过两颗螺丝固定在设备正面](/img/837a6d2bb5f312fe.webp)
- 将设备放入机架式机箱，使其与孔位对齐，以便设备顺利装入。
- 拧紧螺丝以固定到位。

该设备不具备防水保护，请确保将设备放置在干燥且通风的环境中。
建议为我们的设备使用 Cat6 线缆。
本设备的安装和配置应由具备资质的人员完成。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | CRS112-8G-4S-IN |
| **Architecture** | MIPSBE |
| **CPU** | QCA8511, 1 core, 400 MHz |
| **Switch chip model** | QCA8511-AL1C |
| **RAM** | 128 MB |
| **Storage** | 16 MB, Flash |
| **10/100/1000 Ethernet ports** | 8 |
| **SFP ports** | 4 |
| **PoE-in** | Passive PoE, 10-57 V |
| **DC jack input voltage** | 10-57 V |
| **Max power consumption** | 10 W |
| **Dimensions** | 200 × 143 × 44 mm |
| **Operating temperature** | -40 °C to +70 °C |

有关该产品的更多信息、规格和图片，请访问我们的网页： https://mikrotik.com/product/CRS112-8G-4S-IN

## 配件 {#accessories}

![CRS112-8G-4S-IN accessories: 24V 0.8A power adapter, ears and K-48 fastening set](/img/e06749365ce09789.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS。出厂预装的具体版本列在 `/system resource` 中。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请了解将设备妥善运送至所在地区指定处置场所的相关流程。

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

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products
