---
title: "LHG-5axD"
slug: /lhg-5axd
source: https://manual.mikrotik.com/hardware/lhg-5axd
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:23:26.495Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![LHG-5axD](/img/2703f96e0e805ba3.jpg)

## [LHG 5 ax](https://mikrotik.com/product/lhg_5_ax) (LHG-5axD)

采用现代 Wi-Fi 6 性能、坚固设计和极具竞争力的价格的长距离室外 CPE。完整规格和宣传手册请参阅 [LHG-5axD 产品页面](https://mikrotik.com/product/lhg_5_ax)。

## 安全警告 {#safety-warnings}

- 操作任何设备前，请了解电路相关的危险，并熟悉防止事故的标准做法。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品设计用于户外杆式安装。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置或未遵循正确的操作流程，可能导致人员危险和系统损坏。
- 仅使用制造商批准且可在本产品原包装中找到的电源和附件。
- 将系统连接到电源前，请先阅读安装说明。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负！
- 设备发生故障时，请断开其电源。最快的方法是将电源插头从电源插座中拔出。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电设备必须由专业人员安装。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

- 为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请了解所在地区将设备运送至指定处置场所的正确流程。

## 组装与安装 {#assembly-and-mounting}

- 将两条支腿安装到 LHG 外壳上。
![LHG-5axD 正面，支腿和外壳处标有带编号的箭头](/img/d58c3d73abedbf96.webp)
- 将组装好的 LHG 设备卡入网格的相应位置。
- 用两颗自攻螺钉固定支腿（使用 PH2 十字螺丝刀）。
![LHG-5axD 支腿插槽，连接点处有红色箭头](/img/4333f6bb76f982d7.webp)

该设备设计为使用扎带或钢制卡箍固定在立杆上，如图所示。随附钢制卡箍的夹紧直径为 35 – 70 mm。

![LHG-5axD on a pole with two clamps, numbered arrows at the device, the pole and the clamps](/img/e29801f908debc24.webp)

- 将随附的钢制卡箍穿过设备。
- 将设备固定到立杆上。
- 对齐并拧紧卡箍以固定设备。可选：如有需要，可在安装设备前，将随附的 5 度调节适配器插入安装环所插入的顶部或底部插槽中。这样在将设备拧紧到垂直立杆上时，可额外形成向上或向下的角度。

![LHG-5axD mounting ring slot where the adapter is inserted, top or bottom](/img/0aaffeda7585ef66.webp)

该设备带有接地连接（标记为 ⏚），应将其连接到设备使用所在塔架或建筑物的接地装置。这可大幅降低静电放电和雷击损坏的风险。
警告！安装和操作本设备时，设备与人体之间应保持至少 40 cm 的距离。在住宅环境中操作本设备可能造成无线电干扰。

将以太网网线连接到门下方的以太网端口，并按图中所示沿支腿穿过：

![LHG-5axD rear with the cable running under the door and through the leg](/img/6a72f386ce5fdaa5.webp)

额外的安装支架可单独购买：

LHG mount

![LHG mount bracket with U bolt, nuts and screws](/img/89ac01f14397f7f4.webp)

solidMOUNT

![solidMOUNT bracket with U bolt, screws and hex key](/img/5b3e2f6bc7ad89e2.webp)

## 快速入门 {#quickstart}

- 使用以太网线将设备连接到随附 PoE 注入器的数据+供电端；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 使用 Web 浏览器通过 **WebFig** 或 **WinBox** 工具（https://mt.lv/winbox）配置设备。**提供多种配置方法，以确保可访问性；**
- 打开 http://192.168.88.1 访问 **WebFig**；对于 **WinBox**，请下载该工具，转到 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，无密码（或者，对于某些型号，请查看标签上的用户和无线密码）；
- 要手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 在“Quick Set”菜单中设置以下内容：选择所在国家/地区，以应用国家/地区法规设置；
- 在左侧字段中设置无线网络密码；
- 在底部字段中设置路由器密码。
设备已预配置为无线客户端，只需选择要连接的 AP 并设置设备密码即可。可在默认打开的“Quick Set”选项卡中执行此操作。建议单击“Check for updates”按钮并将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。
若 IP 连接不可用，可使用 WinBox 连接到设备的 MAC 地址。
如果希望通过网络启动设备（例如使用 MikroTik Netinstall），请在启动设备时按住设备的 RESET 按钮，直到 LED 灯熄灭，然后设备将开始查找 Netinstall 服务器。有关使用 RouterOS 和连接此设备的更多信息，请参阅文档：https://mt.lv/help
## 供电 {#extension-slots-and-ports}
设备仅接受来自 Passive PoE 注入器的供电。
PoE in 输入电压：12-28 V。

## 扩展槽和端口 {#buttons-and-jumpers}

- 一个以太网端口，支持自动纠正交叉/直连网线（Auto MDI/X），因此可以使用直连网线或交叉网线连接其他网络设备。
- 一个集成无线设备，内置栅格天线。

## 按钮和跳线 {#operating-system-support}

`reset` 按钮有三种功能：

- 重置 RouterOS 配置 - 在启动期间按住按钮，直到 USR LED 灯开始闪烁，然后松开按钮以重置配置（约 5 秒）。
- 启用 CAP 模式。继续按住 5 秒（总共 10 秒），直到 USR LED 变为常亮，然后松开以启用 CAP 模式。设备现在将搜索 CAPsMAN 服务器。
- 使用 Netinstall（BOOTP 模式）重新安装 RouterOS。有两种 booter 可用：常规 booter - 打开设备电源，等待 1-2 秒，然后按住 Reset 按钮。等待 USR LED 闪烁，然后变为常亮。当 USR LED 熄灭时，松开 Reset 按钮 - 设备将进入 BOOTP 模式。
- 备份 booter - 关闭设备电源，按住 Reset 按钮，然后打开电源。等待 USR LED 闪烁，然后变为常亮。当 USR LED 熄灭时，松开 Reset 按钮 - 设备将使用备份 booter 进入 BOOTP 模式。
无论使用上述哪个选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。适用于 RouterBOOT 调试和恢复。

## 操作系统支持

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
