---
title: "mANTBox ax 15s"
slug: /mantbox-ax-15s
source: https://manual.mikrotik.com/hardware/mantbox-ax-15s
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T23:52:51.719Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![mANTBox ax 15s](/img/17a344f4f237e22e.jpg)

## [mANTBox ax 15s](https://mikrotik.com/product/mantbox_ax_15s) (L22UGS-5HaxD2HaxD-15S)

为广受欢迎的 mANTBox 双频扇区天线基站提供即插即用的 Wi-Fi 6 升级。一个功能强大的产品包，满足户外网络的全部需求，非常适合营地、体育场和公园。完整规格和宣传册请参阅 [mANTBox ax 15s 产品页面](https://mikrotik.com/product/mantbox_ax_15s)。

## 安全警告 {#safety-warnings}

- 在操作任何设备前，须了解电路相关的危险，并熟悉预防事故的标准做法。
- 将系统连接到电源前，请阅读安装说明。
- 本设备须由经过培训的合格人员按照本安装说明进行安装。安装人员负责取得当地主管部门/检查部门对安装结构完整性要求的任何当地或国家安全检查。
- 在任意墙面安装接入点的所有安装方式均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备拟安装在室外的立杆上。开始安装前，请仔细阅读安装说明。
- 未使用正确的硬件和配置或未遵循正确的操作步骤，可能对人员造成危险情况并对系统造成损坏。
- 我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，风险自负。
- 本设备需要升级到 RouterOS v7 或最新版本，以确保符合当地主管部门的规定。

**射频辐射暴露：** 本 MikroTik 设备符合 FCC、IC 和欧盟针对非受控环境规定的辐射暴露限值。本 MikroTik 设备的安装和操作位置与您的身体、职业用户或公众的距离不得小于 20 厘米。

## 快速入门 {#quickstart}

- 打开机盖；
- 使用以太网线将设备连接到随附的 PoE 注入器的 Data+Power 端；
- 将 PoE 注入器的数据端连接到计算机；
- 将电源适配器连接到 PoE 注入器；
- 使用网页浏览器通过 **WebFig** 或 **WinBox** 工具配置设备，地址为 https://mt.lv/WinBox；**提供多种配置方式，以确保可正常访问；**
- 打开 http://192.168.88.1 即可访问 **WebFig**；如需使用 **WinBox**，请下载该工具，进入 **Neighbors** 选项卡，然后单击 MAC 地址。用户名为“**admin**”，密码为空（部分型号请查看贴纸上的用户名密码和无线密码）；
- 单击“Check for updates”按钮，将 RouterOS 更新到最新版本。必须插入有效的 SIM 卡并保持 Internet 连接正常；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，即可确保获得最佳性能、稳定性以及安全更新；
- 设置路由器密码。

## 供电 {#powering}

设备随附 24 V 1.2 A 电源适配器。可使用随附的 PoE 注入器或电源插孔。两种供电方式下，设备均支持 12-28 V。设备的最大功耗在 21 W 时为 11 W。

## 配置 {#configuration}

建议点击“Check for updates”按钮，将 RouterOS 软件更新到最新版本，以确保最佳性能和稳定性。RouterOS 除了本文档所述内容外，还包含许多配置选项。建议访问 RouterOS 文档页面以熟悉这些功能：https://mt.lv/help 如果没有可用的 IP 连接，可以使用 WinBox 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址（默认情况下，来自互联网端口的所有访问均被阻止）。

## 安装 {#mounting}

mANTbox 12s 和 15s 配有 QuickMount 适配器，可使用随附的螺钉将其安装到墙上，也可使用随附的金属安装环将其安装到杆上。QuickMount 支持对设备进行水平和垂直调节。

- 将快装支架安装到设备背面。
- ![quickMOUNT PRO 支架](/img/6d8362fa9f81276e.webp)

![mANT antenna on a pole with the bracket, numbered arrows at the bolts and clamp](/img/f1b9c851a1837362.webp)

- 将设备安装到杆上。
- 使用随附的钢制卡箍固定。夹持直径 35 – 70 mm。
- ![杆上的 quickMOUNT PRO 支架特写](/img/006d6b97c4c91436.webp)
- 避免将松散的以太网线缆连接到以太网端口，应将线缆固定在墙壁或杆上，以免线缆的重量拉扯端口。建议在距离设备 2m 以内固定以太网线缆，以确保线缆不会因自身重量损坏端口，也不会脱落。
建议使用 Cat6 屏蔽线缆。
警告！安装和操作本设备时，设备与人体之间应保持至少 25 cm 的距离。在住宅环境中操作本设备可能造成无线电干扰。

避免将松散的以太网线缆连接到以太网端口，应将线缆固定在墙壁或杆上，以免线缆的重量拉扯端口。建议在距离设备 2m 以内固定以太网线缆，以确保线缆不会因自身重量损坏端口，也不会脱落。可打开盖板将接地线连接到设备，盖板内提供了接地螺钉。

## 接地 {#grounding}

安装基础设施（塔和桅杆）以及路由器本身必须正确接地。设备在机箱门后设有接地线固定螺丝。将接地线连接到接地螺丝，然后将接地线的另一端连接到已接地的桅杆。这样可以大幅降低 ESD 和雷击损坏的风险。

![Wing nut at the grounding screw behind the case door, with the ground symbol](/img/9d368495fcc09e4b.webp)

设备包含一个接地连接（标记为 ⏚）。

## 打开盖板 {#opening-cover}

打开盖板时，请用手逆时针拧松固定螺钉并抬起盖板。

![Drawing of the antenna cover with the captive screw](/img/c9aa40a174a2b89d.webp)

## 扩展槽和端口 {#extension-slots-and-ports}

- 产品代码：L22UGS-5HaxD2HaxD-15S
- CPU：IPQ-5010 800 MHz
- CPU 架构：ARM
- CPU 核心数：2
- 内存大小：256 MB
- 内存类型：DDR3L
- 存储：128 MB，NAND
- 操作系统：RouterOS（License level 4）
- 1 个 10/100/1000 Gigabit Ethernet 端口，支持自动交叉/直连网线纠错（Auto MDI/X），因此可使用直通网线或交叉网线连接其他网络设备。该 Ethernet 端口支持通过无源 PoE 注入器输入 12-28V DC 供电。
- 1 个 SFP 端口，用于 2.5GBit 模块，支持 DDMI。
- 内置无线接口，2x2 MIMO，AP（RouterOS level 4 许可证）
- 无线接口型号：IPQ-5010（2.4 GHz）、QCN-6102（5 GHz）
- 无线：2.4 GHz 802.11b/g/n/ax 双链；5 GHz 802.11a/n/ac/ax 双链
- 天线增益 2.4 GHz：12 dBi
- 天线增益 5 GHz：15 dBi
- 无线 5 GHz 代际：Wi-Fi 6
- 尺寸 349 x 140 x 68 mm
- 工作温度 -40°C 至 +70°C
- IP 55

## 按钮和跳线 {#buttons-and-jumpers}

`reset` 按钮具有以下功能：

- 在启动期间按住此按钮，直到 LED 灯开始闪烁，然后松开按钮以重置 RouterOS 配置（总计 5 秒）。
- 继续按住 5 秒，LED 变为常亮，此时松开可开启 CAP 模式。设备现在将查找 CAPsMAN 服务器（总计 10 秒）。
- 或者继续按住按钮 5 秒，直到 LED 熄灭，然后松开，使 RouterBOARD 查找 Netinstall 服务器（总计 15 秒）。
无论使用上述哪种选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。可用于 RouterBOOT 调试和恢复。

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
