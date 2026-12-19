---
title: "netPower 16P"
slug: /netpower-16p
source: https://manual.mikrotik.com/hardware/netpower-16p
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:23:26.495Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![netPower 16P](/img/bb58f19c26af5720.jpg)

## netPower 16P (CRS318-16P-2S+OUT)

netPower 是一款防风雨交换机，能够向所连接的设备提供 PoE。完整规格和手册请参阅 [netPower 16P 产品页面](https://mikrotik.com/product/netpower_16p)。

## 安全警告 {#safety-warnings}

在操作任何设备之前，请了解电气电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终处置应遵循所有国家法律和法规。
设备的安装必须符合当地和国家的电气规范。
本产品设计用于安装在室外的立杆上。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
仅使用制造商批准且可在本产品原包装中找到的电源和附件。
将系统连接到电源之前，请阅读安装说明。
我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
如果设备发生故障，请断开其电源。最快的方法是从电源插座上拔下电源插头。
客户有责任遵守当地国家的法规，包括在法律允许的频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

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

![Front panel of the netPower 16P with numbered callouts at the ports and LEDs](/img/92a413c1f895670a.webp)

- 直流电源接口 48 – 57 V。
- 直流电源接口 18 – 30 V。
- LED 指示设备的电源状态。
- 复位按钮。
- 千兆以太网，8 个端口，提供 PoE 输出。
- 千兆以太网，8 个端口，提供 PoE 输出。
- 两个 10G SFP+ 端口。
- LED 指示 SFP 端口活动状态。
- LED 指示 SFP 端口速率。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于：https://mt.lv/help 可以使用 WebFig 在 Web 浏览器中配置设备，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性。**
**要开始设置，请在 Web 浏览器中打开 http://192.168.88.1 开始设置。如果 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡以查找设备。然后使用 MAC 地址进行连接。用户名为“admin”，没有密码（或者，对于某些型号，请检查贴纸上的用户和无线密码）。**
该设备配有 RS-232 串行端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。为进行恢复，可以从网络重新安装设备，请参阅 Reset 按钮。

Marvell Prestera 交换芯片功能用户手册

该设备支持启动 RouterOS（用于完整的路由和交换功能）或 SwOS（仅用于交换操作）。设备默认启动进入 RouterOS，但可以按如下方式切换到另一操作系统：

- 从 SwOS：进入 System 菜单，然后单击页面底部的 Boot RouterOS 按钮。
- 从 RouterOS：打开 System → RouterBOARD → Settings 并选择 Boot OS。
也可以使用串口控制台菜单选择操作系统并配置其他启动选项。

## 供电 {#powering}

设备可通过以下两种方式供电：

- 直接输入电源插孔 1（外径 5.5 mm、内径 2 mm，母头，正极插针），接受 18-30 V DC⎓。
- 直接输入电源插孔 2，48-57 V DC⎓。
使用随附的 DC 插头连接电源：

![netPower 16P DC plug with numbered callouts, and the two terminal block pins for DC power](/img/591d2c4b454d5624.webp)

- DC 插头 2.1x5.5x12 mm 转 2 针螺钉端子。
- 将电源线连接到两个引脚，并拧紧螺丝将其固定到位。
- 将 DC 插头连接到设备。
最大负载下的功耗可达 21 W，带附件时可达 325 W。

## 电源输出 {#power-output}

设备支持通过 Ethernet 1 - 16 提供 802.3af/at PoE。可为支持通过 Ethernet 供电的 MikroTik 设备供电。通过 PoE 端口提供的功率取决于输入到设备的功率。

- 低电压（&lt;30 V）下的最大 PoE-out 为 5.6 A（每个 8 端口组 2.8 A，每个端口最大 1.1 A）。
- 高电压（>30 V）下的最大 PoE-out 为 2.8 A（每个 8 端口组 1.4 A，每个端口最大 0.6 A）。
同时使用高压和低压适配器时，netPower 会根据连接到每个端口的设备自动选择正确的 PoE 标准和电压。也可手动指定。

### 连接到 PoE 适配器，仅用于向其他设备供电 {#connecting-to-a-poe-adapter-only-to-deliver-power-to-other-devices}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 底部盖板 {#bottom-lid}

- 底盖通过手拧螺钉固定到位，可手动拧松，但不要将螺钉完全取下。
- 将盖板朝该方向拉。
![设备底盖，带编号 1 至 3 的箭头分别指向手拧螺钉、盖板和向上方向](/img/83986dcc2a63ee82.webp)
- 掀起盖板以接触以太网端口。

## 安装 {#mounting}

设备可通过多种方式安装：立杆、墙壁或天花板。包装中还包含带有详细安装说明的钻孔模板，帮助标记钻孔位置。设备上有八个安装点以提高通用性；固定到立杆上时，可使用扎带或钢制卡箍。

本设备的 IP 等级为 IP54。在室外安装时，请确保所有线缆开口方向朝下。

![netFiber 9 back with arrows at the mounting points and an UP marking](/img/de8b99d10b70fea7.webp)

 **安装点：**

- 本设备背面有八个安装点，请选择最合适的安装点。
- 中间的安装点专为安装在立杆上而设计，机壳上带有弧形，便于贴合。
建议使用扎带将以太网线缆固定在立杆上，与设备的距离约为 30 cm。

安装设备时，UP 箭头必须朝上。

安装基础设施（塔架和桅杆）以及路由器本身必须正确接地。设备背面设有接地线连接螺丝。

- 将接地线连接到接地螺丝。
- 将接地线的另一端连接到已接地的桅杆。
本设备的安装和配置应由合格人员执行。**将设备安装到桅杆或立杆上：**

![Device mounted on a pole with a steel clamp, UP arrow marked a and an enlarged strap detail marked b](/img/e33f5b41272d3d15.webp)

- 将随附的钢制卡箍插入安装位置。
- 将设备放到桅杆上。
- 调整设备位置，并通过用 PH2 螺丝刀拧紧钢制卡箍来固定设备。
- 将以太网线缆穿过开口并连接到以太网端口。
- 合上底部锁扣并用螺丝固定。
**A – 务必确保设备朝上放置。** ***B - 建议使用电工胶带增加材料之间的摩擦力。*** **将设备安装到墙上：**

- 使用随附的模板标记钻孔位置。按最终安装方式对齐模板。
![netFiber 9 壁挂安装示意图，带编号标注钻孔、膨胀管、螺钉和打开的底盖](/img/354cbf4b00970aa0.webp)
- 根据需要插入膨胀管，具体取决于墙体结构和材质。
- 插入螺钉并拧入，留出约 1 cm。
- 将设备挂到安装位置。
- 使用底盖下方的螺孔并拧紧固定。将以太网线缆从开孔处引出，连接到以太网端口。
- 扣合底部卡扣。
钻孔前仔细检查墙内是否有电缆。

## 按钮和跳线 {#buttons-and-jumpers}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为常亮绿色时松开按钮，清除所有配置并对所有接口进行桥接。
- 当 LED 熄灭（约 20 秒）后松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。
无论使用上述哪个选项，如果在设备通电前按下按钮，系统都会加载备份 RouterBOOT 加载器。这可用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- DC 插头 2.1x5.5x12 mm 转 Screw Terminal 2pin AWG14-20 适配器。
- 软管卡箍 SUS304。
- K-66 紧固套件。
- OED-drill-template，纸质手册。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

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
