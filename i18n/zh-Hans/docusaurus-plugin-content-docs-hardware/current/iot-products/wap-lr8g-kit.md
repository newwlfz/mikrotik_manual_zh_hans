---
title: "wAP LR8G kit"
slug: /wap-lr8g-kit
source: https://manual.mikrotik.com/hardware/wap-lr8g-kit
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:58:53.778Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/wap-lr8g-kit-082b4c6bbfcc22f5e953fc4f95bdcc16.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![wAP LR8G kit](/img/60cdc678c8e04a3d.jpg)

## [wAP LR8G kit](https://mikrotik.com/product/wap_lr8g_kit) (RBwAPR-2nD&R11e-LR8G)

wAP 是一款小型防风雨设备，内置 LR8 卡，可将 UDP 数据包转发至所选服务器。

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

- 确保 ISP 允许硬件变更，并会自动分配 IP 地址；
- 打开底部盖板；
- 将外置天线连接到 SMA 接口；
- 将设备连接到电源；
- 将 ISP 线缆连接到以太网端口；
- 在计算机上进入网络连接部分，找到名为 *"MikroTik-..."* 的无线网络。然后连接该网络（查看贴纸上的无线密码）；
- 使用移动应用通过无线网络进行配置。或者，使用 Web 浏览器通过 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。下载并打开 **WinBox**，然后选择 **Neighbors** 选项卡查找设备；
- 默认 IP 地址为 `192.168.88.1`。点击该 IP 地址。如果该 IP 不可用，请使用 **WinBox** 并通过 MAC 地址连接。用户名为“**admin**”，没有密码（部分型号请查看贴纸上的用户名和无线密码）；
- 点击“Check for updates”按钮，并将 RouterOS 更新到最新版本；
- 如需手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保最佳性能、稳定性和安全更新；
- 在 *"QuickSet"* 菜单中设置以下内容：选择国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码；
- 在产品标签上找到 *LR Gateway ID*，并在 Network Server 中注册。

![WinBox Quick Set with Country, Wi-Fi password, Check For Updates and system password fields circled](/img/8a33ad1fe4c43635.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

![wAP LR8G kit panel with Ethernet port, connector, LEDs, RESET and SIM, numbered 1 to 5](/img/9e7dc4a50f903d4e.webp)

- 10/100 以太网端口，支持自动交叉/直连网线校正（Auto MDI/X）。直通线或交叉线均可用于连接其他网络设备。
- 外部 SMA 天线连接器，已连接至用于 LoRa 频率的 LR8G 卡。
- 外部 SMA 天线连接器，已连接至用于 GPS 接收的 LR8G 卡。
- 指示设备电源状态的 LED。
- 指示无线网络活动的 LED。
- 车载连接器。引脚定义：A - 预留供将来使用（橙色），B - 预留供将来使用（蓝色），C - 接地（黑色），D – 电源输入（红色）。
- 带集成 LR8G 卡的 MiniPCIe 插槽。
- 集成无线模块，工作频率为 2.4 GHz，采用 802.11b/g/n 协议。
- SIM 插槽。

## 供电 {#powering}

设备可通过以下方式供电：

- 以太网端口支持无源 PoE 9-28 V DC ⎓。
- 直输电源插孔（外径 5.5 mm、内径 2 mm，母头，中心插针为正极）支持 9-28 V DC⎓。
- 汽车连接器 12-30 V DC⎓。
最大负载下的功耗可达 7 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 安装 {#mounting}

该设备可采用多种方式安装：立杆、墙面、天花板，或放置在包装内随附的专用 MikroTik 固定座中。包装内还包含钻孔模板和详细的安装说明，可帮助您安装以太网线缆并将其固定到天花板或墙面。钢制支架用于放置在吊顶板的另一侧，另配有两颗螺钉和墙壁锚栓。用于立杆安装的扎带或钢制卡箍。

该设备的 IP 防护等级为 IP54。室外安装时，请确保所有线缆开口朝下。建议使用 POE 注入器，并使用 Cat6 屏蔽线缆进行正确接地。使用和安装该设备时，请注意最大允许暴露量（MPE）安全距离，辐射器与身体之间至少保持 20 cm。

安装在桅杆或立杆上：

建议使用电工胶带增加材料之间的摩擦力。

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](/img/b21639053eb61552.webp)

- 将塑料扎带穿过孔安装到钢制支架上。
- 将支架安装到设备上。
- 用螺钉固定。
- 将设备安装到立杆或桅杆上并调整对齐。
- 将以太网线穿过开口并连接到以太网端口。
- 合上底部卡扣并用螺钉固定。

建议使用扎带将以太网线固定在立杆上。与设备的距离约为 30 cm。

将设备安装到墙上：

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](/img/42ebcb18fdb0e686.webp)

- 使用随附的模板标记钻孔位置。如有需要，同时标记以太网线缆的孔位。根据设备的最终安装方式进行对齐。
- 根据需要插入膨胀管，具体取决于墙体结构和材质。
- 将随附的钢制支架放置在墙上。
- 使用螺丝将其固定到位。
- 将以太网线缆穿过开口，并连接到以太网端口。
- 将设备安装到钢制支架上。
- 使用螺丝将其固定到位。
- 闭合底部锁扣。

避免将设备安装在低矮的地面位置，否则将无法安装并合上底部卡扣。

吸顶安装：

![wAP 60G ceiling mounting diagram with numbered steps for the bracket and screws](/img/35cd19164cabfd89.webp)

包装中随附一个专用支架，用于安装到吊顶上。该支架由两部分组成，分别固定在吊顶板的两侧。

- 使用模板标记孔位。
- 将两个安装支架放在标记位置上。
- 用螺丝将它们固定在一起。
- 如果安装在墙面上，按相同方式继续组装。

- 将以太网线从开口穿出，并连接到以太网端口。
- 将设备安装到钢制支架上。
- 用螺丝将其固定到位。
- 关闭底部锁扣。

## 底部盖板 {#bottom-lid}

- 底盖通过防脱螺钉固定到位。

![wAP LR2 kit case with an arrow at the bottom lid](/img/0d1777eb306bd477.webp)

- 使用 Torx T20 螺丝刀拧松该螺钉，但不要将其完全拆下。

![wAP LR2 kit bottom lid with the captive Torx screw](/img/fda7738b33a2c690.webp)

- 朝背离设备的方向拉动盖板，将其取下。

![wAP LR8G kit with the bottom lid sliding off](/img/d57e2bacdcc55d28.webp)

- Reassemble.

## 配置 {#configuration}

要设置 LR 的配置，请连接设备并使用 Web 浏览器登录，或使用移动应用程序。按以下两个简单步骤操作：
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

- 在上一窗口中选择 Device 选项卡。
- 双击或轻触该行以进行配置。
- 在下拉菜单中选择之前输入的网络。
- 点击 Enable 按钮以启用网关。
- 点击 OK 保存。
- 配置完成。
有关 LoRa 设置的更多详细信息，请参阅此处的指南。

配置示例（适用于使用 The Things Stack 服务器的 UDP 和 LNS 场景）可在此处找到。

建议在 QuickSet 菜单中点击“Check for updates”按钮，因为将 RouterOS 软件更新到最新版本可确保最佳性能和稳定性。对于无线型号，请确保已选择设备将使用的国家或地区，以符合当地法规。
RouterOS 除了本文档所述内容外，还包含许多配置选项。建议从此处开始熟悉这些功能：https://mt.lv/help 如果无法进行 IP 连接，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自 Internet 端口的所有访问均被阻止）。
出于恢复目的，可启动设备进行重新安装。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 单击 Connect，通过无线网络连接到设备。
- 选择 Quick setup，应用程序将通过几个简单步骤引导您完成所有基本配置设置。
- 可使用高级菜单完整配置所有必要设置。

## 天线使用 {#antenna-usage}

建议使用外接天线，可单独购买，例如我们的“LoRa omni antenna”。该天线配有立杆安装座和线缆，可直接与 LR 卡配合使用：https://mikrotik.com/product/868_omni_antenna
底部盖板下方的 SMA 连接器已连接到 LR 卡，可直接使用。有关如何取下盖板，请参阅相应章节。

连接或断开天线时，请确保设备已关闭！

**内置天线** 2 dBi 可用于到网关距离小于 1km 的场景。默认情况下，天线未连接到卡上！要使用内置天线：

- 打开底部舱门（参见“”）。

![wAP LR8G kit with the screw removed to open the case](/img/7202d8bf8949c9a8.webp)

- 使用 PH2 螺丝刀卸下螺钉。
- 向相反方向滑动上壳和底壳，将其拆开。

![wAP LR8G kit with the board sliding out of the upper case](/img/a69174da52b6ff73.webp)

- 找到内置天线线缆，将其连接到 LR 卡（标有“RFIO”的连接器）：

![R11e-LR G card with the cable on the RFIO connector and the GPS connector circled](/img/c4167491c5efb2f9.webp)

- 另一个连接器（标注为“GPS”）用于连接 GPS 天线。
- 重组。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 开机期间按住此按钮，直到 LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 引导程序。适用于 RouterBOOT 调试和恢复。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- 欧盟/美国开关电源 24 V ⎓、0.8 A、19.2 W、85.3 %、VI，线缆：150 cm Hor CMC。
- WAP 桌面支架。
- WAP 室外外壳支架 AL，白色。
- POE 注入器线缆。
- 线缆（H4130-04PDB000R 3 mm 2x2P Housing）至（StripJacket 5 cm+WireEnd Strip/Tin 1 cm）24 AWG。
- 喉箍，35-70 mm，W4。
- K-52 紧固套件。
- WAP-drill-template，纸质手册。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本列在 `/system resource` 中。其他操作系统尚未经过测试。
RouterOS 对 LR 的支持仅限于 MikroTik LR 卡，不支持第三方 Lora 卡。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
