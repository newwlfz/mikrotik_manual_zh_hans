---
title: "wAP LTE kit (2024)"
slug: /wap-lte-kit-2024
source: https://manual.mikrotik.com/hardware/wap-lte-kit-2024
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T21:27:17.997Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![wAP LTE kit (2024)](/img/24902baaeda47684.jpg)

## [wAP LTE kit (2024)](https://mikrotik.com/product/wap_lte_kit) (RBwAPR-2nD&EC200A-EU)

## 安全警告 {#safety-warnings}

- 在处理任何设备之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。有关完整规格和手册，请参阅 [wAP LTE kit (2024) 产品页面](https://mikrotik.com/product/wap_lte_kit)。
- 本产品的最终处置应遵守所有国家法律法规。
- 在任意墙面上安装接入点的所有安装方式均须获得当地主管部门的认可。
- 设备的安装必须符合当地和国家电气规范。
- 本产品设计用于户外立杆安装，但也可在室内安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确步骤，可能导致人员危险和系统损坏。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 在将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备故障时，请断开电源。最快的方法是从电源插座中拔下电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员进行安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 打开底部盖板；
- 将 mini SIM 卡插入卡槽；
- 使用以太网线将设备连接至随附 PoE 供电器的 *"data+power"* 端；
- 将 PoE 供电器的数据端连接至计算机；
- 将电源适配器连接至 PoE 供电器。详情请参阅相关章节；
- 在计算机上进入网络连接部分，找到名为 "*MikroTik-...*" 的无线网络，然后连接到该网络（请查看贴纸上的无线密码）；
- 应通过无线网络使用移动应用程序进行配置，也可以使用 **WinBox** 配置工具 https://mt.lv/winbox。下载并打开 **WinBox**，选择 **Neighbors** 选项卡以查找设备；
- 选择 MAC 地址。用户名为 "**admin**"，没有密码（部分型号请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在 "Downloads" 部分找到所需的软件包；
- 将下载的软件包上传到 **WinBox** 的 **Files** 菜单，然后重启设备。将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 在 **QuickSet** 菜单中进行以下设置：选择您的国家/地区，以应用国家/地区法规设置；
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

该设备可通过多种方式安装：壁挂、吸顶、抱杆，或放置到包装中随附的专用 MikroTik 固定座内。包装内随附带说明的钻孔模板，可帮助您安装以太网线缆并固定到天花板或墙面。包装内还包含用于放在吊顶板另一侧的钢制支架，以及两颗螺钉和墙用膨胀管。可使用扎带或钢制卡箍将设备固定到立杆上。
为防止底盖打开，可使用另一种螺钉。随附一颗 Torx T20 安全螺钉，供可选使用。使用随附的 L 形扳手将其固定到底盖。更换螺钉的详细说明位于包装内。

本设备的 IP 防护等级为 IP54。
户外安装时，确保所有线缆开口朝下。使用 PoE 注入器并正确接地。建议使用 Cat5/6 线缆。
使用和安装本设备时，请注意最大允许暴露（MPE）安全距离，辐射体与身体之间至少保持 35 cm。

**安装到桅杆或立杆上：**

![RBFTC11 pole mounting diagram with numbered steps 1 to 6 for bracket, clamps and lid](/img/b21639053eb61552.webp)

** 建议使用电工胶带以增加材料之间的摩擦力。*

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

- 直插式电源插孔（外径 5.5 mm、内径 2 mm，母头，正极插针）接受 9-30 V ⎓ DC；
- Ethernet 端口接受 802.3af/at PoE 9-30 V ⎓ DC。
最大负载下的功耗可达 7 W。将接地线连接到顶部盖板下方的螺丝上。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 使用以太网线将设备连接到随附 PoE 注入器的 *“data+power”* 端；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器。

## 扩展槽和端口 {#extension-slots-and-ports}

- 无线模块 2.4 GHz 802.11b/g/n。
- 1 个 10/100 以太网端口，支持自动交叉/直通线缆纠正（Auto MDI/X）。连接其他网络设备时，可使用直通线或交叉线。
- miniPCI-e 插槽，用于安装所需的调制解调器。

## 配置 {#configuration}

请选择“Check for updates”按钮，将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。RouterOS 除了本文档中描述的内容外，还包含许多配置选项。建议访问 RouterOS 文档页面以熟悉各种功能：https://mt.lv/help 如果无法建立 IP 连接，可使用 WinBox 工具 (https://mt.lv/winbox) 从局域网侧连接到设备的 MAC 地址（默认情况下，所有来自互联网端口的访问均被阻止）。
可以从网络引导设备，以便在需要恢复时重新安装 RouterOS。此操作可通过第一个以太网端口完成。具体操作方法请参见上文。

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮有三种功能：

- 启动时按住此按钮，直到 LED 开始闪烁，松开按钮即可重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可启用 CAP 模式。设备将开始查找 CAPsMAN 服务器（共 10 秒）。
- 按住 Reset 按钮并为设备通电（等待“USR”LED 闪烁后变为稳定“On”，当“USR”LED 变为“Off”时松开 Reset 按钮）——设备将以 bootp 模式启动，使用 Netinstall 重新安装 RouterOS。
无论采用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。适用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![wAP LTE kit accessories: power adapter, PoE injector, plastic zip ties, automotive adapter cable, desktop stand, mount bracket and thermal pad](/img/380d57f66f2d530a.webp)

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉所在地区将设备妥善运输至指定处置场所的相关流程。
