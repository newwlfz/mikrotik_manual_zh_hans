---
title: "hEX S"
slug: /hex-s
source: https://manual.mikrotik.com/hardware/hex-s
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:06:23.892Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/hex-s-dba12f5dc574053224161edaf266f7f9.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![hEX S](/img/fb8d9c844c5d465f.jpg)

## [hEX S](https://mikrotik.com/product/hex_s) (RB760iGS)

hEX S 是一款六端口有线千兆路由器，配备 SFP 端口和 PoE 输出。完整规格和宣传册请参阅 [hEX S 产品页面](https://mikrotik.com/product/hex_s)。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解电气电路涉及的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备仅供室内使用，可放置在平整表面上或安装在墙壁上。开始安装前，请仔细阅读安装说明。使用错误的硬件或未遵循正确的操作步骤，可能导致人员处于危险情况并使系统损坏。
- 使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商认可的电源和配件，这些物品可在本产品的原始包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因设备的不当使用而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备都必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 Internet 网线连接到标有“Internet”的两个端口之一，具体取决于使用 SFP 模块还是以太网；
- 选择供电方案，请参阅 [供电](./hardware/hex-s/#powering) 部分了解可选方案；
- 如果不使用 PoE，请连接直连输入电源插孔以启动设备；
- 将本地网络计算机连接到端口 2-5；
- 将计算机的 IP 配置设置为自动（DHCP）；
- 应通过网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**提供多种配置方法，以确保可访问性；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果 IP 地址不可用，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。继续使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（或者，对于某些型号，请查看贴纸上的用户名和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内，可放置在平整表面上或安装在墙上。安装孔位于设备底部，螺钉未包含在包装内。4x25 mm 的螺钉可良好适配；视墙体结构而定，如有需要可使用 6x30 mm 的膨胀管和 6 mm 钻头。

在墙上安装时，确保线缆引入方向朝下。使用 Cat6 屏蔽线缆。本设备的 IP 等级为 IPX0。

## 配置 {#configuration}

RouterOS 除了本文档中描述的内容外，还包含许多配置选项。建议先阅读 [RouterOS 文档](https://mt.lv/help)，以熟悉各项功能。如果无法建立 IP 连接，可以使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被阻止）。为了恢复目的，可以从网络引导设备，请参阅 [Reset 按钮](./hardware/hex-s/#reset-button)。

## 供电 {#powering}

设备可通过电源插孔或第一个以太网端口供电：

- 直流电源插孔（外径 5.5mm、内径 2mm，母头，中心正极）接受 DC ⎓ 12-57 V。
- 第一个以太网端口接受 DC ⎓ 12-57 V 范围内的无源或 802.3af/at Power over Ethernet 供电。

该设备在无外接附件、最大负载下的功耗最高为 6 W。使用 802.3af/at 为该设备供电时，建议不要使用接地，以获得最佳兼容性。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

将设备上的以太网线连接到 PoE 适配器的 PoE 端口；
将以太网线从 LAN 连接到 PoE 适配器的 LAN 端口，注意数据与电力流向的箭头标识；
将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

- 五个独立的 10/100/1000 千兆以太网端口，支持自动交叉/直通网线校正（Auto MDI/X），因此可使用直通线或交叉线连接其他网络设备。
- 一个 SFP 模块插槽，支持 1.25G 模块。
- MicroSD 插槽，用于扩展内置存储。
- USB type-A。

## Reset 按钮 {#reset-button}

RouterBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 SFP LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 SFP LED 变为常亮绿色时松开按钮，清除所有配置并桥接所有接口。
- 当 SFP LED 熄灭（约 20 秒）后松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。

无论使用上述哪个选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 模式按钮 {#mode-button}

mode 按钮的操作可在 RouterOS 软件中配置，以执行任意用户提供的 RouterOS 脚本。也可禁用此按钮。mode 按钮可在 RouterOS 菜单 `/system routerboard mode-button` 中配置。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![Accessories: 24V 1.2A power adapter](/img/b2651c72328afb77.webp)

请参阅 [MikroTik SFP 模块兼容性表](./docs/wired-connections/mikrotik-wired-interface-compatibility/)。

## 规格 {#specifications}

如需了解此产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/hex_s

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

![FCC logo](/img/ce6fc3eb10b9a1e6.webp)

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。
本设备会产生、使用并可能辐射射频能量，如果未按说明安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和开启设备来判断），建议用户尝试采取以下措施之一来纠正干扰：

- 重新调整接收天线的方向或位置。
- 增大设备与接收器之间的距离。
- 将设备连接到与接收器所接电路不同的插座上。
- 向经销商或有经验的无线电/电视技术人员咨询。
FCC 警告：任何未经合规责任方明确批准的更改或修改，都可能导致用户失去操作本设备的权限。
本设备符合 FCC 规则第 15 部分的规定。其运行需满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受收到的任何干扰，包括可能导致意外运行的干扰。
注意：本设备已使用屏蔽线缆连接外围设备进行测试。为确保合规，必须使用屏蔽线缆连接本设备。

## Innovation, Science and Economic Development Canada

本设备符合加拿大工业部免许可 RSS 标准。其运行需满足以下两个条件：(1) 本设备不得造成干扰；(2) 本设备必须接受任何干扰，包括可能导致设备意外运行的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的相关 CNR 要求。其使用须满足以下两个条件：(1) 设备不得产生干扰；(2) 用户必须接受设备所承受的任何无线电干扰，即使该干扰可能影响设备的正常运行。

本 B 类数字设备符合加拿大 ICES-003 标准。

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

- 该设备可能不会产生有害干扰，并且
- 该设备必须接受任何干扰，包括可能导致其非预期运行的干扰。
制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products
