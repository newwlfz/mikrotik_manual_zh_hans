---
title: "LHG LTE18 kit"
slug: /lhg-lte18-kit
source: https://manual.mikrotik.com/hardware/lhg-lte18-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-20T00:57:07.581Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LHG LTE18 kit](/img/65fdb883a6f0b498.jpg)

## [LHG LTE18 kit](https://mikrotik.com/product/lhg_lte18) (LHGGM&EG18-EA)

远距离，更快速度——得益于超快的 LTE Category 18 调制解调器。速度高达 1 Gbps！面向最偏远地区的最后一公里互联网解决方案。完整规格和宣传册请参阅 [LHG LTE18 kit 产品页面](https://mikrotik.com/product/lhg_lte18)。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解电气电路的相关危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规进行。
- 在任何墙面上安装接入点的所有安装方式，均须获得当地管辖机构的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于安装在户外的立杆上。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 仅使用制造商认可的电源和附件，这些物品可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
- 本设备为 A 类设备。在家庭环境中，本产品可能产生无线电干扰，此时用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限值。该 MikroTik 设备安装和运行时，与您的身体、职业用户或公众的距离不得小于 56.5 厘米。

## 快速入门 {#quickstart}

- 握住设备的中心柱，向卡扣施加力（该卡扣用于保持锁扣闭合），直到锁扣弹开。
- 将 SIM 卡插入卡槽，芯片朝上。
- 组装外壳：将支腿安装到设备底部，请参阅（链接）段落。
- 将设备安装到所需位置，请参阅（链接）段落。
- 将 LAN 计算机的 IP 配置设置为*自动*（DHCP）。
- 在 Web 浏览器中打开 http://192.168.188.1 开始配置。
- 用户名：admin，密码见标签（对于部分型号，请查看贴纸上的用户和无线密码）。
- 通过点击右侧的 “Check for updates” 按钮并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。必须插入有效的 SIM 卡。
- 要手动更新设备，请访问 https://mikrotik.com/download
- 为此设备选择 ARM64 软件包，并将其下载到 PC。
- 将下载的软件包上传到 WebFig 的 “Files” 菜单，然后重启设备。
- 将 RouterOS 软件更新到最新版本可确保最佳性能、稳定性和安全更新。
- 在右侧底部的 “Password” 字段中设置路由器密码，并在 “Confirm Password” 字段中重复输入，该密码将在下次登录时使用。
- 选择 “Apply Configuration” 保存更改。

![LHG LTE18 kit connection to a PoE injector, computer and power outlet](/img/0f854fe8f1239bea.webp)

## 外壳组装 {#case-assembly}

- 将两条支腿滑入 LHG 外壳的相应侧面以进行安装；两条支腿各不相同，不可互换（观察产品时，使以太网端口盖板位于正前方，标记为 R 的支腿用于右侧，标记为 L 的支腿用于左侧）。
- 将组装好的 LHG 设备卡入网格中合适的中心位置。
- 使用随附的两颗自攻螺钉固定两条支腿（十字螺丝刀 PH2）。
包装中还包含接地电缆连接器和 5 度角度适配器，便于向上或向下倾斜调节。请参阅相应段落。

## 供电 {#powering}

设备可通过以下方式供电：

PoE in 802.3af/at
支持的输入电压 12-57 V
电源适配器标称电压 24 V
电源适配器标称电流 0.8 A
最大功耗 8 W

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线缆从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 使用标有 DATA 的适配器以太网线缆将 PoE 适配器连接到 PC 或其他网络设备；
- 将电源线连接到适配器，然后将电源线插入电源插座。

![Gigabit PoE injector with ports marked 1, 2 and 3](/img/18a01bb861c1bf89.webp)

## 安装 {#mounting}

![LHG dish mounted on a pole with metal rings and numbered arrows, with a close-up of the mounting slot](/img/819eccc51163cf32.webp)

- 将随附的金属安装环滑入天线盘背面的两个插槽中。
- 将设备安装到立杆上，使以太网端口朝下。
- 使用 PH2 螺丝刀拧紧安装环。
- 使用扎带将以太网线缆固定在立杆上，距离设备不超过一米，以免线缆从端口被拉出。
- 检查安装角度和位置。
- 可选：如有需要，可在安装设备前，将随附的 5 度调节适配器插入顶部或底部插有安装环的插槽中。这样在将设备拧紧到垂直立杆上时，会产生额外的向上或向下角度。
- 将 5 度角度适配器插入其中一个插槽，然后重新安装设备。
 在户外安装时，确保所有线缆开口朝下。使用 POE 供电器并进行正确接地，该设备在端口盖下方设有专门设计的接地连接器。建议使用屏蔽 Cat5/6 线缆。该设备的 IP 防护等级为 IP54。
*警告！本设备的安装和操作应确保设备与人体之间保持至少 120 cm 的距离。在住宅环境中操作本设备可能会造成无线电干扰。*

## 配置 {#configuration}

登录后，应在 QuickSet 菜单中选择“Check for updates”按钮，因为将 RouterOS 软件更新至最新版本可确保最佳的性能和稳定性。对于无线型号，请确保已选择设备将要使用的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各项功能：https://mt.lv/help 如果没有可用的 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。
如需恢复，可以将设备引导至重新安装模式，请参阅相关章节。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![LHG LTE18 kit accessories: 24 V 0.8 A power adapter, K-LHG fastening set, PoE injector, 2x hose clamps](/img/2a7e7a38b3223b81.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品代码 LHGGM&EG18-EA
- CPU 88F3720 800 MHz
- CPU 架构 ARM 64 位
- RAM 容量 256 MB
- 存储 16 MB flash
- 1G Ethernet 端口数量 1
- LTE 调制解调器 R11mL-EG18-EA
- TAC 86981604
- LTE 类别 18（1.2Gbps 下行，150Mbps 上行）
- LTE FDD 频段 1（2100MHz）/ 3（1800MHz）/ 7（2600MHz）/ 8（900MHz）/ 20（800MHz）/ 28（700MHz）/ 38（2600MHz）/ 40（2300MHz）
- 3G 类别 R8（42.2Mbps 下行，11.2Mbps 上行）
- 3G 频段 1（2100MHz）/ 3（1800MHz）/ 5（850MHz）/ 8（900MHz）
- Micro SIM 卡槽 1
- 尺寸 391 x 391 x 227 mm
- 操作系统 RouterOS v7，许可证级别 3
- 工作温度 -40°C 至 +70°C

## SIM 卡槽使用 {#sim-slot-usage}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽专为 Micro SIM 卡设计。
Nano SIM 卡厚度不同，不建议配合转接器使用。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）；
- 继续按住 5 秒，LED 常亮，此时松开可开启 CAP 模式。设备将开始查找 CAPsMAN 服务器（总计 10 秒）；
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）；
无论使用上述哪种选项，如果在设备通电前按住按钮，系统将加载备份 RouterBOOT 引导程序。这对于 RouterBOOT 调试和恢复很有用。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废物处置场所。请熟悉将设备正确运输至所在地区指定处置场所的相关程序。

### UKCA marking

![UKCA mark](/img/387853c20d5a4c82.gif)

### 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

### Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

### 乌克兰国家通信和信息监督管理委员会 {#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

### CE Declaration of Conformity

Mikrotīkls SIA 特此声明，无线电设备类型 LHGGM&EG18-EA 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | WCDMA Band I | 2100 MHz / 24dBm ± 2.7 dB |
| --- | --- | --- |
| WCDMA Band III | 1800 MHz / 24dBm ± 2.7 dB | |
| WCDMA Band VIII | 900 MHz / 24dBm ± 2.7 dB | |
| LTE Band 1 | 2100 MHz / 23dBm ± 2.7 dB | |
| LTE Band 3 | 1700 MHz / 23dBm ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 8 | 900 MHz / 23dBm ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dBm ± 2.7 dB | |
| LTE Band 28 | 700 MHz / 23dBm ± 2.7 dB | |
| LTE Band 38 | 2600 MHz / 23dBm ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23dBm ± 2.7 dB | |

本 MikroTik 设备符合 ETSI 法规规定的最大发射功率限制。详细信息请参阅上方的符合性声明。 / This MikroTik device meets Maximum TX power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen Sendeleistungsgrenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben in der Konformitätserklärung. Nähere Informationen finden Sie oben in der Konformitätserklärung / Cet appareil MikroTik respecte les limites de puissance TX maximale via les réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik soddisfa i limiti di potenza massima TX tramite le normative ETSI. Per informazioni più dettagliate consultare la Dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia TX a través de las normas ETSI. Para obtener información más detallada, consulte la Declaración de conformidad anterior / Это устройство MikroTik соответствует ограничениям максимальной мощности передачи согласно правилам ETSI. Для получения более подробной информации см. Декларацию соответствия выше.
