---
title: "PWR-LINE PRO"
slug: /pwr-line-pro
source: https://manual.mikrotik.com/hardware/pwr-line-pro
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/pwr-line-pro-b39d52dd4aa1401f19356f246ce9479e.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![PWR-LINE PRO](/img/c6317f884010cbd7.webp)

## [PWR-LINE PRO](https://mikrotik.com/product/pl7510gi) (PL7510Gi)

PWR-LINE PRO 是一款电力线适配器，适用于信号或网线无法到达的场所。它使用 HomePlug AV 2 标准，通过常规电气布线建立以太网连接，并支持 802.1q。其速率最高可达 600 Mbit/s，而早期 PWR-LINE 型号为 100 Mbit/s，并向后兼容 PL64xx 和 PL74xx 系列。它没有需要配置的系统软件，开箱即用。完整规格和宣传手册请参阅 [PWR-LINE PRO 产品页面](https://mikrotik.com/product/pl7510gi)。

## 安全警告 {#safety-warnings}

- 在处理任何 MikroTik 设备之前，应了解电气电路的相关危险，并熟悉防止事故的标准做法。
- 本设备应由经过培训且具备资质的人员按照本安装说明进行安装。安装人员负责确保设备的安装符合当地和国家的电气规范。
- 请勿尝试拆卸、维修或改装设备。
- 仅使用制造商认可且可在本产品原包装中找到的电源和配件。
- 本产品仅限室内安装。请使本产品远离水、火、潮湿或高温环境。
- 插座应安装在设备附近，且应便于插拔。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备出现故障，请断开其电源。最快的方法是拔下电源插座上的适配器。

## 快速入门 {#quickstart}

1. 将一台 PWR-LINE PRO 设备插入电源插座；
2. 将 MikroTik 路由器的一个 LAN 端口连接到 PWR-LINE PRO 的以太网端口；
3. 将另一台 PWR-LINE PRO 设备（或任何其他兼容设备）插入同一电路中的任意位置；
4. 使用同步按钮连接设备，本地网络将自动扩展，详情请参阅 [PWR connection button](./hardware/pwr-line-pro/#pwr-connection-button-sync)；
5. 以太网端口支持 PoE-out，默认关闭。如需为另一台 MikroTik 设备供电，可通过 PoE 开关启用，详情请参阅 [PoE switch](./hardware/pwr-line-pro/#poe-switch)。

要达到完整的 600 Mbit/s 速率，电源插座必须接地。位于不同电相位上的设备之间无法互相连接。

## 安装 {#mounting}

PWR-LINE PRO 可使用随附的四颗螺丝安装在墙面上：

1. 使用 PH2 螺丝刀拆下固定顶盖的中心螺丝；
2. 在墙面上所需位置标出四个螺丝孔；
3. 用 5 mm 钻头钻出膨胀管孔，必要时轻敲插入膨胀管；
4. 安装 PWR-LINE PRO，合上顶盖，并以 0.5-0.7 Nm 的力度拧紧中心螺丝；
5. 将随附的 3M 贴纸贴在顶盖中心螺丝上。

![PWR-LINE PRO housing with a screw in a recess marked by an arrow](/img/6b90a23121ae4347.webp)

## 供电 {#powering}

设备通过所插入的墙壁插座取电：

- AC input 100-240 V.

最大负载下的功耗可达 5 W，启用 PoE-out 时可达 14 W。

## PoE output

以太网端口提供无源 PoE-out，用于为另一台 MikroTik 设备供电。该输出默认关闭，低压限流为 350 mA，最大总输出为 350 mA。将 PoE 开关置于 ON 位置即可启用。

:::warning
启用 PoE-out 之前，请检查受电设备的输入功率额定值。适配器仅提供有限的 350 mA。
:::

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个千兆以太网端口，支持被动 PoE-out（默认关闭）。

## 按钮和 LED 灯 {#buttons-and-led-lights}

### PWR 连接按钮（同步） {#pwr-connection-button-sync}

![PWR-LINE PRO connectors: power socket and Ethernet port, arrow at the sync button](/img/894ee9f81b48c6fb.webp)

- 按住 0.5-3 秒。设备会尝试与另一台 PWR-LINE PRO 设备通信 120 秒。琥珀色 LED 闪烁表示处于搜索模式。在另一台 PWR 设备上执行相同操作，使两者同步。再次按下按钮可取消搜索。
- 按住 5-8 秒。设备会生成新的安全密钥。使用此操作可将 PWR-LINE PRO 设备从现有 PWR 网络中移除。
- 按住 10-15 秒。重置所有与 PWR 相关的设置。
- 如果配对失败，按住同步按钮 5-8 秒以生成新的网络密钥，然后再次尝试配对，按住 0.5-3 秒。

### LED lights

![PWR-LINE PRO indicator panel with LEDs numbered 1 to 4 and the PoE ON slot numbered 5](/img/87211f2b58117550.webp)

- 蓝色 LED 表示设备已通电。
- 琥珀色 LED 表示设备已配对。琥珀色 LED 闪烁表示处于搜索模式，可通过 sync 按钮激活。
- 绿色 LED 表示以太网端口已连接。
- 红色 LED 表示 PoE 已启用。

### PoE switch

PoE 开关默认处于 OFF 状态。使用标准圆珠笔更改其位置。红灯表示 PoE 已启用。

## 配件 {#accessories}

该包装包含以下配件：

- K-62 紧固套件；
- IEC C5 电源线。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | PL7510Gi |
| **AC input range** | 100-240 V |
| **PLC chipset** | QCA7550 |
| **10/100/1000 Ethernet ports** | 1 |
| **PoE-out** | Passive PoE, low voltage current limit 350 mA |
| **Max total out** | 350 mA |
| **Max power consumption** | 14 W |
| **Max power consumption without attachments** | 5 W |
| **Operating temperature** | -40 °C to +60 °C |
| **Max data rate** | Up to 600 Mbit/s |

有关该产品的详细信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/pl7510gi

## 操作系统支持 {#operating-system-support}

PWR-LINE PRO 没有自己的操作系统，也无需配置。它在主机设备上显示为以太网接口。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限制。这些限制旨在为住宅安装环境提供合理的有害干扰防护。

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成了有害干扰（可通过关闭再打开设备来确定），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座上。
- 咨询经销商或经验丰富的无线电/电视技术人员以寻求帮助。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。操作须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外操作的干扰。

注意：本设备的测试是在外围设备使用屏蔽电缆的条件下进行的。为确保合规，本设备必须使用屏蔽电缆。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。操作须满足以下两个条件：(1) 本设备不得产生干扰；(2) 本设备必须接受任何干扰，包括可能导致本设备意外操作的干扰。

本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

本设备的运行须满足以下两个条件：

- 本设备或装置可能不会造成有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。

制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA，Brivibas gatve 214i Riga, Latvia, LV1039。

欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products
