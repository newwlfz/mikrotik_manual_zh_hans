---
title: "hEX"
slug: /hex
source: https://manual.mikrotik.com/hardware/hex
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/hex-5ce47cc07e4ed55188b488ead943dbb2.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hEX](/img/186198cd3481b9f9.jpg)

## [hEX](https://mikrotik.com/product/RB750Gr3) (RB750Gr3)

5 个千兆以太网口、双核 880MHz CPU、256MB RAM、USB、microSD、RouterOS L4。完整规格和宣传资料请参阅 [hEX 产品页面](https://mikrotik.com/product/RB750Gr3)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应先了解电气电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家和地方法律法规执行。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备仅供室内使用，可放置在平整表面上或安装在墙上。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能造成人员危险和系统损坏。
- 请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因设备使用不当而不会发生任何事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法频率信道、输出功率、布线要求以及动态频率选择（DFS）要求范围内运行。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 选择合适的供电方案，各种可能性请参阅[供电](./hardware/hex/#powering)章节；
- 确保 ISP 允许硬件变更并会自动分配 IP 地址；
- 将 ISP 线缆连接到 Ethernet1 端口；
- 将设备连接到电源；
- 配置网卡设置，使用 DHCP 自动获取 IP 地址；
- 将 PC 连接到除 Ethernet1 以外的任意端口；
- 应使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果该 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备，然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（部分型号的用户名和无线密码请查看设备上的标签）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”章节中找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内，可放置在平整表面上或安装在墙壁上。安装点如下图所示，包装中不含螺丝。尺寸为 4x25 mm 的螺丝可良好适配；根据墙壁结构，如有需要可使用 6x30 mm 的膨胀管和 6 mm 钻头。
安装在墙壁上时，确保线缆入口朝下。使用 Cat6 线缆。本设备的防护等级为 IPX0。

![Underside of the hEX lite with two wall mounting slots marked by lines](/img/e8c99734ffbc0e6b.webp)

## 供电 {#powering}

设备可由电源插孔或第一个以太网端口（Passive PoE）供电：

- 直接输入电源插孔（外径 5.5 mm，内径 2 mm，母头，中心针为正极）支持 8-30 V ⎓DC。
- 第一个以太网端口支持无源 PoE 供电，电压为 8-30 V ⎓DC。建议使用 12 V 或更高电压，以补偿线缆损耗。

该设备在最大负载并连接配件时的功耗为 10 W。未连接配件时为 5 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE 端口；
- 将以太网线从 LAN 连接到 PoE 适配器的 LAN 端口，注意数据和供电方向的箭头；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还包含许多配置选项。建议先阅读 [RouterOS 文档](https://mt.lv/help)，以熟悉各项功能。如果无法建立 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。出于恢复目的，可以从网络启动设备，详情请参阅 [Reset 按钮](./hardware/hex/#reset-button)。

## 扩展槽和端口 {#extension-slots-and-ports}

- 设备具有 5 个独立的以太网端口，支持网线交叉/直连自动纠正（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。
- MicroSD 卡槽。
- USB type-A 插槽。

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为绿色常亮时松开按钮，清除所有配置并桥接所有接口。
- 当 LED 熄灭后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器（通过 网络重新安装 RouterOS 时需要）。

无论使用上述哪个选项，如果在设备接通电源之前按住按钮，系统将加载备份 RouterBOOT 加载程序。适用于 RouterBOOT 调试和恢复。

## 模式按钮 {#mode-button}

模式按钮的操作可以通过 RouterOS 软件配置，以执行任何用户提供的 RouterOS 脚本。也可以禁用该按钮。模式按钮可在 RouterOS 菜单 `/system routerboard mode-button` 中配置。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- DC ⎓ 欧规/美规开关电源 24 V，0.38 A，9 W，Level VI，线缆：1.5 m。

## 规格 {#specifications}

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/RB750Gr3

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：任何未经合规责任方明确批准的更改或修改都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

## Innovation, Science and Economic Development Canada

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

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

欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products
