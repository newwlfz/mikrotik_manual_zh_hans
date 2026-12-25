---
title: "SXTsq-5axD"
slug: /sxtsq-5axd
source: https://manual.mikrotik.com/hardware/sxtsq-5axd
captured_at: '2026-12-24T07:49:32.659Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

![SXTsq-5axD](/img/001bb30d34312e04.jpg)

## [SXTsq 5 ax](https://mikrotik.com/product/sxtsq_5ax) (SXTsq-5axD)

紧凑型户外 Wi-Fi 6 CPE，配备强劲的 16 dBi 天线、AP 模式和多种安装方式，非常适合桅杆、立杆或屋顶部署。

## 安全警告

- 在对任何设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 将接入点安装到任何墙面的所有安装方法均须获得当地主管部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计为安装在室外的立杆上。开始安装前请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 仅使用制造商认可的电源和配件，这些均可在本产品的原包装中找到。
- 将系统连接到电源之前，请阅读安装说明。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的断开方式是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线设备必须由专业人员进行安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#safety-warnings}

- 打开以太网门。
- 使用以太网线将设备连接到随附的 PoE 供电器上的数据+供电端；
- 将 PoE 供电器的数据端连接到计算机；
- 将电源适配器连接到 PoE 供电器；
- 通过 **WebFig** 使用网页浏览器，或使用 https://mt.lv/winbox 处的 **WinBox** 工具配置设备。**提供多种配置方式以确保可访问性；**
- 打开 http://192.168.88.1 即可访问 **WebFig**；对于 **WinBox**，请下载该工具，转到 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，无密码（对于某些型号，请查看贴纸上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，然后在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 在“Quick Set”菜单中设置以下内容：选择您所在的国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。

## MikroTik 移动应用 {#quickstart}

使用 MikroTik 智能手机应用可在现场配置路由器，或为您的 MikroTik 家庭接入点应用最基本的初始设置。

![QR code for the MikroTik mobile app](/img/9bcba09a7b6a0d53.webp)

- 扫描二维码并选择所需操作系统。
- 安装并打开应用程序。
- 默认情况下，IP 地址和用户名已预先填入。
- 点击 Connect，通过无线网络建立与设备的连接。
- 选择 Quick setup，应用程序将通过几个简单步骤引导你完成所有基本配置设置。
- 可使用高级菜单全面配置所有必要设置。

## 配置 {#mikrotik-mobile-app}

设备预配置为无线客户端（CPE），只需选择要连接的 AP 并更改设备默认密码。可在默认加载的“Quick Set”选项卡中完成此操作。如果无法使用 IP 连接，可使用 WinBox 通过设备的 MAC 地址进行连接。
如需从网络启动设备，例如使用 MikroTik Netinstall，请在启动设备时按住 RESET 按钮，直到 LED 灯熄灭，随后设备将开始查找 Netinstall 服务器。
有关使用 RouterOS 和连接此设备的更多信息，请参阅文档：https://mt.lv/help
## 安装 {#configuration}

本设备的 IP 防护等级为 IP55。在室外安装时，请确保所有电缆开口朝向下方。建议使用 POE 注入器并正确接地。使用和安装本设备时，请注意最大允许暴露量（MPE）安全距离：辐射体与身体之间至少保持 20 cm。

![Cube 60G ac back with three mounting slots marked by arrows](/img/c5e03fa807689f16.webp)

设备附带一个金属安装环，可用于设备背面的三个安装槽之一。

- 使用十字螺丝刀拧松金属环。
- 将金属环的一端穿入三个安装槽中最方便的一个。
- 将设备放置在要安装的杆上。
- 将安装环的松散端滑回其闭合锁扣，并使用螺丝刀拧紧。
- 随附的环形安装座可安装于直径 3-7 cm 的杆上。
建议使用扎带将以太网线缆固定在杆上。固定点与设备的距离约为 30 cm。
作为附加选项，可使用可单独获取的“quickMOUNT-X”安装支架，便于调节。产品页面：https://mikrotik.com/product/qm_x

![quickMOUNT PRO pole bracket](/img/8f9318498c6d2b23.webp)

![SXTsq-5axD mounted on a pole with the quickMOUNT-X bracket](/img/ea498c8ab83d7423.webp)

 专为 SQ 系列设计，支持在杆上进行垂直和水平调节。

## 供电 {#powering}

SXTsq-5axD 可通过无源 PoE 注入器接受 12-28 V DC ⎓ 供电（随附一个电源和一个 PoE 注入器），最大负载功耗最高 6 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 PoE+DATA 端口。
- 将本地网络 (LAN) 的以太网线连接到 PoE 适配器。
- 将电源线连接到适配器，然后将电源线插入电源插座。

## 扩展槽和端口 {#extension-slots-and-ports}

- 1 个 10/100/1000 Mbit 以太网口，支持自动纠正交叉/直连网线（Auto MDI/X），因此可以使用直连网线或交叉网线连接到其他网络设备。
- 1 个集成无线模块，工作于 5 GHz，支持 802.11a/n/ac/ax 协议，天线增益为 16 dBi。

## Reset 按钮 {#reset-button}

`reset` 按钮有三种功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，松开按钮即可重置 RouterOS 配置（共 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开即可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（共 10 秒）。
- 或者在启动期间按住此按钮，直到 LED 灯开始闪烁，继续按住按钮直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（约 15-20 秒）。
无论使用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 引导程序。这对 RouterBOOT 调试和恢复非常有用。

## 接地 {#grounding}

设备带有接地连接（标记为 ⏚），应将其连接到设备所在塔架或建筑物的接地装置。这样做可大幅降低静电放电和雷击造成损坏的风险。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

- 欧盟/美国开关电源 24V DC ⎓，0.38 A，9 W
- 带屏蔽连接器的 PoE 注入器/千兆 PoE 注入器。
- SUS304 软管卡箍（十字槽型；夹紧直径范围 30-70 mm）。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
