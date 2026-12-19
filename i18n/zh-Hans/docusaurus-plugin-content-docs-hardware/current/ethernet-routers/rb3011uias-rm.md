---
title: "RB3011UiAS-RM"
slug: /rb3011uias-rm
source: https://manual.mikrotik.com/hardware/rb3011uias-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:35:10.587Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/rb3011uias-rm-3552713c3adc44e39488b4b929de7427.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![RB3011UiAS-RM](/img/47e62aa56e12a2f1.webp)

## [RB3011UiAS-RM](https://mikrotik.com/product/RB3011UiAS-RM)

RB3011UiAS-RM 是一款机架式有线路由器，配备 10 个千兆以太网端口、1 个 SFP 插槽、USB 3.0、LCD 面板，并在 Ether10 上支持 PoE-out。完整规格和宣传册请参阅 [RB3011UiAS-RM 产品页面](https://mikrotik.com/product/RB3011UiAS-RM)。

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

- 将互联网网线连接到端口 1，将本地网络计算机连接到端口 2-10；
- 选择供电方案，请参阅 [供电](./hardware/rb3011uias-rm/#powering)；
- 将设备连接到电源；
- 配置网卡设置，使用 DHCP 自动获取 IP 地址；
- 可在网页浏览器中使用 **WebFig** 或使用 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保设备可访问；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡以查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，无密码（部分型号请查看标签上的用户名和无线密码）；
- 要手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

设备可通过电源插孔或 LAN1 以太网端口供电：

- 直输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心针为正极）接受 10-30 V DC ⎓（过压保护在 30 V 时启动）。
- Eth1 端口接受来自非标准（被动式）Power over Ethernet 供电器的 10-30 V DC ⎓ 输入（在板端测量；长线缆需更高电压以补偿功率损耗）。该板不支持符合 IEEE802.3af 的 48 V 供电器。

最大负载下的功耗可达 30 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE 端口；
- 将来自 LAN 的以太网线连接到 PoE 适配器的 LAN 端口，注意数据流和供电方向的箭头；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

- 10 个 10/100/1000（千兆）以太网端口（Auto MDI/X）。
- USB 3.0 type A。
- LCD 面板。
- 用于 SFP 模块的 SFP 端口。
- Ether10 端口支持带自动检测的 PoE 输出，因此可连接非 PoE 设备而不会造成损坏。Ether10 上的 PoE-out 输出电压比输入电压低约 2 V，最大支持 0.7 A，因此随附的 24 V PSU 会在 Ether10 PoE 端口上以 0.7 A 提供 22 V。

## 安装 {#mounting}

![Rackmount ear attached to the side of the device with four screws](/img/27bf22aa32ecbced.webp)

该设备专为室内使用而设计，可使用随附的机架安装件安装在机架式机柜中，也可放置在桌面上。如果希望放置在平坦表面上，请在路由器底部粘贴橡胶脚垫；如果指定用于机架式机柜，请使用十字螺丝刀在设备两侧安装机架耳：

- 将机架耳安装到设备两侧并拧紧四颗螺钉以固定到位，如右图所示；
- 将设备放入机架式机柜，对准孔位，使设备顺利装入；
- 拧紧螺钉将其固定到位。

本设备的 IP 等级为 IPX0。该设备不具备防水的保护能力。请将其安装在干燥且通风的环境中。
使用 Cat5/6 线缆。
*本设备的安装和配置应由具备资质的人员完成。*

工作湿度范围为 5% 至 95%，无冷凝。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还包含许多配置选项。建议先参阅 [RouterOS 文档](https://mt.lv/help)，以熟悉各项功能。如果无法建立 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻断）。如需恢复，可从网络引导设备，详情请参阅[复位按钮](./hardware/rb3011uias-rm/#reset-button)。

## Reset 按钮 {#reset-button}

要使用复位按钮，先按住该按钮，然后接通设备电源，期间保持按住。

- 当绿色 LED 开始闪烁时松开按钮，以重置 RouterOS 配置。若要不加载备份引导程序，可以在设备已通电后再开始按住按钮。
- 当 LED 不再闪烁（约 20 秒）后松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。也可以在设备出现在 Netinstall 实用工具设备列表中时松开按钮。

无论使用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 引导程序。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- EU/US 开关电源 DC ⎓ 24 V，1.2 A，28.8 W，86.8%，VI，线缆：220 cm。
- 1U 机架安装支架，黑色。
- 用于 RB2011 机架式机箱 K-19 v3 的紧固件套装。

![Included parts: 24V 1.2A power adapter](/img/2ca97fab837580cb.webp)

请参阅 [MikroTik SFP 模块兼容性表](./docs/wired-connections/mikrotik-wired-interface-compatibility/)。

## 规格 {#specifications}

有关此产品的详细信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RB3011UiAS-RM

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的间距。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电／电视技术人员以寻求帮助。

FCC 警告：未经合规责任方明确批准的任何更改或修改，均可能使用户失去操作本设备的权限。
本设备符合 FCC 规则第 15 部分。操作须满足以下两个条件：（1）本设备不得产生有害干扰；（2）本设备必须接受收到的任何干扰，包括可能导致非预期操作的干扰。
注意：本设备已使用连接外设的屏蔽电缆进行测试。为确保合规，必须将屏蔽电缆与本设备配合使用。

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

- 本设备或装置可能不会造成有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products
