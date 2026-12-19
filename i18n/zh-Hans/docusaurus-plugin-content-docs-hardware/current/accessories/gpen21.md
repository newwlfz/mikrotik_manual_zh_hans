---
title: "GPEN21"
slug: /gpen21
source: https://manual.mikrotik.com/hardware/gpen21
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/gpen21-f11734562c252e75353ee732b1f4b616.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![GPEN21](/img/9c8119e8b8d823fd.jpg)

## [GPEN21](https://mikrotik.com/product/gpen21)

一款智能供电注入器，可作为先进的软件控制中继器使用。它通过 PoE 为上行链路设备供电，并提供接口管理与监控、GPEN 链路故障检测、VLAN 支持、SNMP 报告和基础流量整形功能。完整规格和宣传手册请参阅 [GPEN21 产品页面](https://mikrotik.com/product/gpen21)。

## 安全警告 {#safety-warnings}

- 在操作任何 MikroTik 设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。安装人员应熟悉网络结构、术语和概念。
- 本产品的最终处置应遵循所有国家的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品仅限室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和附件，这些附件可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因设备使用不当而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备出现故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 使用 PH2 螺丝刀卸下盖板螺丝并取下盖板；
- 钻孔，必要时插入膨胀管，然后用螺丝将设备固定到墙上；
- 插入连接至待供电设备的以太网线；
- 插入 GPEN21 的电源；
- 重新装上盖板，用螺丝固定，并用贴纸遮盖螺丝位置；
- 在网页浏览器中打开 `http://192.168.88.1` 开始配置。用户名为 “**admin**”，默认没有密码；
- 设置密码以保护设备。

## 供电 {#powering}

设备可通过直流电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）接入 12-57 V DC 电源，或通过以太网端口上的 PoE-in 供电。

最大功耗为 30 W，无外接附件时为 3 W。

## 电源输出 {#power-output}

设备支持位于盖板下方的以太网端口上的 PoE-out。可为支持通过以太网无源供电的 MikroTik 设备供电。Ether2 提供最高 57 V 的无源 PoE，低压电流限制为 850 mA，高压电流限制为 625 mA。

GPEN21 具有一个以太网端口和一个 SFP 端口，用于光纤连接。可使用 GPEN21 为上行至运营商的光模块供电，**或提供 PoE** 为上行至运营商的以太网链路供电（使用 GPeR 和/或 netPower 产品）。两者不能同时使用。

## 模式按钮 {#mode-button}

可在 RouterOS 中配置 mode button 以执行用户提供的脚本。也可以将其禁用。

## 安装 {#mounting}

**Step 1:**

- 使用 PH2 螺丝刀卸下外盖螺丝；
- 取下外盖以接触安装孔位。

**Step 2:**

- 使用钻头钻孔；
- 如有需要，插入膨胀胶塞；
- 将设备固定到墙上并用螺丝锁紧。

步骤 1。步骤 2。

![GPEN21 mounting steps 1 and 2 with numbered callouts for screws and wall holes](/img/c0ad2cbfa8e4ae4e.webp)

**Step 3:**

- 插入连接至待供电设备的以太网线缆；
- 插入 GPEN21 的电源；
- 出线方向的以太网线缆可经由位置 A 或 B 引导，通向墙内。

**Step 4:**

- 重新装上盖子；
- 用螺丝固定盖子；
- 使用贴纸遮盖螺丝位置。

![GPEN21 mounting steps 3 and 4 with numbered callouts for cable connection and cover](/img/72395d5cce047981.webp)

步骤 3。步骤 4。

墙面安装时，确保线缆进线口朝下。

## 复位按钮和备份固件 {#reset-button-and-backup-firmware}

GPEN21 内置备份 SwOS 固件，当标准固件损坏或升级失败时，可加载该固件：

- 设备启动时按住复位按钮数秒，将重置配置并加载备份固件。复位按钮位于前盖后方；
- 加载备份固件后，在 Web 浏览器中连接到 `192.168.88.1`（或从 DHCP server 租用的地址），并安装新的 SwOS 固件。

## 扩展槽和端口 {#extension-slots-and-ports}

- 两个 10/100/1000 以太网端口；
- 一个支持 PoE-out 的 1G 以太网端口；
- 一个 SFP 端口。

## 配件 {#accessories}

包装内包含以下配件：

- K-62 螺丝套件，其中包含四颗螺丝和膨胀管，用于壁挂安装。

可在 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表中检查 SFP 模块的兼容性。

## 规格 {#specifications}

| Parameter | Value |
| --- | --- |
| **Product code** | GPEN21 |
| **Switch chip model** | 88E6341 |
| **Operating system** | SwOS Lite |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **Input voltage** | 12-57 V, passive PoE or 802.3af/at |
| **DC jack input voltage** | 12-57 V |
| **PoE-in** | 802.3af/at |
| **PoE-in input voltage** | 12-57 V |
| **PoE-out ports** | Ether2 |
| **PoE out** | Passive PoE up to 57 V |
| **Low voltage PoE-out current limit** | 850 mA |
| **High voltage PoE-out current limit** | 625 mA |
| **Max total out** | 850 mA |
| **10/100/1000 Ethernet ports** | 2 |
| **1G Ethernet ports with PoE-out** | 1 |
| **SFP ports** | 1 |
| **Max power consumption** | 30 W |
| **Max power consumption without attachments** | 3 W |
| **Cooling type** | Passive |
| **Mode button** | Yes |
| **Operating temperature** | -20 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP20 |

有关本产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/gpen21

## 操作系统支持 {#operating-system-support}

该设备运行 SwOS Lite。出厂安装的版本列于 SwOS Lite Web 界面中。不支持其他操作系统。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

本设备已通过测试，符合 FCC 规则第 15 部分中对 B 类数字设备的限值要求。这些限值旨在为住宅环境安装提供合理保护，防止有害干扰。

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭再打开设备来确定），建议用户尝试采取以下措施之一来消除干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所连电路不同的插座上。
- 向经销商或有经验的无线电/电视技术人员咨询以寻求帮助。

**FCC 警告：** 任何未经合规责任方明确批准的变更或修改，均可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。操作须满足以下两个条件：(1) 本设备不得产生有害干扰；(2) 本设备必须接受收到的任何干扰，包括可能导致意外操作的干扰。

注意：本设备在测试时使用屏蔽电缆连接外围设备。使用本设备时必须使用屏蔽电缆，以确保合规。

## Innovation, Science and Economic Development Canada

本设备符合 Industry Canada 免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备非预期操作的干扰。

本设备符合加拿大工业部适用于免许可无线电设备的 CNR 要求。其运行须满足以下两个条件：（1）设备不得产生干扰；（2）设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响设备的正常运行。

此 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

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

- 本设备或装置可能不会造成有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。

制造商：MikroTikls SIA，Brivibas gatve 214i，Riga，LV-1039，Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products
