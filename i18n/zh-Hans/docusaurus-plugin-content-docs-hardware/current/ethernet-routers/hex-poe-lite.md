---
title: "hEX PoE lite"
slug: /hex-poe-lite
source: https://manual.mikrotik.com/hardware/hex-poe-lite
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/hex-poe-lite-a525a9215b01e949faac10f3072e1c89.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hEX PoE lite](/img/b88c127b18e5110e.jpg)

## [hEX PoE lite](https://mikrotik.com/product/RB750UPr2) (RB750UPr2)

hEX PoE lite 是一款具有五个以太网端口的路由器。它有一个 USB 2.0 端口，并支持向端口 2-5 输出 PoE 供电（每端口最大 500 mA）。完整规格和宣传手册请参阅 [hEX PoE lite 产品页面](https://mikrotik.com/product/RB750UPr2)。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品仅供室内安装。请将本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准的电源和配件，这些可在本产品的原始包装中找到。
- 在将系统连接至电源之前，请阅读安装说明。
- 因设备使用不当导致的事故或损坏无法保证不会发生。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开电源。最快的方法是从电源插座上拔下电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择 (DFS) 要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 WAN 电缆连接到端口 1，将 LAN 计算机连接到端口 2-5；
- 将设备连接到电源；
- 将 LAN 计算机的 IP 配置设置为自动（DHCP）；
- 使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**为确保可访问性，提供多种配置方法；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡以查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，然后在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

该板卡可通过电源插孔或第一个以太网端口（无源 PoE）供电：

- 直流电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）支持 8-28 V DC；
- 第一个以太网端口支持无源 PoE，电压 8-28 V DC。

该设备的正常功耗为 2.4 W，最大负载下为 3.6 W。

## 电源输出 {#power-output}

该设备可通过其以太网端口向外部设备供电（PoE）。由于无需额外的 PoE 注入器即可为其他设备供电，这一功能十分方便。设备型号名称中的字母 “P” 表示具备该功能。输出电压与输入电压相同，且需要在 RouterOS 软件中对特定端口启用该功能。该功能默认禁用。在此模式下，每个以太网端口的最大输出功率为 500mA。在 RouterOS 中启用 Power Output 后，以太网 LED 指示灯会由绿色变为红色。红色 LED 表示该端口当前正在提供 PoE 供电。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，将 RouterOS 软件更新到最新版本可确保最佳的性能和稳定性。对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。

除本文档所述内容外，RouterOS 还包含许多配置选项。建议先查阅 [RouterOS 文档](https://mt.lv/help)，熟悉各项功能。如果无法建立 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。为便于恢复，可以从网络引导设备，请参阅[复位按钮](./hardware/hex-poe-lite/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 五个独立以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。以太网端口接受来自无源 PoE 注入器的 8-28 V DC 供电，建议使用 12 V 或更高电压，以补偿线缆损耗。
- 一个 USB type A 端口。

## Reset 按钮 {#reset-button}

Reset 按钮有以下三种功能：

- 当绿色 LED 开始闪烁时松开按钮，即可将 RouterOS 配置重置为默认值。
- 当 LED 变为常亮绿色时松开按钮，即可清除所有配置和默认值。
- 当 LED 熄灭后（约 20 秒）松开按钮，即可让设备搜索 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。

无论使用上述哪种方式，只要在给设备通电之前按下按钮，系统都会加载备份 RouterBOOT 引导程序。该功能适用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RB750UPr2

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

本设备符合加拿大工业部免许可 RSS 标准。其运行须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备工作异常的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR 标准。其运行须满足以下两个条件：（1）本设备不得产生干扰；（2）本设备用户必须接受其所受到的任何无线电干扰，即使该干扰可能影响本设备的正常运行。

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

## UKCA Marking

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
