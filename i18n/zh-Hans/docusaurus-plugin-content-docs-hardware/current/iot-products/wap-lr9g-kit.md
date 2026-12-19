---
title: "wAP LR9G 套件"
slug: /wap-lr9g-kit
source: https://manual.mikrotik.com/hardware/wap-lr9g-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "wAP LR9G 套件"
---

本指南可下载为 <a href="/assets/files/wap-lr9g-kit-46c68ee366bf7ad6c33e4d51b7f68887.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![wAP LR9G kit](/img/0aea9ec376c42f87.jpg)

## [wAP LR9G kit](https://mikrotik.com/product/wap_lr9g_kit) (RBwAPR-2nD&R11e-LR9G)

wAP 是一款小型防风雨设备，集成 LR9 卡，用于将 UDP 数据包转发至所选服务器。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，应了解电路相关危险，并熟悉防止事故的标准操作规范。
- 本产品的最终处置应按照所有国家法律法规执行。
- 在任何墙面上安装接入点的所有安装方法均须获得当地主管部门认可。
- 设备安装必须符合当地和国家电气规范。
- 本产品设计用于室外立杆安装，也可在室内安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作规程，可能导致人员危险和系统损坏。
- 仅使用制造商认可且可在本产品原包装中找到的电源和配件。
- 将系统连接至电源前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、满足发射功率和布线要求，以及遵守动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员安装。
- 本设备为 A 类设备。在家庭环境中，本产品可能造成无线电干扰，此时用户可能需要采取适当措施。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 确保你的 ISP 允许硬件变更，并会自动分配 IP 地址；
- 打开底部盖板；
- 将外置天线连接到 SMA 接头；
- 将设备连接到电源；
- 将你的 ISP 线缆连接到以太网端口；
- 在计算机上转到网络连接部分，找到名为 *“MikroTik-...”* 的无线网络，然后连接到该网络（查看贴纸上的无线密码）；
- 使用移动应用通过无线网络进行配置。或者，通过 **WebFig** 使用 Web 浏览器，或使用 **WinBox** 配置工具 https://mt.lv/winbox。下载并打开 **WinBox**，然后选择 **Neighbors** 选项卡以查找设备；
- 默认 IP 地址为 `192.168.88.1`。单击该 IP 地址。如果该 IP 不可用，请使用 **WinBox** 并通过 MAC 地址连接。用户名为“**admin**”，没有密码（或者，对于某些型号，查看贴纸上的用户密码和无线密码）；
- 单击“Check for updates”按钮，并将 RouterOS 更新到最新版本；
- 要手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在 *“QuickSet”* 菜单中设置以下内容：选择你的国家，以应用国家法规设置；
- 在左侧字段中设置你的无线网络密码；
- 在底部字段中设置你的路由器密码；
- 在产品标签上找到 *LR Gateway ID*，并将其注册到你的 Network Server 中。

![WinBox Quick Set with Country, Wi-Fi password, Check For Updates and system password fields circled](/img/8a33ad1fe4c43635.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

![wAP LR8G kit panel with Ethernet port, connector, LEDs, RESET and SIM, numbered 1 to 5](/img/9e7dc4a50f903d4e.webp)

- 10/100 以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X）。可使用直通线或交叉线连接到其他网络设备。
- 外部 SMA 天线连接器，已连接到用于 LoRa 频率的 LR9G 卡。
- 外部 SMA 天线连接器，已连接到用于 GPS 接收的 LR9G 卡。
- 用于指示设备电源状态的 LED。
- 用于指示无线网络活动的 LED。
- 汽车连接器。引脚定义：A - 预留供将来使用（橙色），B - 预留供将来使用（蓝色），C - 接地（黑色），D – 电源输入（红色）。
- 带有集成 LR9G 卡的 MiniPCIe 插槽。
- 集成无线模块，工作于 2.4 GHz，采用 802.11b/g/n 协议。
- SIM 插槽。

## 供电 {#powering}

设备可通过以下方式供电：

- 以太网端口支持无源 PoE 9-28 V DC ⎓。
- 直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针插头）支持 9-28 V DC⎓。
- 汽车连接器 12-30 V DC⎓。
最大负载下的功耗可达 7 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

该设备有多种安装方式：立杆、壁挂、吸顶，或放置在随机附带的专用 MikroTik 支架中。包装内还包含带详细安装说明的钻孔模板，用于辅助以太网线缆的安装以及在天花板或墙壁上的固定。此外还配有可置于吊顶天花板另一侧的钢制支架、两颗螺钉和壁锚，以及用于立杆固定的扎带或钢制卡箍。

该设备的 IP 防护等级为 IP54。室外安装时，请确保所有线缆开口朝下。建议使用 POE 注入器，并使用 Cat6 屏蔽线缆进行正确接地。使用和安装该设备时，请注意最大允许暴露量（MPE）安全距离，辐射器与身体之间至少保持 20 cm。

安装到桅杆或立杆上：

建议使用电工胶带增加材料之间的摩擦力。

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](/img/b21639053eb61552.webp)

- 将塑料扎带穿过孔安装到钢制支架上。
- 将支架安装到设备上。
- 用螺钉固定。
- 将设备安装到立杆或桅杆上并校准对齐。
- 将以太网线缆穿过开口并连接到以太网端口。
- 合上底部卡扣并用螺钉固定。

建议使用扎带将以太网线缆固定到立杆上，距设备的距离约为 30 cm。

将设备安装到墙上：

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](/img/42ebcb18fdb0e686.webp)

- 使用随附的模板标记钻孔位置。如有需要，同时标记以太网线缆孔位。根据最终安装方式对齐。
- 如有需要，根据墙体结构和材质插入膨胀管。
- 将随附的钢制支架放在墙上。
- 使用螺钉将其固定到位。
- 将以太网线缆穿过开口，并连接到以太网端口。
- 将设备安装到钢制支架上。
- 使用螺钉将其固定到位。
- 合上底部锁扣。

避免将设备安装在低矮的地面位置，否则将无法安装并合上底部卡扣。

安装在天花板上：

![wAP 60G ceiling mounting diagram with numbered steps for the bracket and screws](/img/35cd19164cabfd89.webp)

包装中随附一个专用支架，用于安装到吊顶上。该支架由两部分组成，分别固定在吊顶板的两侧。

- 使用模板标记孔位。
- 将两个安装支架放在标记位置上。
- 用螺丝将它们固定在一起。
- 如果安装在墙面上，按相同方式继续组装。

- 将以太网线穿过开口，并连接到以太网端口。
- 将设备安装到钢制支架上。
- 用螺钉将其固定到位。
- 合上底部锁扣。

## 底部盖板 {#bottom-lid}

- 底部盖板由防脱落螺钉固定到位。

![wAP LR2 kit case with an arrow at the bottom lid](/img/0d1777eb306bd477.webp)

- 使用 Torx T20 螺丝刀拧松该螺钉，但不要将螺钉完全拆下。

![wAP LR2 kit bottom lid with the captive Torx screw](/img/fda7738b33a2c690.webp)

- 朝背离设备的方向拉动盖板，将其取下。

![wAP LR8G kit with the bottom lid sliding off](/img/d57e2bacdcc55d28.webp)

- Reassemble.

## 配置 {#configuration}

要设置 LR 的配置，请连接设备，并使用 Web 浏览器登录或使用移动应用。请按以下两个简单步骤操作：
**第一步：**

- 登录后默认选中 Quick Set，请切换到屏幕右侧的 WebFig。如果通过移动应用进行配置，则点击屏幕右侧的齿轮图标以打开高级菜单。
- 在左侧菜单中找到并选择“Lora”部分。
- 在新打开的窗口中选择 Servers 选项卡。
- 点击 + 添加新的服务器配置。
- 将出现一个新窗口，需要输入：
Name：（服务器名称）
Address：（服务器地址）
Up port：（通常为 1700）
Down port：（通常为 1700）

- 点击 OK 保存。
**第二步：**

- 在上一个窗口中选择 Device 选项卡。
- 双击或轻触该行进行配置。
- 在下拉菜单中选择之前输入的网络。
- 单击 Enable 按钮以启用网关。
- 单击 OK 保存。
- 配置完成。
有关 LoRa 设置的更详细信息，请参阅此处的指南。

可在找到包含 UDP 和 LNS 两种场景以及 The Things Stack 服务器的配置示例。

建议在 QuickSet 菜单中单击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备使用所在的国家/地区，以符合当地法规。
除本文档所述内容外，RouterOS 还包含许多配置选项。建议从此处开始，以熟悉各项功能：https://mt.lv/help 如果无法使用 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址（默认情况下，Internet 端口的所有访问均被阻止）。
如需恢复，可启动设备进行重新安装。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名将已预先填入。
- 点击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将在几个简单步骤中引导你完成所有基本配置设置。
- 可通过高级菜单完整配置所有必要设置。

## 天线使用 {#antenna-usage}

建议使用外置天线；该天线可单独购买，例如我们的“LoRa omni antenna”。该天线配有抱杆安装件和可随时与 LR 卡配合使用的线缆 - https://mikrotik.com/product/915_omni_antenna
位于底部盖板下方的 SMA 连接器已连接到 LR 卡，可直接使用。关于如何拆卸盖板，请参阅相关章节。

请在设备关闭时连接和断开天线！

**内置天线** 2 dBi 可用于到网关距离小于 1 km 的部署。默认情况下，天线未连接到卡！如需使用内置天线：

- 打开底部舱门（见“”）。

![wAP LR8G kit with the screw removed to open the case](/img/7202d8bf8949c9a8.webp)

- 使用 PH2 螺丝刀拆下螺钉。
- 将上壳与底壳向相反方向滑动，使其分离。

![wAP LR8G kit with the board sliding out of the upper case](/img/a69174da52b6ff73.webp)

- 找到内置天线线缆，并将其连接到 LR 卡（标有 “RFIO” 的连接器）：

![R11e-LR G card with the cable on the RFIO connector and the GPS connector circled](/img/c4167491c5efb2f9.webp)

- 另一个连接器（标记为“GPS”）用于连接 GPS 天线。
- 重组。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开按钮以开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开按钮，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论采用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 引导程序。该功能适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- EU/US 开关电源 24 V ⎓，0.8 A，19.2 W，85.3 %，VI，线缆：150 cm Hor CMC。
- WAP 桌面支架。
- WAP 户外外壳支架 AL，白色。
- PoE 注入器线缆。
- 线缆（H4130-04PDB000R 3 mm 2x2P Housing）至（StripJacket 5 cm+WireEnd Strip/Tin 1 cm）24 AWG。
- 软管卡箍，35-70 mm，W4。
- K-52 紧固套件。
- WAP-drill-template，纸质宣传册。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本列于 `/system resource` 中。其他操作系统尚未经过测试。
RouterOS 的 LR 支持仅限于 MikroTik LR 卡，不支持第三方 Lora 卡。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
