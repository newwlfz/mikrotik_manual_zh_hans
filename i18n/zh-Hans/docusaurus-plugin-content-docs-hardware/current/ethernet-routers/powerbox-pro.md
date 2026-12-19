---
title: "PowerBox Pro"
slug: /powerbox-pro
source: https://manual.mikrotik.com/hardware/powerbox-pro
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/powerbox-pro-f8099e0e5cd4fa2f6db25099bfe81051.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![PowerBox Pro](/img/33cb1622c05d1793.jpg)

## [PowerBox Pro](https://mikrotik.com/product/RB960PGS-PB) (RB960PGS-PB)

PowerBox Pro 是一款室外设备，配备五个千兆以太网端口，端口 2-5 支持 PoE 供电输出（每端口最大 1 A，总输出最大 2 A）。完整规格和宣传册请参阅 [PowerBox Pro 产品页面](https://mikrotik.com/product/RB960PGS-PB)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，应了解电气电路相关的危险，并熟悉防止事故的常规做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家电气规范。
- 本产品用于在室外立杆上安装。开始安装前，请仔细阅读安装说明。使用错误的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商批准的电源和配件，可在本产品的原包装中找到。
- 连接系统电源前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员进行安装。

## 快速入门 {#quickstart}

- 将 WAN 网线连接到端口 1，将其他设备连接到端口 2-5；
- 将设备连接到电源；
- 配置网卡设置，使用 DHCP 自动获取 IP 地址；
- 应使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方法以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，然后在“Downloads”部分查找所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

本设备未连接附件时的功耗为 6 W，最大功耗为 54 W。设备可通过电源插孔或第一个以太网端口（Passive PoE）获取电源：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心针正极插头）接受 12-57 V DC。
- ether1 端口接受 12-57 V DC 的 Passive PoE 输入。

## 安装 {#mounting}

可以使用随附的 DIN 导轨支架和螺丝将设备固定到 DIN 导轨上。设备配有三防户外外壳，因此可使用随附的两条扎带或钢制卡箍将其安装在杆上。接地线需连接到设备背面的专用螺丝上。

![PowerBox Pro mounted on a pole with Ethernet ports facing down](/img/6e287d9e7e2efacf.webp)

请确保安装设备时以太网端口朝下。

## 配置 {#configuration}

RouterOS 除本文档所述内容外还包含许多配置选项。建议先查阅 [RouterOS 文档](https://mt.lv/help)，以熟悉可用功能。如果无法建立 IP 连接，可从 LAN 侧使用 **WinBox** 工具（https://mt.lv/winbox）连接到设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被阻止）。出于恢复目的，可以从网络启动设备，详情请参阅 [Reset 按钮](./hardware/powerbox-pro/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 五个 10/100/1000 Gigabit Ethernet 端口。
- 一个 SFP 端口。

## 电源输出 {#power-output}

该设备支持无源或标准 802.3at/af PoE 输入/输出。以太网端口 2-5 可为其他支持 PoE 的设备供电，供电电压与施加到本机的电压相同。需要操心的电源适配器和线缆更少！如果输入电压为 48-57 V，则可为兼容 af/at 模式 B（4,5+）（7,8-）的设备供电。使用 12-30 V 输入电压时，每个端口的最大输出功率为 1 A，总输出功率为 2 A。使用 31-57 V 输入电压时，每个端口的功率限制为 450 mA。在 RouterOS 中启用 Power Output 后，以太网 LED 会增加红色（绿色表示已建立以太网链路，红色表示已供电但无链路，红色和绿色同时亮起表示既有链路又已供电）。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 开始闪烁，然后松开按钮即可重置 RouterOS 配置。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开按钮，使 RouterBOARD 查找 Netinstall 服务器。

无论使用上述哪种选项，如果在设备通电前按下按钮，系统都会加载备份 RouterBOOT loader。这对于 RouterBOOT 调试和恢复很有用。

## 规格 {#specifications}

- CPU 标称频率：800 MHz。
- RAM 容量：128 MB。
- 存储：16 MB。
- 10/100/1000 以太网端口：5。
- SFP 端口：1。
- 交换芯片型号：QCA8337。
- 尺寸：125 x 52 x 225 mm。
- 工作温度：-40°C 至 +70°C（测试值）。

有关该产品的更多信息、规格和图片，请访问产品网页：https://mikrotik.com/product/RB960PGS-PB

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

![Included parts: 24V 2.5A power adapter, DIN mount K-27, IEC cord, Gigabit PoE injector and two metal rings](/img/1891b912b88a23b9.webp)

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
