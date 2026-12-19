---
title: "hAP ac3 LTE6 kit"
slug: /hap-ac3-lte6-kit
source: https://manual.mikrotik.com/hardware/hap-ac3-lte6-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:57:25.311Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![hAP ac3 LTE6 kit](/img/83624341ad069f13.webp)

## [hAP ac3 LTE6 kit](https://mikrotik.com/product/hap_ac3_lte6_kit) (RBD53GR-5HacD2HnD&R11e-LTE6)

hAP ac3 LTE6 kit 是一款简单的家用无线接入点。开箱即可使用，只需插入 SIM 卡即可开始使用无线互联网。完整规格和手册请参阅 [hAP ac3 LTE6 kit 产品页面](https://mikrotik.com/product/hap_ac3_lte6_kit)。

## 安全警告 {#safety-warnings}

- 操作任何设备前，请了解电气回路相关危险，并熟悉预防事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家电气规范。
- 本设备应安装在机架中。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的步骤，可能导致人员危险并损坏系统。
- 本产品应安装在室内。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准且可在本产品原包装中找到的电源和配件。
- 将系统连接到电源前，请阅读安装说明。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是从电源插座中拔出电源插头。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员进行安装。

## 快速入门 {#quickstart}

按照以下快速步骤设置设备：

- 将 micro SIM 卡插入卡槽；
- 插入 SIM 卡后，合上 SIM 卡端口盖；设备通电时请勿取出 SIM 卡。
![hAP ac³ LTE6 kit 标签区域，包含 Password 和产品信息文字](/img/21a144aae1e355f0.webp)
- 将设备连接到电源（请参阅“”）；
- 在 PC、手机或其他设备上打开网络连接，搜索 MikroTik 无线网络并连接到该网络；
- 必须通过无线网络，使用 Web 浏览器或移动应用完成配置——（请参阅“”）。或者，可以使用 WinBox 配置工具 https://mt.lv/winbox。连接到无线网络后，在 Web 浏览器中打开 http://192.168.88.1 开始配置，用户名为 a*dmin*，默认没有密码（或对于某些型号，请查看贴纸上的用户名和无线密码）；
- 使用移动应用时，选择 Quick setup，即可通过六个简单步骤完成所有必要配置；
- 选择右侧的“Check for updates”按钮，将 RouterOS 软件更新到最新版本，且必须插入有效的 SIM 卡；
- 要自定义无线网络，可在“Network Name”字段中更改 SSID；
- 在屏幕左侧的“Country”字段中选择国家，以应用国家法规设置；
- 在“WiFi Password”字段中设置无线网络密码，密码至少包含八个字符；
- 在右下方“Password”字段中设置路由器密码，并在“Confirm Password”字段中重复输入；该密码将用于下次登录；
- 选择“Apply Configuration”以保存更改。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描 QR 码并选择首选操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 Connect 以通过无线网络与设备建立连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。
- 可通过高级菜单完整配置所有必要设置。

## 供电 {#powering}

该设备可通过适配器供电：

- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）12-28 V DC⎓。
最大负载下的功耗可达 16 W，连接附件时可达 22 W。

## 底板安装说明 {#base-plate-mounting-instruction}

- 底座板随包装附带，按照以下说明进行组装。
- 将底座板的小端放入设备底部的壳体中，然后向下折叠。
![hAP ac³ 底座板安装步骤 1 和 2：放入小端并向下折叠](/img/b08358f3fffd9cc3.webp)
- 用双手扶住的同时，用手指轻轻按压并向下推，直至锁定，按照图示顺序操作。
![hAP ac³ 底座板安装步骤 3：在 A 点和 B 点向下按压直至锁定](/img/59f1995ab09b5790.webp)

## 配置 {#configuration}

登录后，请在 QuickSet 菜单中选择“检查更新”按钮，将 RouterOS 软件更新到最新版本可确保最佳的性能和稳定性。对于无线型号，请确保已选择设备将使用的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉各种可能的功能：https://mt.lv/help 如果 IP 连接不可用，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。
为进行恢复，可以引导设备重新安装，请参阅章节。

## 安装 {#mounting}

该设备设计为室内使用，应放置在平坦表面上，所有所需线缆均连接至设备的后部。

可使用随附的螺钉将安装底座固定到墙面上：

- 使用随附的螺钉将底座固定到墙上；
![hAP ac³ 安装底座，挂钩和螺钉孔处有红色箭头](/img/e50527a302675fcd.webp)
- 按照底板部分中前面的说明，将设备安装到安装底座上。*为确保最佳性能，请确保良好通风，并将设备放置在支架上的开阔空间中。*
警告！本设备安装和运行时，设备与人体之间的最小距离应为 20 cm。在居住环境中操作本设备可能会造成无线电干扰。

## 扩展槽和端口 {#extension-slots-and-ports}

- 五个千兆以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X），因此可以使用直通线或交叉线连接其他网络设备。
- 集成 5GHz 无线，支持 802.11a/n/ac 和 2.4 GHz b/g/n。
- SIM 卡槽。

## 按钮和跳线 {#buttons-and-jumpers}

**复位按钮**具有以下默认功能，也可修改为运行脚本：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

**Mode Button** 可用于执行用户添加的自定义脚本。

**前置蓝色 LED 按钮**可用于启用 WPS 模式。

## Status LEDs

前置 LED 灯条显示蜂窝调制解调器的接收信号强度。

System LED 具有替代的调制解调器模式指示；当蜂窝调制解调器接口启用时，System LED 具有以下替代指示：

blinking - 正在建立连接，调制解调器已注册到蜂窝网络，APN 尚未激活

red：2G 模式下已建立的连接

黄色 - 已建立 3G 模式连接

蓝色 - 已建立 LTE 模式连接

红色闪烁 - 未插入 SIM 卡

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![hAP ac³ LTE6 kit accessories: wall mount set, base leg and pads, 24V 1.2A power supply](/img/4352729225bace24.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 注意 {#notice}

- 5.470-5.725 GHz 频段不允许用于商业用途。
- 如果 WLAN 设备的工作范围超出上述规定，则必须向最终用户设备应用来自制造商/供应商的定制固件版本，同时防止最终用户重新配置。
- 室外使用：最终用户需要获得 NTRA 的批准/许可。
- 任何设备的数据表均可在制造商官方网站上获取。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 2.400 – 2.4835 GHz，TX 功率限制为 20dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.150 – 5.250 GHz，TX 功率限制为 23dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.250 – 5.350 GHz，TX 功率限制为 20dBm（EIRP）。

确保设备具有锁定软件包（来自制造商的固件版本），该软件包需要应用到最终用户设备上，以防止最终用户重新配置。产品将标注国家代码“-EG”。该设备需要升级到最新版本，以确保符合当地监管机构的规定！最终用户有责任遵守所在国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCC ID | Contains FCC ID |
| --- | --- | --- |
| RBD53GR-5HacD2HnD-US&R11e-LTE6 | TV7RBD53-5ACD2ND | TV7R11ELTE6 |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
**FCC 警告：** 任何未经合规责任方明确批准的更改或修改，都可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

**重要：射频辐射暴露。**

本设备符合 FCC 针对非受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间应至少保持 20 cm 的距离。

## Innovation, Science and Economic Development Canada

| Model | IC | Contains IC |
| --- | --- | --- |
| RBD53GR-5HacD2HnD-US&R11e-LTE6 | 7442A-D53AC | 7442A-R11ELTE6 |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统产生有害干扰的风险。

**重要：射频辐射暴露。**
本设备符合 IC 为不受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。
本设备符合 IC 为不受控环境规定的辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц, 5150-5350 МГц, 5650-5850 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm），5725-5850 MHz（30 dBm）。可用频道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2480-2483.5 МГц (20 дБм), 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RBD53GR-5HacD2HnD&R11e-LTE6 符合 Directive 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

## WLAN / 2G / 3G / LTE

| Operating Frequency / Maximum output power Betriebsfrequenz / maximale Ausgangsleistung Fréquence de fonctionnement / puissance de sortie maximale Frequenza operativa / massima potenza di uscita Frecuencia de funcionamiento / potencia de salida máxima Рабочая частота / максимальная выходная мощность | WLAN | 2400-2483.5 MHz / 20 dBm |
| --- | --- | --- |
| WLAN | 5150-5250 MHz / 23 dBm | |
| WLAN | 5250-5350 MHz / 20 dBm | |
| WLAN | 5470-5725 MHz / 27 dBm | |
| E-GSM-900 | 900 MHz / 33dB | |
| DCS-1800 | 1800 MHz / 30dB | |
| WCDMA Band I | 1922.4 MHz / 24dB ± 2.7 dB | |
| WCDMA Band VIII | 882.4 MHz / 24dB ± 2.7 dB | |
| LTE Band 1 | 2100 MHz / 23dB ± 2.7 dB | |
| LTE Band 3 | 1700 MHz / 23dB ± 2.7 dB | |
| LTE Band 7 | 2600 MHz / 23dB ± 2.7 dB | |
| LTE Band 8 | 900 MHz / 23dB ± 2.7 dB | |
| LTE Band 20 | 800 MHz / 23dB ± 2.7 dB | |
| LTE Band 38 | 2600 MHz / 23dB ± 2.7 dB | |
| LTE Band 40 | 2300 MHz / 23dB ± 2.7 dB | |

本 MikroTik 设备符合 ETSI 法规规定的 WLAN 和 LTE 最大发射功率限制。有关详细信息，请参阅上方的符合性声明。 This MikroTik device meets Maximum WLAN and LTE transmit power limits per ETSI regulations. For more detailed information see Declaration of Conformity above / Dieses MikroTik-Gerät erfüllt die maximalen WLAN- und LTE-Sendeleistung Grenzwerte gemäß ETSI-Bestimmungen. Weitere Informationen finden Sie oben unter Konformitätserklärung / Cet appareil MikroTik respecte les limites maximales de puissance de transmission WLAN et LTE conformément aux réglementations ETSI. Pour plus d'informations, voir la déclaration de conformité ci-dessus / Questo dispositivo MikroTik è conforme ai limiti massimi di potenza di trasmissione WLAN e LTE in conformità con le normative ETSI. Per ulteriori informazioni, consultare la dichiarazione di conformità sopra / Este dispositivo MikroTik cumple con los límites máximos de potencia de transmisión WLAN y LTE de acuerdo con las regulaciones ETSI. Para obtener más información, consulte la declaración de conformidad anterior / Это устройство MikroTik соответствует максимальным пределам мощности передачи WLAN и LTE в соответствии с правилами ETSI. Для получения дополнительной информации см. Декларацию соответствия выше.

![Read the instructions pictogram](/img/0561b3ba8c95a35c.webp)

本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。 / 本设备的 WLAN 功能在 5150 至 5350 MHz 频率范围内运行时仅限室内使用。
