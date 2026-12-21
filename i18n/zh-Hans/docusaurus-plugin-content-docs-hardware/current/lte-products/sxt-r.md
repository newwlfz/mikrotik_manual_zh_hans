---
title: "SXT R"
slug: /sxt-r
source: https://manual.mikrotik.com/hardware/sxt-r
captured_at: '2026-12-21T07:33:13.116Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![SXT R](/img/c940bb43baa154ad.webp)

## [SXT R](https://mikrotik.com/product/sxt_r) (RBSXTR)

SXT R 不配备调制解调器，内置 LTE 天线，带有两个支持 MDI-X 自动检测的 10/100 以太网接口。设备提供两个 micro SIM 卡插槽，用于在不同移动网络运营商之间切换。完整规格和宣传册请参阅 [SXT R 产品页面](https://mikrotik.com/product/sxt_r)。

## 安全警告 {#safety-warnings}

- 在操作任何设备之前，应了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律和法规。
- 将接入点安装到任何墙面的所有安装方法均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于室外立杆安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能对人身造成危险并损坏系统。
- 仅使用制造商认可的电源和附件，这些可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与人体、职业用户或公众的距离不得小于 45 厘米。

## 首次使用 {#first-use}

- 打开底部盖板。
- 将所需卡安装到 miniPCIe 插槽中，请参阅段落（链接）。
- 将 micro-SIM 卡插入 micro-SIM 插槽（SIM A 插槽为默认插槽）。
- 将设备连接到电源（参见“SXT kit-series#Powering”）。
- 设备通电且 PC 连接到设备后，打开 http://192.168.88.1

 在 Web 浏览器或 WinBox 中开始配置（部分型号请查看贴纸上的用户和无线密码）。

- 用户名：a*dmin*，默认没有密码，将自动登录到 Quick Set 界面。
- 应选择右侧的“Check for updates”按钮，并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。必须具有互联网连接和有效的 SIM 卡。
- 如需手动更新设备，请访问我们的网页，将最新的（MIPSBE）软件包下载到 PC。
- 打开 Web 浏览器或 WinBox，将软件包上传到 Files 菜单，然后重启设备。
- 在右侧底部的“Password”字段中设置路由器密码，并在“Confirm Password”字段中重复输入，下次登录时将使用该密码。
- 选择“Apply Configuration”保存更改。

## 扩展槽和端口 {#extension-slots-and-ports}

- 两个 10/100 以太网端口，支持自动交叉/直通线缆校正（Auto MDI/X）。可使用直通或交叉线缆连接其他网络设备。
- MiniPCIe 插槽和两个 SIM 插槽（不能单独使用），用于配合 3G/4G/LTE 调制解调器使用。
- 按下 Mode 按钮时，可运行任意脚本。

## 供电 {#powering}

设备通过以太网端口 ETH1 接受 18-57 V DC 被动供电和 802.3af/at PoE 供电。包装内含 24 V 适配器和被动 PoE 注入器。未连接附件时功耗最高为 6 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 POE 适配器的 POE 端口。
- 将以太网线从 LAN 连接到 POE 适配器的 LAN 端口，注意箭头所示的数据和供电方向。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 配置 {#configuration}

登录后，应在 QuickSet 菜单中选择“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保获得最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从这里开始熟悉这些功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
为便于恢复，可以从网络启动设备，请参阅相关章节。

## MiniPCIe 插槽使用 {#minipcie-slot-usage}

此 SXT 版本未预装调制解调器。要安装模块，需要拆下塑料顶盖，并将 PCB 板从底壳中取出。安装 miniPCIe 模块应由合格人员完成，处理电气设备时请遵循安全预防措施：

![SXT R with numbered arrows on the case, plus inset photos of the latch and a miniPCIe module](/img/c8f7fd233b164227.webp)

- 拆包及操作电气元件时，使用腕部接地带，以避免静电放电（ESD）损坏。
- 拆卸顶盖时，将塑料工具插入六个孔中的任意一个，稍微向侧面转动并小心撬动，使顶盖略微从固定位置松开。
- 沿周围继续操作，直到所有卡扣均松开。
- 向上提起顶盖将其拆下。
- 此时可接触到 PCB 上侧和天线，拆下两个黑色软垫以接触 PCB 固定座。
- 将两个塑料固定座向相反方向推，使 PCB 板从原位松开。
- 拆下 PCB 板，小心将其抬起并放在防静电垫上。
- 找到 PCB 底部的 mini PCIe 插槽，并拆下两个出厂时安装的螺丝。
- 将随附的厚导热垫贴到卡上。
- 将卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 和卡之间。
- 使用之前拆下的两个螺丝将卡固定到位。
- 将灰色 uFL 连接器连接到调制解调器的 MAIN 天线连接器，将黑色线缆连接到辅助（或 AUX）连接器。使用硅橡胶将线缆固定到位。
- 将较薄的导热垫贴到卡的顶部。
- 按相反顺序重新组装。
将设备重新插入外壳后，将移动运营商的 SIM 卡滑入 SIM 卡槽，芯片朝下。

## 安装 {#mounting}

SXT 设计为可安装在杆上，包装内含安装支架和钢制卡箍。

![SXT on a pole with mounting bracket and steel clamp, numbered arrows 1 to 5 and a down arrow](/img/6a16db5b9e901d59.webp)

- 将卡扣朝前，把安装支架滑入外壳底部的导轨，直到卡扣卡入到位。
- 将夹箍穿过支架上的开口。
- 将设备固定到立杆上，使以太网端口朝下。
- 对齐完成后，使用 PH2 螺丝刀拧紧环。
- 使用扎带将以太网线缆固定在立杆上，固定点距设备不足 1 米，以免线缆从端口被拉出。
- 检查安装角度和位置。
在户外安装时，确保所有线缆开口朝下。使用 POE 注入器并正确接地；本设备在端口盖下方配有专门设计的接地连接器。建议使用 Cat5/6 线缆。本设备的 IP 防护等级为 IP54。
SXT 设备带有一扇滑动门，以太网端口和复位按钮位于门后。还可以使用随附螺丝孔中的螺丝将门固定关闭。
同时使用两个以太网端口时，请务必在塑料门上切出更宽的线缆开口。可使用钳子撕掉保护线缆开口的塑料片。关闭塑料门时，请施加压力，直到其“咔哒”一声卡入到位。
*本设备的安装和配置应由合格人员完成。*

## 接地 {#grounding}

安装基础设施（塔和桅杆）以及路由器本身必须正确接地。设备在机箱门后设有接地线固定螺丝。将接地线连接到接地螺丝，然后将接地线的另一端连接到已接地的桅杆。这样可以大幅降低 ESD 和雷击损坏的风险。

## LED 指示灯 {#led-indicators}

- 电源 LED 表示设备正在通过 ETH1 端口接收电源。
- LTE LED 表示设备当前已连接到蜂窝塔。
- LTE 信号 LED 显示蜂窝信号的强度。
- PoE LED 表示 ETH2 端口当前正在通过 PoE 为另一台设备供电。

## Reset 按钮 {#reset-button}

routerBOOT 复位按钮具有以下功能。按住按钮并接通电源，然后：

- 当绿色 LED 开始闪烁时松开按钮，将 RouterOS 配置重置为默认值。
- 当 LED 变为绿色常亮时松开按钮，清除所有配置和默认值。
- 当 LED 熄灭后（约 20 秒）松开按钮，使设备查找 Netinstall 服务器（通过网络重新安装 RouterOS 时需要）。
无论使用上述哪个选项，如果在设备通电前按住按钮，系统将加载备份 RouterBOOT 加载程序。适用于 RouterBOOT 调试和恢复。

## 模式按钮 {#mode-button}

模式按钮的操作可以通过 RouterOS 软件进行配置，以执行任意用户提供的 RouterOS 脚本。你也可以禁用此按钮。模式按钮可在 RouterOS 菜单 `/system routerboard mode-button` 中配置。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![SXT R accessories: two metal rings, PoE injector, K-LHG kit and 24V 1.2A power adapter](/img/cf6d48ddc802bec5.webp)

## 规格 {#specifications}

有关此产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/sxt_r

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## SIM 卡槽使用 {#sim-slot-usage}

![Three SIM cards: small card in an adapter, micro SIM with a check mark, large card with a cross](/img/a0db691ac4861274.webp)

SIM 卡槽设计用于 Micro SIM 卡。

Nano SIM 卡厚度各不相同，不建议使用转接卡套。

250

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。

## Federal Communication Commission Interference Statement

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

本设备符合 Industry Canada 免许可 RSS 标准。操作须满足以下两个条件：（1）本设备不得造成干扰；（2）本设备必须接受任何干扰，包括可能导致本设备非预期操作的干扰。
本设备符合加拿大工业部适用于免许可无线电设备的 CNR。本设备的使用须满足以下两个条件：（1）本设备不得产生干扰，且（2）本设备用户必须接受所受到的任何无线电干扰，即使该干扰可能影响其正常运行。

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

## 乌克兰国家通信与信息化监管委员会{#the-national-commission-for-the-state-regulation-of-communications-and-informatization-by-ukraine}

制造商：MikroTikls SIA，Brivibas gatve 214i，里加，拉脱维亚，LV1039。

Справжнім MikroTikls SIA заявляє, що маршрутизатор відповідає основним вимогам та іншим відповідним положенням директиви 2014/53/EC, а також суттєвим вимогам Технічного регламенту радіообладнання, затвердженого постановою Кабінету Міністрів України від 24 травня 2017 року № 355.

Для експлуатації в Україні необхідно отримати дозвіл на експлуатацію у порядку, затвердженому рішенням НКРЗІ від 01.11.2012 № 559, зареєстрованому в Міністерстві юстиції України 03.01.2013 за № 57/22589.

### CE Declaration of Conformity

制造商：MikroTikls SIA, Brivibas gatve 214i Riga, Latvia, LV1039。

Mikrotīkls SIA 特此声明，无线电设备类型 RBSXTR 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下互联网地址获取：https://mikrotik.com/products
