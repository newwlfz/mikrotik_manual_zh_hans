---
title: "LHGG LTE7 kit"
slug: /lhgg-lte7-kit
source: https://manual.mikrotik.com/hardware/lhgg-lte7-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:57:25.311Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LHGG LTE7 kit](/img/7168997f2c51455b.webp)

## [LHGG LTE7 kit](https://mikrotik.com/product/lhgg_lte7) (LHGGR&R11e-LTE7)

全新 LHGG LTE7 套件将广受欢迎的 LTE6 型号升级为 CAT7 调制解调器，上传速度翻倍，同时保留了久经考验的 17 dBi 远距离天线和坚固的栅格设计，而价格则显著更优。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。有关完整规格和宣传册，请参阅 [LHGG LTE7 kit 产品页面](https://mikrotik.com/product/lhgg_lte7)。
- 本产品的最终处置应遵守所有国家法律和法规。
- 将接入点安装到任何墙面上的所有安装方法均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于安装在室外的立杆上。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作流程，可能导致人员面临危险情况并使系统损坏。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不发生事故或损坏。请谨慎使用本产品，风险自负！
- 如果设备发生故障，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家的法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。
- 这是 A 类设备。在家庭环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当的措施。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和运行距离您的身体、职业用户或公众不得小于 130 厘米。

## 规格 {#specifications}

| 参数 | 值 |
| --- | --- |
| 产品代码 | LHGGR&R11e-LTE7 |
| 架构 | ARM 64bit |
| CPU | 88F3720 |
| CPU 核心数 | 2 |
| CPU 标称频率 | 800 MHz |
| CPU 线程数 | 2 |
| RouterOS 许可证 | 3 |
| 操作系统 | RouterOS v7 |
| RAM 大小 | 256 MB |
| 存储大小 | 16 MB |
| 存储类型 | FLASH |
| MTBF | 约 200'000 小时（25°C 下） |
| 测试环境温度 | -40°C 至 70°C |
| **供电** | |
| DC 输入数量 | 1（PoE-IN） |
| 最大功耗 | 8 W |
| 不含附件的最大功耗 | 8 W |
| PoE 输入 | 802.3af/at |
| 散热类型 | 被动 |
| PoE 输入电压 | 12-57 V |
| **移动** | |
| 3G 类别 | R8（DL：42.2 Mbps；UL：5.76 Mbps） |
| 3G 频段 | 1（2100 MHz）、3（1800 MHz）、5（850 MHz）、8（900 MHz） |
| LTE 类别 | 7（DL：300 Mbps；UL：100 Mbps） |
| MIMO 下行 | 2x2 |
| MIMO 上行 | 1x1 |
| LTE FDD 频段 | 1（2100 MHz）、3（1800 MHz）、5（850 MHz）、7（2600 MHz）、8（900 MHz）、20（800 MHz）、28（700 MHz） |
| LTE TDD 频段 | 38（2600 MHz）、40（2300 MHz）、41（2500 MHz） |
| TAC | 35312597 |
| **以太网** | |
| 10/100/1000 以太网端口 | 1 |
| **外设** | |
| SIM 卡槽数量 | 1 个调制解调器（Micro SIM） |
| MiniPCI-e 插槽 | 1 |
| **其他** | |
| 模式按钮 | 是 |
| **认证与批准** | |
| 认证 | CE、EAC、ROHS |
| IP | 54 |

## 快速入门 {#quickstart}

- 打开以太网端口盖；
- 将 Micro SIM 卡插入插槽，芯片朝上；
- 用以太网线将设备连接到随附 PoE 注入器的数据+供电端；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 使用 Web 浏览器通过 WebFig 或 WinBox 工具配置设备，WinBox 下载地址为 https://mt.lv/winbox；提供多种配置方式以确保可访问性；
- 打开 http://192.168.188.1 访问 WebFig；使用 WinBox 时，请下载该工具，进入 Neighbors 选项卡并选择 MAC 地址。用户名为“admin”，无密码（某些型号请在贴纸上查看用户和无线密码）；
- 如果移动网络运营商要求，输入 PIN 码；
- 选择“Check for updates”按钮，将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡，并保持互联网连接正常；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 外壳组装 {#case-assembly}

- 将两条支腿分别滑入 LHG 外壳两侧进行安装；两条支腿不同，不能互换（观察产品时，使以太网端口盖朝向您，标有 R 的支腿位于右侧，标有 L 的支腿位于左侧）。
- 将组装好的 LHG 设备卡入网格的适当中心位置。
- 使用随附的两颗自攻螺钉固定两条支腿（PH2 十字螺丝刀）。
包装中还包含接地线连接器和 5 度角适配器，便于向上或向下调节倾斜角度。

## 打开外壳盖 {#opening-the-case-cover}

可选 - 如需使用 miniPCIe 插槽，需要打开设备顶盖。开盖工具可使用大号一字螺丝刀或一枚小硬币。开盖时务必极其小心，因为卡扣开启不当可能会将其折断！
*本设备的安装和配置应由具备资质的人员完成。*
按以下步骤操作：

![LHG case cover opening in four steps with a screwdriver in the slots](/img/82b7fa2a4a679f2f.webp)

掀起顶盖时还需注意，切勿使用尖锐物体强行撬开。

## miniPCIe 插槽使用 {#minipcie-slot-usage}

该设备配有 miniPCIe 插槽，并且已安装 LTE7 调制解调器。提供一个 SIM 插槽，供 miniPCIe 调制解调器配合使用。该 SIM 插槽不可单独使用。
更换 miniPCIe 模块应由具备资质的人员完成，处理电气设备时请遵循安全预防措施：

- 拆包和处理电子元件时，请使用腕部接地腕带，以避免静电放电（ESD）损坏；
- 按之前的说明打开上盖；
![LHG 套件板上的 miniPCIe 区域，带有编号箭头 4、5、6 和 8](/img/3ce4a8956b2c2a41.webp)
- 天线位于 PCB 下方；
- 在 PCB 上找到 miniPCIe 插槽，并拆下两个出厂时固定的螺钉；
- 将随附的厚导热垫贴到扩展卡上，然后将扩展卡安装到 miniPCIe 插槽中，使导热垫位于 PCB 与扩展卡之间；
- 插入所需的扩展卡；
- 使用之前拆下的两个螺钉将扩展卡固定到位；
- 将灰色 uFL 接头连接到调制解调器的 MAIN 天线接头，将黑色线缆连接到辅助（AUX）接头；
- 将较薄的导热垫贴到扩展卡顶部；
- 重新组装。
重新组装后，将移动运营商的 SIM 卡滑入 SIM 插槽，芯片朝上，如图所示端口标签。该插槽支持 MicroSIM（3FF）。

## 供电 {#powering}

该设备可通过 12-57 V 802.3af/at 电源以及 Passive PoE 注入器供电（随附一个电源和一个 PoE 注入器）。
最大功耗 8 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线从本地网络 (LAN) 连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

![LHG dish mounted on a pole with metal rings and numbered arrows, with a close-up of the mounting slot](/img/819eccc51163cf32.webp)

- 将随附的金属安装环滑入天线盘背面的两个插槽中。
- 将设备安装到立柱上，使以太网端口朝下。
- 使用 PH2 螺丝刀拧紧安装环。
- 用扎带将以太网线缆固定在立柱上，距离设备不超过 1 米，以免线缆从端口被拉出。
- 检查安装角度和位置。
- 可选：如有需要，可在安装设备之前，将随附的 5 度调节适配器插入安装环所在的顶部或底部插槽。这样在将设备紧固到垂直立柱上时，可额外形成向上或向下的角度。
- 将 5 度角度适配器插入其中一个插槽，然后重新安装设备。
 在户外安装时，确保所有线缆开口均朝下。使用 POE 注入器并正确接地，本设备在端口盖下方配有专门设计的接地连接器。建议使用屏蔽 Cat5/6 线缆。本设备的 IP 防护等级为 IP54。
*警告！本设备的安装和操作应确保设备与人体之间至少保持 120 cm 的距离。在住宅环境中操作本设备可能造成无线电干扰。*

## 配置 {#configuration}

登录后，请在 QuickSet 菜单中选择“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始，熟悉各种可用选项：https://mt.lv/help 如果无法建立 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。

## 配件 {#accessories}

包装中包含以下随设备附带的配件和部件：

- 24V 0.8A 电源适配器；
- 千兆 PoE 注入器；
- Hose clamp 2；
- K-LHG 螺丝套件。

## 扩展槽和端口 {#extension-slots-and-ports}

![LHGG LTE6 kit connector area with Gigabit Ethernet and SIM slot labelled](/img/67b78179c3a03815.webp)

- 1 个千兆以太网端口，支持自动交叉/直连线缆校正（Auto MDI/X）。可使用直通线或交叉线连接其他网络设备。以太网端口支持由 PoE 供电器提供 12-57 V DC 供电。
- 带 LTE7 调制解调器的 MiniPCIe 插槽。
- SIM 插槽（不可单独使用）。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 开始闪烁，松开按钮即可重置 RouterOS 配置（总计 5 秒）；
- 继续按住 5 秒，LED 常亮，此时松开可开启 CAP 模式。设备将开始寻找 CAPsMAN 服务器（总计 10 秒）；
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 寻找 Netinstall 服务器（总计 15 秒）；
无论使用上述哪种方式，如果在设备通电之前按下按钮，系统将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## 模式按钮 {#mode-button}

模式按钮的操作可通过 RouterOS 软件配置，以执行任意用户提供的 RouterOS 脚本。也可以禁用此按钮。可在 RouterOS 菜单 /system routerboard mode-button 中配置模式按钮。

## 随附部件 {#included-parts}

- 24V 0.8A 电源适配器
- 千兆 PoE 供电器
- 软管卡箍 2
- K-LHG 螺钉套件

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。
