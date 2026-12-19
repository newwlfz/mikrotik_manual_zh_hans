---
title: "GPeRx4"
slug: /gperx4
source: https://manual.mikrotik.com/hardware/gperx4
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/gperx4-d94eb6a4a4f43c315a48ec3c209cdf44.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![GPeRx4](/img/9723c1c72c350da8.jpg)

## [GPeRx4](https://mikrotik.com/product/gperx4)

将单个高功率 PoE-out 端口拆分为多个标准 PoE 连接，使用紧凑且耐用的 GPeRx4。它可将单个 90 W PoE-out 端口拆分为三个 30 W PoE-out 端口，用于连接摄像头、接入点和其他设备，并通过 SwOS Lite 进行管理。各端口相互隔离，仅与第一个端口通信，因此该设备用作扩展器，而非传统交换机。完整规格和宣传册请参阅 [GPeRx4 产品页面](https://mikrotik.com/product/gperx4)。

## 安全警告 {#safety-warnings}

- 在处理任何 MikroTik 设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 仅使用制造商批准的电源和附件，这些电源和附件可在本产品的原包装中找到。
- 本设备应由经过培训的合格人员按照本安装说明进行安装。安装人员负责确保设备安装符合当地和国家的电气规范。请勿尝试拆卸、维修或改装设备。
- 本产品适用于户外。请在开始安装之前仔细阅读安装说明。如果未使用正确的硬件和配置，或未遵循正确的操作步骤，可能会对人员造成危险情况并对系统造成损坏。
- 我们无法保证不会因设备的不当使用而发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
- 如果设备发生故障，请断开其电源。最快的方法是拔下电源适配器与电源插座的连接。

## 快速入门 {#quickstart}

- 同时按下下壳两侧的按钮解锁外壳，然后取下盖板；
- 将线缆穿过外壳底部的橡胶密封圈；
- 将带供电的网络线缆连接到 PoE-in 以太网端口，并从 PoE-out 端口引出；
- 将线缆连接到下一台设备或另一台 GPeRx4；
- 在网页浏览器中打开 `http://192.168.88.1` 开始配置。默认用户名为“**admin**”，无密码；
- 设置密码以保护设备。

## 供电 {#powering}

该设备提供两种不同的供电方式：

- 第一个以太网端口为 PoE-in，支持 802.3bt，可接受 48-57 V DC；
- 双针连接器可接受 24-57 V DC。

可以通过双针连接器为另一个 GPeRx4 设备供电。将该设备连接到另一个 GPeRx4 设备的双针连接器，并在 SwOS Lite 系统中将“**Power I/O**”选项设置为“Output”。要启用此功能，该设备本身必须通过 PoE-in 供电。

:::warning
确保该设备的功耗不超过供电设备的输入供电能力，并考虑其当前负载。
:::

最大功耗为 115 W。Ether2 至 Ether4 提供 802.3af/at PoE-out，最大总输出为 2 A。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 **PoE + DATA** 端口；
- 将本地网络（LAN）的以太网线连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

连接两针连接器：

- 将正极导线连接到 + 插槽；
- 将负极导线连接到 - 插槽。

## 接地 {#grounding}

将接地导线连接到 RouterBOARD 的接地导线连接点。然后，将该导线连接到安装位置的基座，确保连接符合接地标准。M4 接地螺钉不包含在内。

## 安装 {#mounting}

该设备专为室外使用设计，防护等级为 IP68。可以使用设备安装支架上提供的螺孔将设备固定在立杆上。

使用 Cat5/6 线缆。

*该设备的安装和配置应由具备资质的人员完成。*

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个 PoE-in 802.3bt 千兆以太网端口；
- 3 个 PoE-out 802.3af/at 千兆以太网端口；
- 1 个双针连接器 DC 电源输入，24-57 V DC。

## LED status

设备的 LED 指示仅在打开机壳时可见：

- DC-in 状态 LED；
- DC-out 状态 LED；
- 以太网端口活动状态 LED；
- PoE-out 状态 LED。

## Reset 按钮 {#reset-button}

复位按钮位于面板上，打开外壳后即可使用。按住按钮，直到 DC-in LED 开始闪烁，然后松开按钮即可将配置恢复为默认。

## 配件 {#accessories}

包装内包含以下配件：

- 安装支架，附带螺钉和膨胀管。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | GPeRx4 (GPER14i) |
| **CPU nominal frequency** | 200 MHz |
| **Switch chip model** | 88E6341 |
| **Storage** | 64 KB, Flash |
| **PoE-in** | 802.3bt |
| **PoE-in input voltage** | 48-57 V |
| **Two-pin terminal input voltage** | 24-57 V |
| **PoE-out ports** | Ether2-Ether4, 802.3af/at |
| **Low voltage PoE-out current limit** | 0.7 A |
| **High voltage PoE-out current limit** | 0.6 A |
| **Max total out** | 2 A |
| **10/100/1000 Ethernet ports** | 4 |
| **1G Ethernet ports with PoE-out** | 3 |
| **Max power consumption** | 115 W |
| **Max power consumption without attachments** | 4 W |
| **Max power per PoE-out port** | 30 W |
| **Dimensions** | 280 × 75 × 70 mm |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP68 |

![GPeRx4 enclosure dimensions, height 280 mm](/img/38e5784c8f7d0478.webp)

![GPeRx4 enclosure with the direction arrow and width 75 mm](/img/e45facbeb60bb470.webp)

![GPeRx4 enclosure side view with dimensions 70 and 14.5 mm](/img/7b92052359fcdf3b.webp)

了解该产品、规格和图片的更多信息，请访问我们的网页：https://mikrotik.com/product/gperx4

## 配置 {#configuration}

本设备运行 SwOS Lite 操作系统。

- 将 PC 的 IP 设置为 `192.168.88.2/24`；
- 将 PC 连接到任意未使用的以太网端口；
- 在网页浏览器中打开 `http://192.168.88.1`。默认管理地址为 `192.168.88.1`，用户名为“**admin**”，无密码（部分型号请查看标签上的用户名和无线密码）；
- 从 https://mikrotik.com/download 下载最新版本的 SwOS Lite 软件；
- 在网页浏览器的“**Upgrade**”选项卡中上传该文件，升级完成后设备将重启；
- 设置密码以保障设备安全。

## 操作系统支持 {#operating-system-support}

该设备运行 SwOS Lite。出厂安装的版本列于 SwOS Lite Web 界面中。不支持其他操作系统。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

本设备已经过测试，符合 FCC 规则 Part 15 中 Class B 数字设备的限值要求。这些限值旨在为住宅环境中的安装提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，若未按照说明安装和使用，可能对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。若本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来确定），建议用户尝试采取以下一种或多种措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连接电路不同的插座。
- 咨询经销商或有经验的无线电/电视技术人员以寻求帮助。

FCC 警告：任何未经合规责任方明确批准的更改或修改，均可能导致用户丧失操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。操作须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受接收到的任何干扰，包括可能导致不正常操作的干扰。

注意：本设备已在屏蔽电缆条件下对周边设备进行了测试。为确保合规，必须使用屏蔽电缆连接本设备。

## Innovation, Science and Economic Development Canada

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须满足以下两个条件：(1) 本设备不得产生干扰。(2) 本设备必须接受任何干扰，包括可能导致设备不正常操作的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу.

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 本设备或装置可能不会造成有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。

制造商：MikroTikls SIA, Unijas iela 2, Riga, LV-1039, Latvia.

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products
