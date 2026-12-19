---
title: "PWR-LINE"
slug: /pwr-line
source: https://manual.mikrotik.com/hardware/pwr-line
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/pwr-line-26e90d94e90ff534db30648ef364a446.pdf" target="_blank" rel="noopener">PDF 文件</a>。

:::info[本文内容]

- **[PWR-LINE EU](https://mikrotik.com/product/pwr_line_eu)**（PL7400），Type C 电源插头
- **[PWR-LINE US](https://mikrotik.com/product/pwr_line_us)**（PL6400），Type A 电源插头
:::

![PWR-LINE](/img/edf3c57522595fc4.webp)

PWR-LINE 是一款内置 USB 线缆并支持 PWR-LINE 的电源适配器，适用于带有 microUSB 端口的 MikroTik 产品，例如 hAP mini 或 hAP lite。将其插入电源插座并将 USB 线缆连接到设备供电后，它会通过常规电气布线，使用 HomePlug AV 标准与场所内较远处的另一台兼容 PWR-LINE 的设备建立以太网连接。可以安装更多 PWR-LINE 设备来进一步扩展网络。

## 安全警告 {#safety-warnings}

- 在对任何 MikroTik 设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本设备须由经过培训且具备资质的人员按照这些安装说明进行安装。安装人员负责确保设备的安装符合当地和国家电气规范。
- 请勿尝试拆卸、维修或改装设备。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 插座应安装在设备附近，且应便于插拔。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将适配器从电源插座中拔出。

## 快速入门 {#quickstart}

1. 将一台 PWR-LINE 设备插入电源插座；
2. 将内置 USB 线缆连接到受支持的 MikroTik 路由器的 microUSB 端口；
3. 将另一台 PWR-LINE 设备（或任何其他兼容设备）插入同一电路中的任意位置；
4. 使用 sync 按钮连接设备，本地网络即会自动扩展，详情请参阅 [PWR connection button](./hardware/pwr-line/#pwr-connection-button-sync)；
5. 该设备会在路由器配置接口中显示为一个额外的 Ethernet 接口。

请等待连接建立。位于不同电相位上的设备无法相互连接。

## 供电 {#powering}

设备直接从所插入的 100-230 V ~ 50/60 Hz 墙壁插座取电。最大负载下的功耗可达 5 W。

连接速率最高限制为 100 Mbit/s。

## 按钮和跳线 {#buttons-and-jumpers}

### PWR 连接按钮（sync） {#pwr-connection-button-sync}

- 按住 0.5-3 秒。设备会尝试与其他 PWR-LINE 设备通信 120 秒。橙色 LED 闪烁表示处于搜索模式。在另一台 PWR 设备上执行相同操作，使它们同步。再次按下按钮可取消搜索。
- 按住 5-8 秒。设备会生成新的安全密钥。使用此操作可将 PWR-LINE 设备从现有 PWR 网络中移除。
- 按住 10-15 秒。重置所有与 PWR 相关的设置。

## 规格 {#specifications}

| Parameter | PWR-LINE EU | PWR-LINE US |
| --- | --- | --- |
| **Product code** | PL7400 | PL6400 |
| **Power plug** | Type C | Type A |
| **AC input range** | 100-240 V | 100-240 V |
| **PLC chipset** | AR7420 | QCA6410 |
| **Operating temperature** | -20 °C to +60 °C | -20 °C to +60 °C |
| **Max data rate** | 100 Mbit/s | 100 Mbit/s |

有关本产品的更多信息、规格和图片，请访问以下网页：https://mikrotik.com/product/pwr_line_eu 和 https://mikrotik.com/product/pwr_line_us

## 操作系统支持 {#operating-system-support}

PWR-LINE 适配器没有独立的操作系统，也无需配置。它在主机设备上显示为一个以太网接口。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅环境中的安装提供合理的有害干扰防护。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来确定），建议用户尝试采取以下措施之一来消除干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的间距。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电／电视技术人员以寻求帮助。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。

本设备符合 FCC 规则 Part 15 的规定。操作须满足以下两个条件：（1）本设备不得造成有害干扰；（2）本设备必须接受任何接收到的干扰，包括可能导致非预期操作的干扰。本设备及其天线不得与其他任何天线或发射器共址或联合运行。

## Innovation, Science and Economic Development Canada

本设备符合 Industry Canada 免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备非预期操作的干扰。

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

制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia.

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

Manufacturer: MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.
制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039.

欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products
