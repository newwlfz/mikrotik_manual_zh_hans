---
title: "PWR-LINE AP"
slug: /pwr-line-ap
source: https://manual.mikrotik.com/hardware/pwr-line-ap
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T17:59:39.669Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

本指南可下载为 <a href="/assets/files/pwr-line-ap-3c17670e0eecf1811a8a7dd456e572ca.pdf" target="_blank" rel="noopener">PDF 文件</a>。

:::info[本文涵盖]

- **[PWR-LINE AP (EU plug)](https://mikrotik.com/product/pwr_line_ap)**（PL7411-2nD），C 型电源插头
- **[PWR-LINE AP (US plug)](https://mikrotik.com/product/pwr_line_ap_us_plug)**（PL6411-2nD），A 型电源插头
:::

![PWR-LINE AP](/img/ed0b0664d647ce4c.webp)

PWR-LINE AP 是一款小型无线接入点，配备单个以太网端口、内置 2.4 GHz 802.11b/g/n WiFi 接入点以及集成的 PWR-LINE 支持。它是现有网络的配件，适用于信号或网线无法到达的位置，例如墙体较厚的住宅。将主设备插入 MikroTik 路由器的某个 LAN 端口，再在场所内更远的位置添加另一台设备。各设备通过电力线相互连接，因此无需铺设 LAN 网线即可扩展无线覆盖范围。最多可安装八台 PWR-LINE 设备。完整规格和宣传册请参阅 [PWR-LINE AP 产品页面](https://mikrotik.com/product/pwr_line_ap)。

## 安全警告 {#safety-warnings}

- 在对任何 MikroTik 设备进行操作之前，请了解电路相关的危险，并熟悉防止事故的常规做法。
- 本设备须由经过培训且具备资质的人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家的电气规范。
- 请勿尝试拆卸、维修或改装设备。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 本产品设计为室内安装。请将本产品远离水、火、潮湿或高温环境。
- 插座应安装在设备附近，且便于插拔。
- 我们无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将适配器从电源插座上拔下。
- 客户有责任遵守当地国家/地区法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

:::danger
设备已配置为网桥以扩展 LAN 网络。默认情况下，它没有密码也没有防火墙，在未进行相应配置之前，不得直接连接到互联网。
:::

## 快速入门 {#quickstart}

1. 将一个 PWR-LINE AP 设备插入电源插座；
2. 主设备应插入路由器的某个 LAN 端口；
3. 将其他 PWR-LINE AP 设备插入同一供电回路中的任意插座，最多可接 8 个设备；
4. 使用 WinBox 的“**Neighbors**”选项卡发现 PWR-LINE 设备的地址；
5. 默认没有密码，因此会自动登录（部分型号需查看标签上的用户名和无线密码）。设置你的 WiFi 密码和国家/地区，以确保符合当地法规；
6. 要通过电力线配对设备，请参阅 [Sync 按钮](./hardware/pwr-line-ap/#sync-button)。

## 供电 {#powering}

设备直接由所插入的 100-240 V ~ 50/60 Hz 墙壁插座供电。最大负载下的功耗可达 7 W。

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个 10/100 以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X），因此可使用直通或交叉线缆连接其他网络设备；
- 集成 2.4 GHz 802.11b/g/n 无线，配备板载 PIF 天线，最大增益 1.5 dBi。

## Reset 按钮 {#reset-button}

- 在设备通电之前按住按钮，通电时该按钮会强制加载备份引导程序。继续按住按钮可执行另外两项功能。
- 当绿色 LED 开始闪烁时松开按钮，可重置 RouterOS 配置。如不想加载备份引导程序，请在通电之后再开始按住按钮。
- 当 LED 停止闪烁后（约 20 秒）松开按钮，设备将查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。

无论采用哪种方式，只要在设备通电之前按下按钮，系统就会加载备份 RouterBOOT 引导程序。该功能可用于 RouterBOOT 调试和恢复。

## 同步按钮 {#sync-button}

- 按住 0.5-3 秒。设备会尝试与其他 PWR-LINE 设备通信 120 秒。橙色 LED 闪烁表示处于搜索模式。在另一台 PWR 设备上执行相同操作即可完成同步。再次按下按钮可取消搜索。也可以在 RouterOS 设置中手动设置安全密钥。
- 按住 5-8 秒。设备会生成新的安全密钥。用于将 PWR-LINE 设备从现有 PWR 网络中移除。
- 按住 10-15 秒。重置所有与 PWR 相关的设置。

## 模式按钮 {#mode-button}

可在 RouterOS 中配置模式按钮，使其执行用户提供的脚本。也可以将其禁用。

## 注意 {#notice}

- 5.470-5.725 GHz 频段不允许用于商业用途。
- 如果 WLAN 设备的工作范围与上述规定不同，则必须对终端用户设备应用制造商或供应商提供的定制固件版本，并且必须防止终端用户重新配置。
- 用于室外时，终端用户需要获得 NTRA 的批准或许可。
- 任何设备的数据手册均可在制造商的官方网站上获取。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 2.400-2.4835 GHz，TX 功率限制为 20 dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.150-5.250 GHz，TX 功率限制为 23 dBm（EIRP）。
- 序列号末尾带有字母“EG”的产品，其无线频率范围限制为 5.250-5.350 GHz，TX 功率限制为 20 dBm（EIRP）。

设备必须对终端用户设备应用锁定软件包（来自制造商的固件版本），以防止终端用户重新配置。产品标注有国家代码“-EG”。将设备更新到最新版本，以确保符合当地监管机构的规定。终端用户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | PL7411-2nD (EU plug), PL6411-2nD (US plug) |
| **Architecture** | MIPSBE |
| **CPU** | QCA9533, 1 core, 650 MHz |
| **PLC chipset** | AR7420 |
| **Operating system** | RouterOS, license 4 |
| **RAM** | 64 MB |
| **Storage** | 16 MB, Flash |
| **10/100 Ethernet ports** | 1 |
| **Wireless** | 2.4 GHz 802.11b/g/n, Wi-Fi 4, 2 chains, 300 Mbit/s |
| **Antenna gain** | 1.5 dBi |
| **AC input range** | 100-240 V, 50-60 Hz |
| **Max power consumption** | 7 W |
| **Dimensions** | 50 × 68 × 33 mm |
| **Operating temperature** | -20 °C to +60 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/pwr_line_ap

## 操作系统支持 {#operating-system-support}

设备支持 RouterOS。具体出厂预装版本可在 **`/system resource`** 中查看。其他操作系统未经测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

FCC ID: TV7PL64112ND
本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收机之间的距离。
- 将设备连接到与接收机所连电路不同的插座上。
- 咨询经销商或有经验的无线电/电视技术人员以获取帮助。
**FCC 警示：** 任何未经合规责任方明确批准的更改或修改，都可能使用户丧失操作本设备的权限。
本设备符合 FCC 规则第 15 部分。其操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受所接收的任何干扰，包括可能导致意外操作的干扰。本设备及其天线不得与任何其他天线或发射器共址放置或结合使用。

## Innovation, Science and Economic Development Canada

IC: 7442A-PL64112ND 本设备符合加拿大工业部免许可 RSS 标准。其操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致设备意外操作的干扰。
Le présent appareil est conforme aux CNR d'Industrie Canada applicables aux appareils radio exempts de licence. L'exploitation est autorisée aux deux conditions suivantes : (1) l'appareil ne doit pas produire de brouillage, et (2) l'utilisateur de l'appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d'en compromettre le fonctionnement.

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2400-2483.5 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2400-2483.5 MHz（30 dBm）。可用频率信道可能因型号和产品认证而异。

本设备的运行须满足以下两个条件：

- 本设备或装置可能不会造成有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA, Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2480-2483.5 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 PWR-LINE AP 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| 频率范围（适用于相关型号） | 使用的信道 | 最大输出功率（EIRP） | 限制 |
| --- | --- | --- | --- |
| 2400-2483.5 MHz | 1 - 13 | 20 dBm | 在所有欧盟成员国使用均不受任何限制 |

** 用户有责任遵守当地国家/地区的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装！*
