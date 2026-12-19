---
title: "PowerBox"
slug: /powerbox
source: https://manual.mikrotik.com/hardware/powerbox
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/powerbox-482000eb90347bc76c3c2f41f1130514.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![PowerBox](/img/cb28f515f533d0a4.webp)

## [PowerBox](https://mikrotik.com/product/RB750P-PBr2) (RB750P-PBr2)

PowerBox 是一款具有五个以太网端口的室外设备。包装内含 IEC 电源线、钢制卡箍、PoE 供电器、24 V 电源适配器和 DIN 安装支架。完整规格和手册请参阅 [PowerBox 产品页面](https://mikrotik.com/product/RB750P-PBr2)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备安装必须符合当地和国家电气规范。
- 本产品用于安装在室外立杆上。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源前，请阅读安装说明。
- 因设备使用不当，无法保证不会发生事故或损坏。请小心使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守所在国家的当地法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 WAN 线缆连接到端口 1，其他设备连接到端口 2-5；
- 将设备连接到电源；
- 配置网卡，使其通过 DHCP 自动获取 IP 地址；
- 使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**为确保可访问性，提供多种配置方法；**
- 打开网页浏览器，访问 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox**，选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

可以使用随附的 DIN 导轨支架和螺钉将设备安装到 DIN 导轨上。由于设备配有防风雨的室外外壳，因此可以使用随附的钢制卡箍将其安装在立杆上。

![PowerBox mounted on a pole with a steel clamp](/img/acc7dbfd27d05576.webp)

请确保安装设备时以太网端口朝下。

## 供电 {#powering}

该板可通过电源插孔或第一个以太网端口（Passive PoE）接受供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）接受 8-30 V DC，
- 第一个以太网端口支持无源 Power over Ethernet，接受 8-30 V DC。

该设备的功耗为 2 W。

## 电源输出 {#power-output}

该设备可通过其以太网端口为外部设备提供 PoE 供电。这样无需额外的 PoE 注入器即可为其他设备供电，十分方便。该功能通过设备型号名称中的字母 “P” 表示。输出电压与输入电压相同，且需要在 RouterOS 软件中对特定端口启用该功能。该功能默认禁用。在此模式下，每个以太网端口的最大输出功率为 1 A（所有端口合计 2 A）。在 RouterOS 中启用 Power Output 后，以太网 LED 指示灯也会亮红灯。红灯表示该端口当前正在提供 PoE 供电，绿灯表示以太网已建立链路，两者同时亮起表示以太网已连接且正在输出供电。

## 配置 {#configuration}

RouterOS 除本文档所述内容外，还提供许多配置选项。建议先参阅 [RouterOS 文档](https://mt.lv/help)，熟悉各项功能。如果没有可用的 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。为便于恢复，可以从网络引导设备，详情请参阅[复位按钮](./hardware/powerbox/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

五个独立的以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X），因此可使用直通或交叉线缆连接其他网络设备。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动时按住此按钮，直到 LED 灯开始闪烁，然后松开按钮即可重置 RouterOS 配置。
- 或者继续按住按钮 5 秒以上，直到 LED 熄灭，然后松开按钮，使 RouterBOARD 查找 Netinstall 服务器。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份的 RouterBOOT 加载程序。这对于 RouterBOOT 调试和恢复很有用。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- IEC 电源线。
- 钢制卡箍。
- PoE 注入器。
- 24 V 电源适配器。
- DIN 安装。

## 规格 {#specifications}

如需了解有关此产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RB750P-PBr2

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

![Included parts: IEC cord, metal ring, PoE injector, 24V 2.5A power adapter and DIN mount K-27](/img/c7c684760aa47212.webp)

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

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
