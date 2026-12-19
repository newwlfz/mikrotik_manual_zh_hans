---
title: "netPower Lite 7R"
slug: /netpower-lite-7r
source: https://manual.mikrotik.com/hardware/netpower-lite-7r
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:23:26.495Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![netPower Lite 7R](/img/1945924a38e9ce30.jpg)

一款带有千兆以太网和 10G SFP+ 端口的室外反向 PoE 交换机。完整规格和宣传册请参阅 [netPower Lite 7R 产品页面](https://mikrotik.com/product/netpower_lite_7r)。

## netPower Lite 7R (CSS610-1Gi-7R-2S+OUT)

## 安全警告 {#safety-warnings}

在进行任何设备操作之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终处置应遵循所有国家法律和法规。
设备的安装必须符合当地和国家的电气规范。
本产品设计用于安装在户外的杆上。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作流程，可能导致人员处于危险境地并损坏系统。
仅使用制造商批准且可在本产品原包装中找到的电源和附件。
将系统连接到电源之前，请阅读安装说明。
我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
如果设备发生故障，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 从 https://mikrotik.com/download 下载最新版本的 SwitchOS 软件；
- 将计算机连接到其中一个以太网端口；
- 将设备连接到电源；
- 将计算机的 IP 地址设置为 192.168.88.2；
- 打开 Web 浏览器，默认管理 IP 地址为 192.168.88.1，用户名为 **admin**，无密码（或对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 在 Upgrade 选项卡中通过 Web 浏览器上传文件，设备将在升级后重启；
- 设置密码以保护设备安全。

## 扩展槽和端口 {#extension-slots-and-ports}

- 千兆以太网，1 个 PoE-out 端口。
- 千兆以太网，8 个端口。
- 千兆以太网，7 个端口，Reverse PoE（PoE in）。
- 2 个 - 10G SFP+ 端口。

## 配置 {#configuration}

可通过 WinBox 工具发现设备：点击 Neighbors 列表即可。默认管理地址为 192.168.88.1。
SwOS 是专为交换机设计的简易软件。建议从这里开始，了解其各项功能：https://mt.lv/help 为便于恢复，可引导设备重新安装，详情请参阅 .
恢复：如出于恢复目的，可以引导设备进行重新安装，请参阅 .

## 供电 {#powering}

该设备可通过以下两种方式供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）接受 12-57 V DC⎓。
- 直接输入接线端子，12-57 V DC ⎓。
- PoE 输入，12-57 V DC ⎓。
最大负载下的功耗可达 7 W，连接附件时可达 29 W。

## 电源输出 {#power-output}

设备支持从以太网端口 8 提供无源 PoE 供电。可以为支持通过以太网供电的 MikroTik 设备供电。通过 PoE 端口提供的功率取决于输入到设备的电源。

### 连接到 PoE 适配器，仅用于向其他设备供电 {#connecting-to-a-poe-adapter-only-to-deliver-power-to-other-devices}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 底部盖板 {#bottom-lid}

- 底盖由防脱螺钉固定到位，可用手拧松，但请勿将螺钉完全拆下。
- 将盖子朝自己的方向拉动。
![设备底盖，防脱螺钉、盖子及向上方向标有编号箭头 1 至 3](/img/83986dcc2a63ee82.webp)
- 提起盖子以露出以太网端口。

## 安装 {#mounting}

设备可通过多种方式安装：杆式、壁挂式或吸顶式。包装中还附带带有详细安装说明的钻孔模板，便于标记钻孔位置。设备共有八个安装点，以提高安装灵活性；可使用扎带或钢制卡箍将其固定在杆上。
该设备的 IP 防护等级为 IP54。在室外安装时，请确保所有线缆开口朝下。建议使用 POE 注入器，并使用 Cat6 屏蔽网线进行正确接地。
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

- 使用随附的模板标记钻孔位置。根据实际情况对齐，具体取决于设备最终的安装方式。
![netFiber 9 壁挂安装示意图，带编号标注，分别标示钻孔位置、膨胀管、螺钉和已打开的盖板](/img/354cbf4b00970aa0.webp)

![netPower Lite 7R dimensioned drawings: front, rear and side views](/img/40b5c3b2675dba69.webp)

- 如有需要，插入膨胀管，具体取决于墙体结构和材质。
- 插入螺钉并拧紧，留出约 1 cm 的外露部分。
- 将设备挂装到位。
- 使用底部盖板下方的螺钉孔并拧紧，将设备固定到位。将 Ethernet 网线穿过开口引出，并连接到 Ethernet 端口。
- 合上底部卡扣。

钻孔前请仔细检查墙体中是否有电缆。

## 按钮和跳线 {#buttons-and-jumpers}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 SwOS 配置重置为默认值。
- 当 LED 变为常亮绿色时松开按钮，清除所有配置并为所有接口建立网桥。
无论采用上述哪种方式，只要在设备通电前按住按钮，系统就会加载备份 RouterBOOT 加载器。这适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- 喉箍 SUS304。
- K-66 紧固套件。
- OED-drill-template，纸质宣传册。

## 操作系统支持 {#operating-system-support}

该设备支持 SwOS 软件。其他操作系统尚未测试。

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

![EAC conformity mark](/img/984ad54320693690.webp)

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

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
