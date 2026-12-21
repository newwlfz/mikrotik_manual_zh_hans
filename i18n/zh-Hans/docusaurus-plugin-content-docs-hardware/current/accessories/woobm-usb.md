---
title: "Woobm-USB"
slug: /woobm-usb
source: https://manual.mikrotik.com/hardware/woobm-usb
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/woobm-usb-f3094688c9b43d936a16bfa69180b4a1.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![Woobm-USB](/img/9d412487000cb428.webp)

## [Woobm-USB](https://mikrotik.com/product/woobm)

The Woobm-USB 是一款 WiFi 转串口的网桥，可为带 USB 端口但没有无线接口的 RouterBOARD 设备提供无线访问。将其插入任意 RouterBOARD 的 USB 端口，即可通过无线方式访问该设备的控制台。它会作为无线接入点运行，并提供简单的 Web 界面，你可以在其中打开完整终端来配置路由器以及配置 Woobm 本身。它还可以作为无线客户端使用：将所有 Woobm 单元连接到服务器机房中的同一个 AP，并通过该 AP 管理路由器。完整规格和产品手册请参阅 [Woobm-USB 产品页面](https://mikrotik.com/product/woobm)。

:::info
Woobm-USB 已停产。本页面为已在使用该设备的用户保留。
:::

## 安全警告 {#safety-warnings}

- 在对任何 MikroTik 设备进行操作之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。
- 用户有责任遵守所在国家/地区的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和运行位置与您的身体、职业用户或公众的距离不应小于 20 cm。

## 快速入门 {#quickstart}

- 将 Woobm-USB 连接到 RouterBOARD 设备的 USB 端口。它从该端口取电；
- 出现 SSID 为“**WoobmAP**”的无线网络。从笔记本电脑或智能手机连接到该网络；
- 在 Web 浏览器中打开 `http://192.168.4.1`；
- 在终端中登录主机 RouterOS 设备。串口桥接正常工作时，终端窗口上方会显示“Connection successful!”；
- 更改默认的无线密码和设备密码。

## 供电 {#powering}

该设备通过 RouterBOARD 设备的 USB 端口供电。

## 首次启动 {#first-startup}

将 Woobm-USB 连接到 USB 端口。系统会创建一个 SSID 为“**WoobmAP**”的无线网络。连接到该设备，然后在 Web 浏览器中打开设备 IP 地址。

Woobm-USB 的默认 IP 地址为 192.168.4.1。

运行 RouterOS 的设备会自动挂载为 USB 串行设备，并在登录成功后提供访问。

## Web 界面 {#web-interface}

Web 界面允许配备 802.11b/g/n 2.4 GHz 无线模块的设备访问串行端口。

![Woobm-USB web interface Home page listing one neighbor device](/img/1e9d33617debe666.webp)

Web 界面的默认页面为“**Home**”。在主页中，可以连接并配置 RouterOS 邻居设备（同一网络中的 MikroTik 设备）。选择设备 IP 地址以建立连接：

![Woobm-USB web interface Terminal tab with a RouterOS command line](/img/44a89aaf00392ae9.webp)

打开“**Terminal**”选项卡时，Woobm-USB 会尝试模拟 USB 串行接口。模拟成功时，终端窗口上方会显示“Connection successful!”消息。你可以使用键盘输入命令，也可以使用按键按钮通过 USB 串行接口发送命令。

“**Show keyboard**”用于在移动设备上调出键盘。附加按钮提供移动设备缺少的键盘按键。

同一时间只能模拟一个串行端口网桥实例。

## 设置 {#settings}

“**Settings**”选项卡为 Woobm-USB 设备提供基本配置。“**basic settings**”部分提供串口、按钮、LED 和通用无线设置。

![Woobm-USB web interface basic settings: serial port, button, LED and general wireless options](/img/348d8ba4b59b29df.webp)

| 属性 | 描述 |
| --- | --- |
| **Identity**（*string*；默认：**MikroTik**） | 设备标识用于 DHCP Client 向 DHCP Server 报告时作为“hostname”参数，并用于邻居发现。 |
| **Telnet port**（*integer*；默认：**23**） | 用于传入 telnet 请求的端口。 |
| **Baud-rate**（*integer*；默认：**115200**） | 用于串行通信的波特率。应与主机设备匹配。 |
| **Data bits**（默认：**8**） | 串行帧中的数据位数量。 |
| **Parity**（默认：**None**） | 串行连接的奇偶校验。 |
| **Stopbits**（*integer*；默认：**1**） | 串行帧中的停止位数量。 |
| **Web conn. timeout**（*integer*；默认：**2400**） | Web 连接超时，单位为秒。 |
| **WPS enabled**（*On/off*；默认：**On**） | 启用 WPS 按钮功能。 |
| **Set the default settings with a button**（*On/off*；默认：**On**） | 允许通过按钮恢复默认设置。 |
| **Device greeting**（*On/off*；默认：**On**） | 在终端中显示设备问候语。 |
| **Force echo**（*On/off*；默认：**On**） | 强制回显输入的字符。 |
| **Ignore telnet commands**（*On/off*；默认：**On**） | 忽略 telnet 控制命令。 |
| **Status LEDs enabled**（*On/off*；默认：**On**） | 启用状态 LED。 |
| **802.11 mode**（默认：**default**） | 设备的无线模式。 |

“**WiFi Station**”部分提供 Woobm-USB 在客户端模式下的无线设置：

![Woobm-USB web interface WiFi Station settings with SSID, password and static IP fields](/img/0ead108ed2f2a68b.webp)

| 属性 | 描述 |
| --- | --- |
| **SSID**（*string*；默认：） | 附近接入点的 SSID，或使用扫描功能。 |
| **Password**（*string*；默认：） | WPA-PSK 和 WPA2-PSK。 |
| **SSID MAC**（*MAC*；默认：） | 接入点 SSID 的 MAC 地址。 |
| **Station MAC**（*MAC*；默认：） | 站点接口的 MAC 地址。 |
| **IP address**（*IP*；默认：） | 站点接口的静态 IP 地址。 |
| **Gateway**（*IP*；默认：） | 默认网关。 |
| **Netmask**（*IP*；默认：） | 子网掩码。 |

“**WiFi AP**”部分提供 Woobm-USB 在接入点模式下的无线设置：

![Woobm-USB web interface WiFi AP settings with SSID, channel, IP and DHCP range fields](/img/07ca22adb2460ee2.webp)

| Property | Description |
| --- | --- |
| **SSID** (*string*; Default: ) | Woobm-USB 接入点的 SSID。 |
| **Password** (*string*; Default: ) | WPA-PSK 和 WPA2-PSK。 |
| **Channel** (Default: **6**) | 接入点使用的无线信道。 |
| **Auth. mode** (Default: ) | 接入点的认证模式。 |
| **Hidden** (*On/Off*; Default: **Off**) | 在信标中隐藏 SSID。 |
| **Max conn** (*1 to 4*; Default: **4**) | 接入点允许的最大客户端数。 |
| **Beacon interval** (*100 to 60000*; Default: **100**) | 接入点广播 AP 信息的频率。 |
| **IP address** (*IP*; Default: **192.168.4.1**) | 接入点接口的 IP 地址。 |
| **Gateway** (*IP*; Default: ) | 默认网关。 |
| **Netmask** (*IP*; Default: ) | 子网掩码。 |
| **AP MAC** (*MAC*; Default: ) | 接入点接口的 MAC 地址。 |
| **DHCP Enabled** (*On/Off*; Default: **On**) | 启用或禁用 DHCP Server。 |
| **IP range start** (*IP*; Default: **192.168.4.2**) | DHCP 地址范围的起始地址。 |
| **IP range end** (*IP*; Default: **192.168.4.5**) | DHCP 地址范围的结束地址。 |
| **IP lease time** (Default: **120**) | DHCP 租约时间。 |

## 升级固件 {#upgrade-firmware}

使用“**Upgrade firmware**”选项卡手动升级固件。固件可在网页的“产品支持与下载”部分获取。

## Telnet 访问 {#telnet-access}

可以使用 Telnet 客户端访问串口。在 Telnet 客户端中打开 Woobm-USB 地址，Woobm-USB 会将串口转发给该 Telnet 客户端。

## 按钮功能 {#button-functionality}

该按钮用于启用 WPS、重置配置并发送邻居发现消息（MNDP）。

### WPS 模式 {#wps-mode}

如果按钮按下时间少于 5 秒，则启用 WPS 模式。如果成功连接到接入点，则保存 Woobm 工作站配置并覆盖旧数据。

### 重置配置 {#reset-configuration}

要重置配置：

1. 将 Woobm 从 USB 端口拔出；
2. 按住按钮；
3. 在按住按钮的同时将 Woobm 接入 USB 端口；
4. 等待红色 LED 开始闪烁；
5. 松开按钮。

设备已重置为默认配置。

### 邻居消息 {#neighbor-message}

邻居消息每分钟自动发送一次。要手动发送消息，请按住按钮至少 5 秒，直到 LED 停止闪烁。

## 规格 {#specifications}

| 参数 | 值 |
| --- | --- |
| **产品代码** | Woobm-USB |
| **频率** | 2.4 GHz |
| **无线标准** | 802.11b/g/n |
| **无线模式** | Access point、station、bridge |
| **接口** | USB 2.0 type-A |
| **电源** | 主机设备的 USB 端口 |
| **默认 IP 地址** | 192.168.4.1 |
| **默认 SSID** | WoobmAP |

有关该产品的更多信息、规格和图片，请访问产品页面：https://mikrotik.com/product/woobm

## 操作系统支持 {#operating-system-support}

该设备仅支持 Woobm 软件。可通过 Web 配置页面上传较新的 `.bin` 文件进行更新。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

| Model | FCCID |
| --- | --- |
| Woobm-USB | TV7WBM |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的间距。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电／电视技术人员以寻求帮助。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。

本设备符合 FCC 规则 Part 15 的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址或联合运行。

该设备作为 slave/MASTER 运行，工作在 2.4 GHz（2412-2472 MHz）频段。

**射频暴露信息：** 该 EUT 符合 IC RSS-102 中针对普通人群/不受控暴露限值的 SAR 要求，并已按照 IEEE 1528 规定的测量方法和程序进行测试。安装和操作本设备时，辐射体与人体之间应保持至少 20 cm 的距离。

## Innovation, Science and Economic Development Canada

| Model | IC |
| --- | --- |
| Woobm-USB | 7442A-WBM |

本设备符合 Industry Canada 免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备非预期操作的干扰。

本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**重要提示：射频辐射暴露。**
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。
本设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和使用本设备时，辐射体与身体任何部位之间应保持至少 20 cm 的距离。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

| Частотный диапазон | Мощность передатчика |
| --- | --- |
| 2412-2472 МГц | ≤100 мВт |

*Доступные частотные каналы могут различаться в зависимости от модели продукта и сертификации.

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

频率范围（最大输出功率）：2412-2472 MHz（30 dBm）。可用信道可能因型号和产品认证而异。

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 本设备或装置可能不会造成有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Робоча частота (Максимальна вихідна потужність): 2412-2472 МГц (20 дБм).

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

## CE Declaration of Conformity

![CE mark](/img/9239d51861d9ff00.webp)

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，Woobm-USB 符合 2014/53/EU 指令。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

### 频段使用条款 {#frequency-bands-terms-of-use}

| **频率范围（适用于相应型号）** | **所用信道** | **最大输出功率（EIRP）** | **限制** |
| --- | --- | --- | --- |
| 2412 - 2472 MHz | 1 - 13 | 20 dBm | 在欧盟所有成员国使用时不受任何限制 |

**客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装！**
