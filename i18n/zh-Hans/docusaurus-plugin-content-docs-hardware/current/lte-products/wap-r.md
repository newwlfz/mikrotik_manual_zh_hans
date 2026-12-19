---
title: "wAP R"
slug: /wap-r
source: https://manual.mikrotik.com/hardware/wap-r
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T21:27:17.997Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![wAP R](/img/1689ad1423778ed4.jpg)

## [wAP R](https://mikrotik.com/product/RBwAPR-2nD) (RBwAPR-2nD)

小型防风雨无线接入点，配备 LTE 天线和 miniPCI-e 插槽。完整规格和宣传册请参阅 [wAP R 产品页面](https://mikrotik.com/product/RBwAPR-2nD)。

## 安全警告 {#safety-warnings}

- 操作任何设备之前，都要了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家和地区的法律法规。
- 在任何墙面上安装接入点的所有安装方法均须获得当地主管部门认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计为在室外立杆上安装，但也可在室内安装。开始安装前请仔细阅读安装说明。使用错误的硬件和配置或未遵循正确步骤，可能导致人员处于危险境地并对系统造成损坏。
- 只能使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源之前，请阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择 (DFS) 要求。所有 MikroTik 无线设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 打开底盖；
- 将 SIM 卡插入卡槽；*注：设备不附带调制解调器；请在插入 SIM 卡前安装调制解调器。*
- 使用以太网电缆将设备连接到随附的 PoE 供电器；
- 将 PoE 供电器连接到计算机或网络交换机；
- 将电源适配器连接到 PoE 供电器。有关详细信息，请参阅相关章节；
- 在计算机上转到网络连接部分，找到名为“MikroTik-...”的无线网络。然后连接到该网络（请查看贴纸上的无线密码）；
- 使用移动应用通过无线网络进行配置。或者，使用网页浏览器通过 WebFig 或 WinBox 配置工具 https://mt.lv/winbox 进行配置。下载并打开 WinBox，然后选择“Neighbors”选项卡以查找设备；
- 默认 IP 地址为 192.168.88.1。选择该 IP 地址。如果该 IP 不可用，请使用 WinBox 并通过 MAC 地址进行连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 选择“Check for updates”按钮，并将 RouterOS 更新到最新版本；
- 要手动更新设备，请访问 mikrotik.com，选择型号，并在“Downloads”部分找到所需软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在“QuickSet”菜单中设置以下内容：选择所在国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## MikroTik 移动应用 {#mikrotik-mobile-app}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描 QR 码并选择首选操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 选择 Connect 以通过无线网络与设备建立连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导完成所有基本配置设置。
- 可通过高级菜单完整配置所有必要设置。

## 安装 {#mounting}

本设备可通过多种方式安装：墙壁、天花板、杆上，也可放置在包装内随附的专用 MikroTik 固定座中。包装内包含带说明的钻孔模板，可帮助安装以太网电缆并将其固定到天花板或墙壁。包装内还包含一个钢制支架，用于放置在活动吊顶板的另一侧，以及两颗螺钉和墙壁锚栓。可使用扎带或钢制卡箍将设备固定到杆上。
可使用另一颗螺钉防止底盖打开。随附一颗 Torx T20 安全螺钉供可选使用。使用随附的 L 形扳手将其固定到底盖。更换螺钉的详细说明见包装内。

本设备的 IP 防护等级为 IP54。
在室外安装时，确保所有电缆开口朝下。使用 PoE 供电器并正确接地。建议使用 Cat5/6 电缆。
使用和安装本设备时，请注意最大允许暴露量（MPE）安全距离，辐射体与身体之间至少保持 35 cm。

**安装到桅杆或立杆上：**

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](/img/b21639053eb61552.webp)

** 建议使用电工胶带增加材料之间的摩擦力。

- 将塑料扎带穿过孔洞，固定到钢制支架上。
- 将支架安装到设备上。
- 用螺钉将其紧固。
- 将设备安装到立杆或桅杆上并调整对齐。
- 将以太网线穿过开口，连接到以太网端口。
- 合上底部锁扣，并用螺钉固定。

![Note](/img/89a51fc3d8a42270.webp)

 建议使用扎带将以太网线缆固定在立杆上，固定点距设备约 30 cm。

![wAP 60G wall mounting diagram with numbered steps 1 to 8 for bracket, screws, cable and lid](/img/42ebcb18fdb0e686.webp)

**将设备安装到墙上：**

- 使用随附的模板标记钻孔位置。如有需要，也为以太网线缆钻孔。按实际情况对齐，具体取决于设备最终的安装方式。
- 如需要，插入膨胀螺栓，具体取决于墙体结构和材质。
- 将随附的钢制支架放置在墙面上。
- 使用螺钉将其固定到位。
- 将以太网线缆穿过开口，并连接到以太网端口。
- 将设备安装到钢制支架上
- 用螺钉将其固定到位。
- 合上底部卡扣。

避免将设备安装在低矮位置，否则将无法安装并合上底部卡扣。**安装到天花板上：**

![wAP 60G ceiling mounting diagram with numbered steps for the bracket and screws](/img/35cd19164cabfd89.webp)

包装中随附一个专用支架，用于安装到吊顶上。该支架由两部分组成，分别固定在吊顶板的两侧。

- 使用模板标记孔位。
- 将两个安装支架放置在标记位置。
- 使用螺钉将它们固定在一起。
如果安装在墙上，请以相同方式继续组装。

- 将以太网线缆延伸穿过开口并连接到以太网端口。
- 将设备安装到钢制支架上。
- 用螺钉将其固定到位。
- 关闭底部卡扣。

## 底部盖板 {#bottom-lid}

- 底盖通过防脱螺钉固定到位。
- 使用 Philips PH2 螺丝刀拧松螺钉，但不要将其完全拆下。

![Bottom lid of the device with the retaining screw](/img/b67c9df3c35b1165.webp)

- 朝背离设备的方向拉动盖板，将其取下。

![Bottom lid sliding off the device, arrow shows the removal direction](/img/0430222d528f3356.webp)

- Reassemble.

## 供电 {#powering}

设备可通过电源插孔或以太网端口供电：

直接输入电源插孔（外径 5.5 mm、内径 2 mm，母头，中心正极插头）支持 9-30 V ⎓ DC；
以太网端口支持 Passive PoE-In（Mode B）9-30 V ⎓ DC。
最大负载下的功耗可达 6 W。将接地（大地）线连接到下部盖板下方的螺丝上。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将以太网线从设备连接到 PoE 适配器的 PoE+DATA 端口；
- 将以太网线从本地网络 (LAN) 连接到 PoE 适配器；
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

- 2.4 GHz 802.11b/g/n 无线模块。
- 1 个 10/100 以太网端口，支持自动交叉/直通线缆修正（Auto MDI/X）。连接其他网络设备时，可使用直通线缆或交叉线缆。
- miniPCI-e 插槽，用于安装所需的调制解调器。

## 配置 {#configuration}

应单击“Check for updates”按钮，并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。除本文档所述内容外，RouterOS 还包含许多配置选项。建议访问 RouterOS 文档页面以熟悉各种可用功能：https://mt.lv/help 如果 IP 连接不可用，可使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被阻止）。
可以从网络引导设备，以便在恢复时重新安装 RouterOS。该操作可通过第一个以太网端口完成。具体操作方法请参见上文。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备随后将查找 CAPsMAN 服务器（共 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（共 15 秒）。
无论使用上述哪种方式，如果在给设备通电之前按下按钮，系统将加载备份 RouterBOOT 加载器。适用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![wAP LTE kit accessories: power adapter, PoE injector, plastic zip ties, automotive adapter cable, desktop stand, mount bracket and thermal pad](/img/380d57f66f2d530a.webp)

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。
