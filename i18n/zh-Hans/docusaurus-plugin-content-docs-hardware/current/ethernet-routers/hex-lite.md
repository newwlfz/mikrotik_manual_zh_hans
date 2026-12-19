---
title: "hEX lite"
slug: /hex-lite
source: https://manual.mikrotik.com/hardware/hex-lite
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/hex-lite-0de03d28029f185dcf59c4d1c977ae94.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hEX lite](/img/82be4fc253534ed3.jpg)

## [hEX lite](https://mikrotik.com/product/RB750r2) (RB750r2)

5x 以太网，小型塑料外壳，850MHz CPU，64MB RAM，最实惠的 MPLS 路由器，RouterOS L4。完整规格和宣传册请参见 [hEX lite 产品页面](https://mikrotik.com/product/RB750r2)。

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解电气电路的相关危险，并熟悉防止事故的常规做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备仅供室内使用，可放置在平整表面上或安装在墙上。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的步骤可能导致人员危险和设备损坏。
- 请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 将系统连接到电源之前，请阅读安装说明。
- 因设备使用不当，无法保证不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及 Dynamic Frequency Selection (DFS) 要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 请选择供电方案，可能的方式请参阅 [Powering](./hardware/hex-lite/#powering) 部分；
- 将 Internet 网线连接到端口 1（标记为“Internet”），将本地网络计算机连接到端口 2-5；
- 如果不使用 PoE，请连接直流电源插孔以启动设备；
- 设备将启动，短促提示音后网络即可连接；
- 将计算机的 IP 配置设为自动（DHCP）；
- 配置应通过 Web 浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 完成。**多种配置方式可用，以确保可访问性；**
- 在 Web 浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（某些型号请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内，可放置于平坦表面或安装在墙上，安装孔位如下图所示，包装中不含螺丝。4x25 mm 规格的螺丝可很好地适配，根据墙体结构，如有需要可使用 6x30 mm 的膨胀管和 6 mm 钻头。

![Underside of the hEX lite with two wall mounting slots marked by lines](/img/e8c99734ffbc0e6b.webp)

安装在墙上时，确保线缆引出方向朝下。使用 Cat5/6 网线。本设备的防护等级为 IPX0。

## 供电 {#powering}

该主板可通过电源插孔或第一个以太网端口（Passive PoE）供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）支持 6-30 V DC；
- 第一个以太网端口支持被动式以太网供电（Passive PoE），支持 6-30 V DC。
该设备正常工作时的功耗为 2 W。

## 配置 {#configuration}

登录后，建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家/地区，以符合当地法规。

RouterOS 除本文档所述内容外，还包含许多配置选项。建议从 [RouterOS 文档](https://mt.lv/help) 开始，以熟悉各种功能。如果无法建立 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。如需恢复，可通过网络启动设备，请参阅 [Reset 按钮](./hardware/hex-lite/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

五个独立的以太网端口，支持自动交叉/直连网线纠正（Auto MDI/X），因此可使用直连网线或交叉网线连接其他网络设备。以太网端口可通过无源 PoE 注入器接受 6-30 V DC 供电，建议使用 12 V 或更高电压以补偿线缆上的损耗。

## Reset 按钮 {#reset-button}

RouterBOOT reset 按钮具有以下功能。按下按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为绿色常亮时松开按钮，以清除所有配置并将所有接口加入网桥。
- 在 LED 熄灭后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。

无论使用上述哪个选项，只要在设备接通电源之前按下按钮，系统就会加载备份的 RouterBOOT loader。适用于 RouterBOOT 调试和恢复。

## 规格 {#specifications}

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RB750r2

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备产生、使用并可辐射射频能量，如未按说明书安装和使用，可能对无线电通信造成有害干扰。在居住区使用本设备很可能造成有害干扰，在此情况下，用户需自行承担费用纠正干扰。

FCC 警告：未经合规责任方明确批准的任何变更或改装，都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

## Innovation, Science and Economic Development Canada

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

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
