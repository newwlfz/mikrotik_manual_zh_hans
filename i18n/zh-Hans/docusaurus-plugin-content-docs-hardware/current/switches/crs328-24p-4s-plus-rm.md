---
title: "CRS328-24P-4S+RM"
slug: /crs328-24p-4s-plus-rm
source: https://manual.mikrotik.com/hardware/crs328-24p-4s-plus-rm
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T22:55:06.597Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

![CRS328-24P-4S+RM](/img/7e3f0e1ac8101182.jpg)

24 端口千兆以太网路由器/交换机，1U 机架式机箱中配有四个 10Gbps SFP+ 端口，支持双启动和 PoE 输出，500W。完整规格和宣传册请参阅 [CRS328-24P-4S+RM 产品页面](https://mikrotik.com/product/crs328_24p_4s_rm)。

## 安全警告 {#safety-warnings}

在操作任何设备之前，请了解电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终报废处理应按照所有国家和地区的法律法规执行。
设备的安装必须符合当地和国家的电气规范。
本设备设计用于安装在机架中。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
本产品设计用于室内安装。请使本产品远离水、火、潮湿或高温环境。
仅使用制造商批准的电源和配件，这些均可在本产品的原包装中找到。
将系统连接到电源之前，请阅读安装说明。
我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
客户有责任遵守当地国家的法规，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

- 将 PC 连接到任意以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 192.168.88.2/24；
- 在网页浏览器中使用 WebFig，或使用“WinBox”配置工具 https://mt.lv/winbox。**提供多种配置方式以确保可访问性；**
- 在网页浏览器中打开 http://192.168.88.1 开始设置。如果该 IP 地址不可用，请使用 WinBox 并选择“Neighbors”选项卡查找设备。然后使用 MAC 地址连接。用户名为“admin”，没有密码（或者，对于某些型号，请查看标签上的用户和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 WebFig 或 WinBox 的“Files”菜单，然后重启设备；
- 将 RouterOS 软件升级到最新版本，可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装 {#mounting}

本设备设计用于室内使用，可使用随附的机架挂耳安装在机架式机箱中，也可放置在桌面上。如果希望将设备放置在平面上，请在路由器底部贴上橡胶脚垫；如果指定用于机架式机箱，请使用十字螺丝刀将机架挂耳安装到设备两侧：

- 将机架耳安装到设备两侧，拧紧四颗螺钉固定到位，如图所示。
![使用两颗螺钉将机架耳安装到设备正面](/img/837a6d2bb5f312fe.webp)
- 将设备放入机架机箱，对准孔位，使设备顺利装入。
- 拧紧螺钉将其固定到位。
该设备不具备防水保护，请确保将设备放置在干燥且通风的环境中。
建议为设备使用 Cat6 网线。
本设备的安装和配置应由具备资质的人员完成。

## 供电 {#powering}

设备配备一个 IEC 型交流电源输入接口，支持 100-240 V **⏦** 供电（约 50/60 Hz，最大 7 A）。该设备自身在最大负载下的功耗最高为 44 W。

## 配置 {#configuration}

RouterOS 和 SwOS 的完整文档位于：https://mt.lv/help 可以使用 WebFig 在网页浏览器中配置设备，或使用 “WinBox” 配置工具 https://mt.lv/winbox。**提供多种配置方式，以确保均可访问。**
**开始设置时，在网页浏览器中打开 http://192.168.88.1 即可进入设置。如果该 IP 地址不可用，请使用 WinBox 并选择 “Neighbors” 选项卡查找设备。然后使用 MAC 地址进行连接。用户名为 “admin”，没有密码（部分型号的用户密码和无线密码请查看标签上的标注）。
设备配备 RJ45 串行端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。为便于恢复，可以通过网络重新安装设备，请参阅 Reset button。

Marvell Prestera 交换芯片功能用户手册

该设备支持启动 RouterOS（用于完整的路由和交换功能）或 SwOS（仅用于交换操作）。设备默认启动进入 RouterOS，但可以按如下方式切换到另一操作系统：

- 从 SwOS：进入 System 菜单，然后单击页面底部的 Boot RouterOS 按钮。
- 从 RouterOS：打开 System → RouterBOARD → Settings 并选择 Boot OS。
也可以使用串口控制台菜单选择操作系统并配置其他启动选项。

## 电源输出 {#power-output}

该设备可通过其以太网端口为外部设备提供 PoE 供电。输出电压将自动选择，具体取决于所连接设备所需的电压类型。该设备既可为 802.3af/at 设备供电，也可为接受被动 PoE 供电的设备供电。如有必要，可手动切换输出电压。默认情况下，PoE 模式设置为 auto，不会损坏设备，并会自动检测支持 PoE 且需要相应电压的设备。检测到 PoE 设备后，将为其供电，PoE LED 将点亮。
PoE 输出端口分为三个 PoE 输出组，每组 8 个端口（PSE8）。设备 PoE 总限制 = 450 W（每个 PSE8 组 150 W）。
每个端口在高电压下可提供最高 30 W，在低电压输出下可提供 26.5 W。

## 按钮和跳线 {#buttons-and-jumpers}

**Reset 按钮**：

- 在启动期间按住此按钮，直到 USR LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 继续按住按钮 5 秒或直到用户 LED 熄灭，然后松开按钮，使 RouterBOARD 查找 Netinstall 服务器。**第一个以太网端口用于 Netinstall 过程。**有关使用 Netinstall 恢复实用工具的详细信息，请参阅 RouterOS 文档。
无论使用上述哪个选项，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。在 LED 开始闪烁之前松开按钮，则仅加载备份 RouterBOOT 而不进行重置。这对于 RouterBOOT 调试和恢复很有用。
**模式按钮：**
可通过 RouterOS 软件配置模式按钮的操作，以执行任何用户提供的 RouterOS 脚本。也可以禁用此按钮。模式按钮可在 RouterOS 菜单 /system routerboard mode-button 中配置。

## 扩展槽和端口 {#extension-slots-and-ports}

| **Product Code** | CRS328-24P-4S+RM |
| --- | --- |
| **CPU** | 98DX3236, 800 MHz |
| **CPU Architecture** | ARM 32bit |
| **CPU Core Count** | 1 |
| **Switch Chip Model** | 98DX3236 |
| **RAM** | 512 MB |
| **Storage** | 16 MB Flash |
| **1G Ethernet (RJ45) Ports** | 24 |
| **10G SFP+ Ports** | 4 |
| **Serial Console (RJ45)** | 1 |
| **Operating System** | RouterOS (license level 5) / SwitchOS (Dual boot) |
| **Operating Temperature** | -20 °C to +60 °C tested |
| **Case Dimensions** | 443 × 300 × 44 mm |
| **PoE-Out Support** | 802.3af/at, Passive PoE on all 24 Ethernet ports |

请访问帮助页面查看 MikroTik SFP 模块兼容性表：MikroTik 有线接口兼容性

## LED indicators

- 路由器通电时，PWR LED 点亮。
- 可在 RouterOS 中配置 LED 的使用。
- 三角形 LED（顶行）指示 PoE 输出状态。绿色 LED 表示相应端口使用低压，红色 LED 表示高压。单个绿色 LED 闪烁：启动低压设备时出现问题。单个红色 LED 闪烁：高压设备出现问题。
- 方形端口 LED（底行）指示各个 Ethernet、SFP 端口的活动状态。
- FAN FAULT LED 表示任一冷却风扇存在问题。
- PoE FAULT LED 表示超出总 PoE 输出上限。端口 PoE-out 优先级将在 3 个独立区段（每个区段 8 个端口）中生效，任何功耗超过 150W 的区段都将发生过载。

## 配件 {#accessories}

包装包含随设备附带的以下配件：

![CRS320-8P-8B-4S+RM accessories: IEC cord and rackmount ears](/img/185d3677850674bc.webp)

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。
