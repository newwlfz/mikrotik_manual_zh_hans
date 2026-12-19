---
title: "CCR2004-1G-2XS-PCIe"
slug: /ccr2004-1g-2xs-pcie
source: https://manual.mikrotik.com/hardware/ccr2004-1g-2xs-pcie
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ccr2004-1g-2xs-pcie-a17f56c03d56c6d54f791c4f10dc0f0a.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![CCR2004-1G-2XS-PCIe](/img/d6a158969481e5d2.jpg)

## [CCR2004-1G-2XS-PCIe](https://mikrotik.com/product/ccr2004_1g_2xs_pcie)

一款智能 PCIe 网络接口卡，可为服务器添加功能完备的路由器能力。如果你想节省服务器机房空间，这是创建 25 Gigabit 网络的智能而简便的方式！完整规格和产品手册请参阅 [CCR2004-1G-2XS-PCIe 产品页面](https://mikrotik.com/product/ccr2004_1g_2xs_pcie)。

## 安全警告 {#safety-warnings}

- 操作任何设备前，应了解电气电路的相关危险，并熟悉预防事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计用于机架式安装。开始安装前请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能对人员造成危险并损坏系统。
- 本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件，可在本产品的原始包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 用户有责任遵守当地国家法规。所有 MikroTik 设备必须由专业人员安装。
- 本产品为 A 类产品。在居住环境中，本产品可能会造成无线电干扰，此时用户可能需要采取适当措施。

## 快速入门 {#quickstart}

- 将设备插入计算机的 PCIe 插槽；
- 开启计算机；
- 使用 WinBox 配置工具 https://mt.lv/winbox 进行配置。打开 **Neighbors** 选项卡，并使用 MAC 地址连接到设备；
- 用户名：**admin**，默认无密码（对于某些型号，请查看贴纸上的用户名和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分查找所需的软件包；
- 将下载的软件包上传到 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 供电 {#powering}

该设备通过 PCIe 供电，最大功耗为 29W。

## 配置 {#configuration}

默认情况下，PCIe 接口会显示为四个虚拟以太网接口。其中两个接口以直通模式连接到 25G SFP28 笼。其余两个虚拟 Ethernet-PCIe 接口与千兆以太网端口桥接，用于管理访问。

## 规格 {#specifications}

产品代码 CCR2004-1G-2XS-PCIe
CPU AL32400 2 GHz
CPU 架构 ARM 64 位
CPU 核心数 4
内存大小 4 GB
内存类型 DDR4
存储 128 MB，NAND
1G 以太网端口数量 1
25G SFP28 端口数量 2
操作系统 RouterOS（License level 6）
尺寸 170 x 69 x 18 mm
工作温度 -20°C 至 +60°C
最大功耗 25 W

## Reset

![CCR2004-1G-2XS-PCIe card with a red arrow at the reset contact](/img/41f7dd6ead35bd0c.webp)

要将此设备重置为出厂设置，必须关闭 PC。

- 将金属物体插入重置孔，使其同时接触两侧的金属化边缘。
- 打开 PC 并按住螺丝刀，直到两个 25G SFP28 LED 开始闪烁红色，然后松开，即可重置 RouterOS 配置。
- 如果继续按住超过 5 秒、最多 20 秒，直到红色 LED 熄灭，则会使 RouterBOARD 查找 Netinstall 服务器。

## 包含的部件 {#included-parts}

![High bracket for the PCIe card](/img/a0c855ba0573e499.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及更高版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

**该设备在 Linux（最低内核版本 5.15.25）和 RouterOS（最低版本 7.x）下均受支持，但在 Windows 下无法被识别。**

https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net.git/commit/?id=bf8e59fd315f

![Electric shock hazard warning symbol](/img/9451b2eb2e7bf01c.webp)

## 安全须知 {#safety-notice}

触电危险。本设备仅限经过培训的人员进行维修。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请了解将设备妥善运送至所在地区指定处置场所的相关流程。

### Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 A 类数字设备的限值要求。这些限值旨在为商业安装环境提供合理保护，防止有害干扰。

本设备会产生、使用并可能辐射射频能量，如果未按照使用说明书安装和使用，可能对无线电通信造成有害干扰。在居民区使用本设备很可能造成有害干扰，此时用户须自行承担费用来纠正该干扰。

FCC 警告：未经合规责任方明确批准的任何变更或改装，都可能导致用户失去操作本设备的权限。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

注意：本设备已在外围设备上使用屏蔽电缆进行测试。必须使用屏蔽电缆连接本设备，以确保合规。

### Innovation, Science and Economic Development Canada

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 标准的免许可发射器/接收器。操作须符合以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes : 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 A 类数字设备符合加拿大 ICES-003。

Cet appareil numérique de la classe [A] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (A) / NMB-003 (A)

### UKCA marking

![UKCA mark](/img/387853c20d5a4c82.gif)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу.

![EAC conformity mark](/img/984ad54320693690.webp)

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

本设备或装置可能不会造成有害干扰，并且。
本设备必须接受任何干扰，包括可能导致其非预期操作的干扰。

制造商：MikroTikls SIA, Unijas iela 2, Riga, LV-1039, Latvia.

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA，Unijas iela 2，Riga，Latvia，LV1039。

The full text of the EU Declaration of Conformity is available at the following internet address: https://mikrotik.com/products
