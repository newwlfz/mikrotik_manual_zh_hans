---
title: "RB4011iGS+RM"
slug: /rb4011igs-plus-rm
source: https://manual.mikrotik.com/hardware/rb4011igs-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:35:10.587Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/rb4011igs-plus-rm-dc6d54426d19387266a22ea717f6244e.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![RB4011iGS+RM](/img/ed0c534e70eccc5f.jpg)

## [RB4011iGS+RM](https://mikrotik.com/product/rb4011igs_rm)

设备已预配置基本设置，只需插入 ISP 网线即可开始使用互联网。请设置密码以保护设备安全。完整规格和宣传手册请参阅 [RB4011iGS+RM 产品页面](https://mikrotik.com/product/rb4011igs_rm)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架安装。开始安装前请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件，这些可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家和地区的法规，包括在合法频率信道内运行、输出功率、线缆要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 Internet 网线连接到第一个端口，将本地网络计算机连接到其他端口；
- 选择供电方式，详情请参阅 [Powering](./hardware/rb4011igs-plus-rm/#powering)；
- 将设备连接到电源；
- 配置网卡设置，使用 DHCP 自动获取 IP 地址；
- 应通过网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 手动更新设备时，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

最大负载下的功耗可达 33 W。设备可通过电源插孔或第一个以太网端口供电：

- 直入式电源插孔（外径 5.5 mm、内径 2.1 mm，母头，正极插针）支持 12-57 V DC。
- 第一个以太网端口支持 Power over Ethernet 18-57 V DC。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备上的以太网线连接到 PoE 适配器的 PoE 端口；
- 将以太网线从 LAN 连接到 PoE 适配器的 LAN 端口，注意数据和电力流向的箭头；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还包含许多配置选项。建议先参阅 [RouterOS 文档](https://mt.lv/help)，熟悉各项功能。如果没有可用的 IP 连接，可以使用 **WinBox** 工具（https://mt.lv/winbox），从 LAN 一侧连接到设备的 MAC 地址（默认情况下禁止从 Internet 端口进行任何访问）。如需恢复，可以从网络引导设备，请参阅 [Reset 按钮](./hardware/rb4011igs-plus-rm/#reset-button)。

## 安装 {#mounting}

本设备设计用于室内使用，可使用随附的机架挂耳安装在机架式机箱中，也可放置在桌面上。如果希望将设备放置在平面上，请在路由器底部贴上橡胶脚垫；如果指定用于机架式机箱，请使用十字螺丝刀将机架挂耳安装到设备两侧：

![Pair of rack ears for the RB4011](/img/eb1f9b6b39ade041.webp)

- 将机架挂耳安装到设备两侧，拧紧四颗螺丝将其固定到位；
- 将设备放入机架式机箱并对准孔位，使设备顺利就位；
- 拧紧螺丝将其固定到位。

该设备不具备防水污染保护。请将其安装在干燥且通风的环境中。使用 Cat6 线缆。
*该设备的安装和配置应由具备资质的人员完成。*

工作湿度可为 5% 至 95%，无冷凝。

## 扩展槽和端口 {#extension-slots-and-ports}

- 以太网端口分为两组，每组五个，每组通过一个交换芯片连接。端口可单独配置，并支持自动交叉/直通线缆纠正（Auto MDI/X），因此可使用直通线或交叉线连接到其他网络设备。
- SFP+ 端口接受 SFP 和 SFP+ 模块。请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。
- RJ45 控制台端口用于串行控制台访问，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无校验。

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，可将 RouterOS 配置重置为默认值。
- 当 LED 变为常亮绿色时松开按钮，可清除所有配置并将所有接口加入网桥。
- 当 LED 熄灭（约 20 秒）后松开按钮，设备将搜索 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。

无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 引导加载程序。可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- EU/US 开关电源 DC ⎓ 24 V 1.5 A 36 W 87.4% VI 150 cm RA DC 插头。
- K-60 紧固套件。DIN965，M3x6。
- 安装套件 4011 rm 支架。

支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## 规格 {#specifications}

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/rb4011igs_rm

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照使用说明书安装和使用，可能对无线电通信造成有害干扰。在居民区使用本设备很可能造成有害干扰，此时用户须自行承担费用来纠正该干扰。

FCC 警告：未经合规责任方明确批准的任何变更或改装，都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

## Innovation, Science and Economic Development Canada

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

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
