---
title: "RB2011iLS-IN"
slug: /rb2011ils-in
source: https://manual.mikrotik.com/hardware/rb2011ils-in
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/rb2011ils-in-72843abd687e1e79b3680b3d58e04626.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![RB2011iLS-IN](/img/5321b7f102d95a00.webp)

## [RB2011iLS-IN](https://mikrotik.com/product/RB2011iLS-IN)

RB2011iLS-IN 是一款室内有线路由器，配备五个千兆以太网端口、五个百兆以太网端口、一个 SFP 笼以及 Ether10 上的 PoE-out。完整规格和产品手册请参阅 [RB2011iLS-IN 产品页面](https://mikrotik.com/product/RB2011iLS-IN)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，请了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备仅供室内使用，可放置在平坦表面上或安装在墙壁上。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能危及人员安全并损坏系统。
- 本产品仅供室内安装。请使本产品远离水、火、潮湿环境或高温环境。
- 仅使用制造商认可的电源和附件，这些电源和附件可在本产品的原包装中找到。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或造成损坏。请谨慎使用本产品，风险自负！
- 设备出现故障时，请断开其电源。最快的方法是拔下电源插座中的电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员进行安装。

## 快速入门 {#quickstart}

- 将 Internet 网线连接到端口 1，将本地网络计算机连接到端口 2-10；
- 选择供电方式，请参阅 [Powering](./hardware/rb2011ils-in/#powering)；
- 将设备连接到电源；
- 配置网卡设置，使用 DHCP 自动获取 IP 地址；
- 应使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡以查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

设备支持从电源插孔或 LAN1 以太网端口供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）接受 8-30 V DC（过压保护于 30 V 启动）。
- Eth1 端口接受来自非标准（被动式）Power over Ethernet 注入器的 8-30 V DC 输入（在板级上；长线缆需更高电压以补偿功率损耗）。该板不支持符合 IEEE802.3af 标准的 48 V 电源注入器。

最大功耗为 6 W，接配件时为 18 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE 端口；
- 将来自局域网的以太网线连接到 PoE 适配器的 LAN 端口，注意数据与电源流向的箭头；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 电源输出 {#power-output}

Ether10 上的 PoE-out 输出电压比输入电压低约 2 V，最大支持 0.58 A，因此随附的 24 V 电源将在 Ether10 PoE 端口上提供 22 V、0.58 A 的输出。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外还包含许多配置选项。建议先参阅 [RouterOS 文档](https://mt.lv/help) 以熟悉各项功能。如果无法建立 IP 连接，可以使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下禁止从 Internet 端口进行任何访问）。为便于恢复，可以从网络引导设备，请参阅 [Reset 按钮](./hardware/rb2011ils-in/#reset-button)。

## 安装 {#mounting}

该设备设计用于室内，放置在平坦表面上，所有需要的线缆连接至设备前部。
或者，可将设备安装在墙上，安装套件可单独获取，详情请访问产品页面：https://mikrotik.com/product/RBWMK
接地螺丝位于设备机壳背面，请相应连接以实现有效接地。

![Note](/img/89a51fc3d8a42270.webp)

安装在墙上时，请确保线缆馈线朝下。
该设备的 IP 防护等级为 IPX0。请使用 Cat6 屏蔽线缆。

## 扩展槽和端口 {#extension-slots-and-ports}

- 五个 10/100/1000 (Gigabit) 以太网端口（Auto MDI/X）
- 五个 10/100 (Fast) 以太网端口（Auto MDI/X）
- Ether10 支持 500 mA 输出功率，比输入电压低约 2 V。Power-out 支持自动检测，以保护非 PoE 设备。
- 1G SFP 端口。

请参阅 [MikroTik SFP 模块兼容性表](./docs/wired-connections/mikrotik-wired-interface-compatibility/)。

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为常亮绿色时松开按钮，以清除所有配置并桥接所有接口。
- 在 LED 熄灭后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。

无论使用上述哪种选项，如果在设备通电前按住按钮，系统将加载备份 RouterBOOT 加载器。这适用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RB2011iLS-IN

![Included parts: 24V 1.2A power adapter](/img/8e47d5b633759710.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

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
