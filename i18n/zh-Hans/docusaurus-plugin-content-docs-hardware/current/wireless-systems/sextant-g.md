---
title: "SEXTANT G"
slug: /sextant-g
source: https://manual.mikrotik.com/hardware/sextant-g
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-20T00:21:49.328Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![SEXTANT G](/img/69bc768aa04e219f.webp)

## [SEXTANT G](https://mikrotik.com/product/RBSEXTANTG-5HPnD) (RBSEXTANTG-5HPnD)

RouterBOARD SEXTANT G 为完整套装，包含内置 802.11n 双链无线设备和双极化 18 dBi 天线。该设备配备 1 个支持 MDI-X 自动检测的千兆以太网端口。包装内含 SEXTANT G 设备、电源适配器、千兆 PoE 注入器和 2 个喉箍。完整规格和宣传册请参阅 [SEXTANT G 产品页面](https://mikrotik.com/product/RBSEXTANTG-5HPnD)。

## 首次使用 {#first-use}

- PoE → PoE
- 将以太网线连接到小塑料门后的端口
- SEXTANT G 通过 *千兆 PoE 注入器* 接受 24 V 无源 PoE
- LAN 的默认 IP 地址为 192.168.88.1，用于配置
- 用户名为 **admin**，没有密码（对于某些型号，请查看贴纸上的用户和无线密码）
- 选择国家，以应用国家法规设置。

## 供电 {#powering}

该板卡通过以太网端口（Passive PoE）供电，支持 8-30 V DC。包装内含 24V 适配器。设备最大功耗为 13.8 W。

## 安装 {#mounting}

将卡扣朝前，把安装支架滑入设备底部的导轨，直至卡扣卡到位。设备随附一个软管卡箍——将卡箍穿过支架上的开口并环绕到待安装的杆上。对齐完成后，拧紧软管卡箍的螺钉。设备提供两个螺孔，用于额外防止支架意外移动。
设备带有滑动门，其后是 Ethernet 端口和复位跳线。该门也可通过提供的螺孔用螺钉固定关闭。内置天线的连接方式如下：chain0 = 水平极化，chain1 = 垂直极化。本设备安装和运行时，辐射体与身体任何部位之间的最小距离应为 30 cm。

## 配置 {#configuration}

登录后，建议点击 QuickSet 菜单中的“检查更新”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家，以符合当地法规。除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始熟悉这些功能：https://mt.lv/help 如果 IP 连接不可用，可使用 WinBox 工具
（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，从 Internet 端口的所有访问均被阻止）。为进行恢复，可从网络启动设备，请参阅相关章节。

## Reset 按钮 {#reset-button}

`reset` 按钮具有以下功能：

- 在启动过程中按住此按钮，直到 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 或者继续按住按钮 5 秒，直到 LED 指示灯熄灭，然后松开按钮，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在设备通电前按下按钮，系统都将加载备份 RouterBOOT 加载器。这适用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## Federal Communication Commission Interference Statement

FCC ID: TV7RB912G-5HPNDM

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。
本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。
FCC 警告：任何未经合规责任方明确批准的更改或修改，都可能使用户操作该设备的权限失效。
本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不会造成有害干扰；(2) 本设备必须接受接收到的任何干扰，包括可能导致意外运行的干扰。本设备及其天线不得与任何其他天线或发射器位于同一位置或协同运行。
**重要：射频辐射暴露。**
本设备符合 FCC 针对非受控环境规定的射频辐射暴露限值。安装和操作本设备时，辐射体与身体任何部位之间的最小距离应为 20 cm。
本设备及其天线不得与任何其他天线或发射器位于同一位置或协同运行。
**天线安装。警告**：安装人员有责任确保：在美国（或适用 FCC 规则的其他地区）使用经授权的天线时，仅使用与本产品一同认证的天线。根据 FCC 规则 CFR47 第 15.204 部分，严禁使用除与本产品一同认证的天线之外的任何天线。安装人员应根据国家/地区法规并针对具体天线类型配置天线的输出功率电平。带连接器的设备需由专业人员安装，以确保符合健康与安全要求。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。其运行须满足以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须接受任何干扰，包括可能导致本设备运行异常的干扰。
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

在 5150–5250 MHz 频段内工作的设备仅限室内使用，以降低对同信道移动卫星系统产生有害干扰的可能性。

在 5 150 至 5 250 MHz 频段内工作的设备仅限室内使用，以降低对使用相同信道的移动卫星系统造成有害干扰的风险。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 5150-5350 МГц, 5650-5850 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：5725-5850 MHz（30 dBm）。可用频率信道因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 5150-5250 МГц (23 дБм), 5250-5350 МГц (20 дБм), 5470-5725 МГц (27 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

### CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RouterBOARD 符合指令 2014/53/EU 的要求。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用于相关型号）** | **使用的信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 5150-5250 MHz | 26 - 48 | 23 dBm | 仅限室内使用* |
| 5250-5350 MHz | 52 - 64 | 20 dBm | 仅限室内使用* |
| 5470-5725 MHz | 100 - 140 | 27 dBm | 在所有欧盟成员国使用不受任何限制 |

**客户有责任遵守当地国家法规，包括在法律允许的频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**
