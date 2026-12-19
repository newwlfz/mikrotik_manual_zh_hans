---
title: "netPower 15FR"
slug: /netpower-15fr
source: https://manual.mikrotik.com/hardware/netpower-15fr
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:23:26.495Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![netPower 15FR](/img/03a37f2706750d4a.jpg)

## netPower 15FR (CRS318-1Fi-15Fr-2S-OUT)

NetPower 是一款防风雨交换机，可使用来自所连接设备的备份 PoE。完整规格和宣传册请参阅 [netPower 15FR 产品页面](https://mikrotik.com/product/crs318_1fi_15fr_2s_out)。

## 安全警告 {#safety-warnings}

在操作任何设备之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
本产品报废后的最终处置应遵守所有国家法律法规。
设备的安装必须符合当地和国家电气规范。
本产品设计为安装在户外的立杆上。开始安装前，请仔细阅读安装说明。如果未使用正确的硬件和配置，或未遵循正确的操作步骤，可能会对人员造成危险并损坏系统。
仅使用制造商批准且可在本产品原包装中找到的电源和附件。
在将系统连接到电源之前，请阅读安装说明。
无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
如果设备发生故障，请断开其电源。最快的方法是从电源插座中拔出电源插头。
客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 在网页浏览器中使用 WebFig，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 http://192.168.88.1 开始设置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。然后使用 MAC 地址连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看标签上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 扩展槽和端口 {#extension-slots-and-ports}

![Front panel of the netPower 15FR with numbered callouts at the power, Ethernet and SFP+ ports](/img/813863389dee2096.webp)

- 直流电源接口 18 – 57 V。
- 指示设备电源状态的 LED。
- 复位按钮。
- 快速以太网 100Mbit/s，15 个以太网端口，支持 PoE 输入。
- 快速以太网 100Mbit/s，1 个以太网端口，提供 PoE 输出。
- PoE 输出以太网端口的 LED 指示灯。
- 2 个 1G SFP 端口。
- 指示 SFP 端口活动的 LED。
- 指示 SFP 端口速率的 LED。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于：https://mt.lv/help。可以在网页浏览器中使用 WebFig，或使用“WinBox”配置工具（https://mt.lv/winbox）配置设备。**提供多种配置方式，以确保可访问性。**
**要开始设置，请在网页浏览器中打开 http://192.168.88.1。如果 IP 地址不可用，请使用 WinBox，并选择“Neighbors”选项卡以查找设备。然后使用 MAC 地址连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看标签上的用户密码和无线密码）。**
设备配备 RS-232 串口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无校验。为恢复目的，可以从网络重新安装设备，请参阅 Reset 按钮。

Marvell Prestera 交换芯片功能用户手册

该设备支持启动 RouterOS（用于完整的路由和交换功能）或 SwOS（仅用于交换操作）。设备默认启动进入 RouterOS，但可以按如下方式切换到另一操作系统：

- 从 SwOS：进入 System 菜单，然后单击页面底部的 Boot RouterOS 按钮。
- 从 RouterOS：打开 System → RouterBOARD → Settings 并选择 Boot OS。
也可以使用串口控制台菜单选择操作系统并配置其他启动选项。

## 供电 {#powering}

设备可通过以下方式供电：

以太网端口支持无源 PoE 36-57 V DC ⎓。
直连电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）支持 18-57 V DC⎓。
使用随附的 DC 插头连接电源：

![netPower 15FR DC plug with numbered callouts at the screw terminals and the plug barrel](/img/8a9e0f35a932a131.webp)

- DC 插头 2.1x5.5x12 mm 转 2 针螺钉接线端子。
- 将电源线连接到两个引脚，并拧紧螺钉将其固定。
- 将 DC 插头连接到设备。
最大负载下功耗可达 10 W，带附件时为 28 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 电源输出 {#power-output}

设备支持通过一个以琥珀色标记的以太网端口提供被动式 PoE。可以为支持通过以太网供电的 MikroTik 设备供电。PoE 端口输出的功率取决于输入到该设备的电源。

## 底部盖板 {#bottom-lid}

- 底盖由防脱螺钉固定到位，可用手拧松，但不要将螺钉完全拆下。
- 朝箭头方向拉动盖板。
![netPower 15FR 底盖，带有标注锁定螺钉和盖板方向的编号箭头](/img/d760379f396d47bd.webp)
- 提起盖板以露出以太网端口。

## 安装 {#mounting}

设备可通过多种方式安装：立杆、墙壁或天花板。包装中还包含带有详细安装说明的钻孔模板，帮助标记钻孔位置。设备上有八个安装点以提高通用性；固定到立杆上时，可使用扎带或钢制卡箍。

![netFiber 9 back with arrows at the mounting points and an UP marking](/img/de8b99d10b70fea7.webp)

室外安装时，请确保所有线缆开口朝下。建议使用 POE 注入器和 Cat6 屏蔽线缆进行正确接地。**安装点：**

- 设备背面有八个安装点。选择最合适的安装点。
- 中间安装点用于桅杆安装，外壳上有曲线以实现贴合安装。
 建议使用扎带将以太网线缆固定在立杆上，线缆与设备的距离约为 30 cm。安装设备时必须使 UP 箭头朝上。安装基础设施（塔和桅杆）以及路由器本身必须正确接地。设备背面带有接地线固定螺钉。

- 将接地线连接到接地螺钉。
- 将接地线另一端连接到已接地的桅杆。
本设备的安装和配置应由具备资质的人员执行。

**安装到桅杆或立杆上：**

![Device mounted on a pole with a steel clamp, UP arrow marked a and an enlarged strap detail marked b](/img/e33f5b41272d3d15.webp)

- 将随附的钢制卡箍插入安装孔位。
- 将设备固定到立杆上。
- 调整设备位置，并使用 PH2 螺丝刀拧紧钢制卡箍以固定设备。
- 将以太网线缆穿过开口并连接到以太网端口。
- 合上底部卡扣并用螺钉固定。

**A – 务必确保将设备朝上放置。** ***B - 建议使用电工胶带以增加材料之间的摩擦力。*** **将设备安装到墙上：**

- 使用随附的模板标记钻孔位置。根据设备的最终安装方式进行相应调整。
- 如有需要，根据墙体结构和材质插入膨胀管。
![netFiber 9 壁挂安装，带有编号标注的钻孔、膨胀管、螺钉和打开的盖板](/img/354cbf4b00970aa0.webp)
- 插入螺钉并拧入，留出约 1 cm。
- 将设备放置到安装位置。
- 使用底部盖板下方的螺钉孔并拧紧，将设备固定到位。将以太网线缆穿过开口并连接到以太网端口。
- 合上底部卡扣。

钻孔前，仔细检查墙内是否有电缆。

## 按钮和跳线 {#buttons-and-jumpers}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为绿色常亮时松开按钮，清除所有配置和默认设置。
- 当 LED 熄灭后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![netPower 15FR accessories: Hose clamp 1, Hose clamp 2, K-66 fastening set and DC to Terminal block adapter](/img/b83a1fe38e611a2b.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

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

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products
