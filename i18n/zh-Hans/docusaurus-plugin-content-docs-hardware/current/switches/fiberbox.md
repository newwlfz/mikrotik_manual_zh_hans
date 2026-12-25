---
title: "FiberBox"
slug: /fiberbox
source: https://manual.mikrotik.com/hardware/fiberbox
captured_at: '2026-12-24T07:49:32.659Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

## FiberBox (CRS105-5S-FB)

![FiberBox (CRS105-5S-FB) outdoor enclosure, front view](/img/9bbf101a7bc9df03.jpg)

Fiberbox 是一款配备五个 SFP 端口的室外交换机，适用于距离限制普通以太网电缆使用的场所。该设备具有防风雨设计，随附软管卡箍和扎带，可直接安装在高杆和铁塔上。完整规格和手册请参阅 [FiberBox 产品页面](https://mikrotik.com/product/fiberbox)。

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

![FiberBox with the cover open, showing the SFP ports and board](/img/0a5239f68824311b.webp)

默认配置利用交换芯片功能来配置非管理型交换机。所有以太网端口均添加到交换机分组中，默认 IP 地址为 192.168.88.1/24。

- 首次连接必须通过以太网线并使用 MikroTik WinBox 工具完成。
- 使用 WinBox 从任意端口连接到默认 IP 地址 192.168.88.1，用户名为 admin 且密码为空；设备已设置为交换机（对于某些型号，请查看贴纸上的用户密码和无线密码）。
- 建议单击“检查更新”按钮，并将系统软件更新到最新版本，以确保最佳性能和稳定性。
- 设置密码以保护设备安全。

## 安装 {#mounting}

建议为设备使用 Cat6 屏蔽线缆。

使用钢制卡箍从设备背面穿引。

![FiberBox rear with the pole mounting plate, for the steel clamp](/img/034816fd335cc080.webp)

将其安装到杆上，拧紧固定。

![FiberBox mounted on a pole](/img/9db87c984f147b03.webp)

## 供电 {#powering}

该设备支持以下供电方式：

- 直接输入电源（外径 5.5 mm、内径 2 mm，母头，中心针为正极）接受 DC ⎓ 9-30 V DC；
该设备在最大负载下的功耗最高为 11 W。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还包含许多配置选项。建议从此处开始熟悉可用选项：CRS3xx 和 CSS3xx 系列手册。初始连接必须通过以太网线并使用 MikroTik WinBox 工具完成。应使用 WinBox 从任意端口连接到默认 IP 地址 192.168.88.1，用户名为 admin，密码为空。
出于恢复目的，可以通过网络重新安装设备，请参阅 MikroTik 有线接口兼容性。使用带有独立 SFP+ 笼的设备时，仍不建议将 S+RJ10 收发器相邻部署。请每隔一个接口使用 S+RJ10，以避免收发器过热及由此可能引发的不可预测行为。
操作系统支持

设备支持 RouterOS v6。具体的出厂安装版本号显示在 RouterOS 菜单 /system resource 中。其他操作系统尚未测试。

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

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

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
