---
title: "ROSE 数据服务器"
slug: /rose-data-server
source: https://manual.mikrotik.com/hardware/rose-data-server
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T15:35:10.587Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "ROSE 数据服务器"
---

本指南可下载为 <a href="/assets/files/rose-data-server-cfc3682039f5697828ed466251ecc33f.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![ROSE Data Server](/img/4a48a7823e0bdec2.jpg)

## [ROSE Data Server](https://mikrotik.com/product/rds2216) (RDS2216-2XG-4S+4XS-2XQ)

RDS 是专为企业环境设计的高性能一体化存储、100G 网络和 Container 平台。配备 20 个 U.2 存储插槽，并提供专用于存储和计算的 RouterOS Edition（ROSE）。完整规格和宣传册请参阅 [ROSE Data Server 产品页面](https://mikrotik.com/product/rds2216)。

## 安全警告 {#safety-warnings}

- 在操作任何设备前，应了解电路相关的危险，并熟悉预防事故的标准做法。
- 本产品的最终处置应按照所有国家法律法规处理。
- 设备安装必须符合当地和国家电气规范。
- 本设备旨在安装于机架中。开始安装前，请仔细阅读安装说明。未使用正确的硬件或未遵循正确的操作步骤可能导致人员危险并损坏系统。
- 本产品旨在室内安装。请使本产品远离水、火、潮湿或高温环境。
- 仅使用制造商批准的电源和附件，这些可在本产品的原包装中找到。
- 插座应安装在设备附近且易于触及。
- 在将系统连接至电源之前，请阅读安装说明。
- 无法保证因不当使用本设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备故障时，请断开其电源。最快的做法是从电源插座拔下电源插头。
- 客户有责任遵守当地国家法规，包括在合法频率信道内运行、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 设备必须由专业人员安装。

## 快速入门 {#quickstart}

连接磁盘前，请先设置 RouterOS：

- 将 PC 连接到标有 **MGMT/BOOT** 的端口或第一个以太网端口；
- 将设备连接到电源；
- 将网卡的 IP 设置配置为 `192.168.88.2/24`；
- 使用网页浏览器中的 **WebFig** 或 **WinBox** 配置工具 https://mt.lv/winbox 进行配置。**为确保可访问性，提供多种配置方式；**
- 在网页浏览器中打开 `http://192.168.88.1` 开始设置。如果无法使用该 IP 地址，请使用 **WinBox** 并选择“**Neighbors**”选项卡查找设备。然后使用 MAC 地址进行连接。用户名为“**admin**”，没有密码（对于某些型号，请查看贴纸上的用户密码和无线密码）；
- 如需手动更新设备，请访问 mikrotik.com，选择您的型号，并在“Downloads”部分找到所需的软件包；
- 将下载的软件包上传到 **WebFig** 或 **WinBox** 的“**Files**”菜单，然后重启设备；
- 将 RouterOS 软件更新到最新版本可确保获得最佳性能、稳定性和安全更新；
- 设置路由器密码。

## 安装磁盘 {#install-disks}

安装磁盘：

1. 按下右侧按钮并向外拉出托盘，打开托盘。

   

   ![Drive tray in a ROSE Data Server slot, red arrow at the tray release](/img/5942c386e0f114fa.webp)

   ![Disk tray release button pressed and the tray handle swinging open, red arrows](/img/c24aa95e89381370.webp)

   ![Disk tray with a red arrow pointing at the latch](/img/5788fbf93491c39c.webp)

   ![Disk tray with the release latch swung open, red arrows at the latch and the release button](/img/177647d5a315990c.webp)

   

2. 将磁盘安装到支架内（可选使用螺丝固定）。

   

   ![Exploded view of a disk above the tray bracket with four screws](/img/cec144967554097a.webp)

   ![Exploded view of a 2.5 inch disk above the tray bracket with four fixing screws below](/img/45259a11722d915a.webp)

   

3. 将托盘插回插槽，向前推直至锁定。

   

   ![Disk in its tray partly pulled out of the slot, double red arrow showing the sliding direction](/img/d5be365114c14410.webp)

   ![Disk tray in the slot with red arrows at the handle latch](/img/70f1a7994236ffbd.webp)

   ![Disk tray being inserted into the chassis, outline view with a double arrow](/img/06c0b59247132436.webp)

   ![Disk tray inserted in the chassis, outline view, red arrow at the tray handle](/img/7ce7288d39e29b15.webp)

   

4. 磁盘托盘从左上角（从 1 开始）到右下角的最后一个托盘依次编号。

   

   ![ROSE Data Server front with disk trays in five columns](/img/9e9966bf4ad57dbe.webp)

   

[下载托盘贴纸套装（PDF）](./img/rds-tray-sticker-set.pdf)，用于标记磁盘托盘。

:::warning
RDS2216-2XG-4S+4XS-2XQ 支持强制移除，但在实际拔出任何驱动器之前，请先使用 `/disk/eject`。U.2 驱动器托盘支持热插拔。
:::

## 安装 {#mounting}

本设备设计用于室内，可使用随附的机架安装耳挂安装到机架中，也可放置在桌面上。建议在深度不超过 600 mm 的机架中使用随附的机架安装耳挂套件。进行机架安装时，请使用十字螺丝刀按以下步骤操作：

1. 将机架安装耳挂安装到设备的前侧。

   ![Attaching the rackmount ear to the left front of the device, exploded view with screws](/img/01b95e385da33957.webp)

   ![Rackmount ear screwed to the front side of the device, outline view](/img/0c98569ecf489ff4.webp)

   ![Rackmount ear screwed to the front corner of the device, outline drawing](/img/f19297cc6ede514e.webp)

   ![Attaching the rackmount ear to the right front of the device, exploded view with screws](/img/571df449ab14d41d.webp)

2. 将小型后部机架安装支撑耳挂安装到设备的两侧。

   ![Attaching the small rear support ear with two screws to the side of the device near the power supplies](/img/ca7257427d7f1f08.webp)

   ![Small rear support ear screwed to the device side near the power supplies, outline drawing](/img/0433ddb68eb49ec3.webp)

   ![Attaching the small rear support ear to the side of the device with two screws, exploded view](/img/88d7f2f1a14254a8.webp)

   ![Small rear support ear fixed to the side of the device near the front ports](/img/6c1ec1a2a2359b7c.webp)

3. 将长型后部机架安装支撑耳挂安装到机架后侧。

   ![Long rear support ears fixed to the rear rack posts](/img/3a9329eb2e283df6.webp)

4. 将设备安装到机架中，确保机箱支撑耳牢固固定在长支撑耳上。

   ![Device installed in a rack with the support ears engaged, rear panel with power supplies and ports visible](/img/a82d115e33a103d9.webp)

   ![Device installed in the rack with support ears fixed to the rack posts, perspective view](/img/f1cd28713f6c7c0e.webp)

   ![Device in the rack seen from the front, with rows of disk trays](/img/c375f0a6b473b9b6.webp)

   ![ROSE Data Server installed in a rack, front view with the drive bays](/img/1aa585e79fd5ec17.webp)

   ![Outline view of the device in the rack with support ears on both sides](/img/044508c5715427b5.webp)

   ![Device in the rack, outline view of the rear with power supplies and ports](/img/ad6d89e48e090b66.webp)

将设备放置在干燥且通风的环境中。该设备具有 IP20 防护等级。

## 配置 {#configuration}

RouterOS 除了本文档所述内容外，还包含许多配置选项。建议先参阅 [RouterOS 文档](https://mt.lv/help)，熟悉可用功能。如果无法使用 IP 连接，可使用 **WinBox** 工具（https://mt.lv/winbox）从 LAN 侧连接到设备的 MAC 地址。为便于恢复，可从网络启动设备，详情请参阅 [重置按钮](./hardware/rose-data-server/#buttons-and-jumpers)。

设备配备一个 RJ45 串行控制台端口，默认设置为 115200 bit/s、8 个数据位、1 个停止位、无奇偶校验。

设备在内部驱动器上预装了一系列 [Container 应用](./docs/containers/apps/)，可在完全离线的环境中开箱即用。

要使用这些应用，必须先启用它们。建议参阅 [应用文档](./docs/containers/apps/)。

## Pre-installed apps

| 名称 | 描述 |
| --- | --- |
| **Snipe-IT** | 一个 IT 资产管理系统，用于跟踪硬件、软件、许可证和已分配的设备。 |
| **RustFS** | 一个兼容 S3 的对象存储系统，用于存储和管理文件与数据。 |
| **Uptime Kuma** | 一款监控工具，用于检查网站、服务器和服务的可用性和运行时间。 |
| **Filegator** | 一个基于 Web 的文件管理器，用于上传、下载、组织和共享文件。 |
| **Gitea** | 一个轻量级 Git 服务，用于托管代码仓库并管理源代码和版本控制。 |

## 供电 {#powering}

设备配备两个热插拔 IEC 型 AC 电源，功率 550 W，支持 100-240 V ⏦（~50/60 Hz，最大 7 A）。

不含附加组件时的最大功耗为 105 W，满载时可达 286 W。

## 扩展槽和端口 {#extension-slots-and-ports}

该设备具有两个采用 SATA3 连接的 M.2 插槽。建议使用 SATA3 M.2 2280 mm B+M key SSD 硬盘，容量不限。

SFP 端口支持以下速率：

- 100G QSFP28 支持的速率：1x 100G；1x 40G；4x 25G；4x 10G；4x 1G。不支持：2x 50G；1x 50G；2x 40G。
- 25G SFP28 支持的速率：1x 25G；1x 10G；1x 2.5G；1x 1G。不支持：1x 5G。

支持的 SFP 模块请参阅 [MikroTik 有线接口兼容性](./docs/wired-connections/mikrotik-wired-interface-compatibility/) 表。

## 规格 {#specifications}

| Parameter | Specification |
| --- | --- |
| **Product code** | RDS2216-2XG-4S+4XS-2XQ |
| **Architecture** | ARM 64bit |
| **CPU** | AL73400, 2000 MHz |
| **CPU core count** | 16 |
| **CPU threads count** | 16 |
| **Switch chip model** | 98DX4310 |
| **Switch connection to CPU** | 4x 25 Gbps |
| **Size of RAM** | 32 GB DDR4 |
| **Storage** | 32 MB flash, 128 MB NAND |
| **M.2 slots** | 2 (SATA3) |
| **2.5" disk trays** | 20 (U.2, maximum height 7 mm) |
| **10/100/1000 Ethernet ports** | 1 |
| **1G/2.5G/5G/10G Ethernet ports** | 2 |
| **10G SFP+ ports** | 4 |
| **25G SFP28 ports** | 4 |
| **100G QSFP28 ports** | 2 |
| **Serial console port** | RJ45 |
| **USB ports** | 2 (USB 3.0 Type A and USB 2.0 Type A) |
| **Max USB current** | 1 A |
| **USB Power Reset** | Yes |
| **Number of AC inputs** | 2 |
| **AC input range** | 100-240 V |
| **AC frequency** | 50-60 Hz |
| **Max power consumption** | 286 W |
| **Max power consumption without attachments** | 105 W |
| **Cooling** | 10 fans |
| **Dimensions** | 476 x 443 x 44 mm |
| **Operating temperature** | -20°C to +50°C |
| **Operating system** | RouterOS v7 (Special ROSE edition) |
| **RouterOS license** | 6 |
| **MTBF** | Approximately 200,000 hours at 25 °C |
| **CPU temperature monitor** | Yes |
| **PCB temperature monitor** | Yes |
| **Voltage monitor** | Yes |
| **Mode button** | Yes |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP20 |

有关此产品的更多信息、规格和图片，请访问我们的网页：https://mikrotik.com/product/rds2216

## 按钮和跳线 {#buttons-and-jumpers}

**Reset 按钮**：

- 在启动过程中按住此按钮，直到 USER LED 指示灯开始闪烁，然后松开按钮以重置 RouterOS 配置。
- 按住 Reset 按钮并为设备上电（等待 “USER” LED 闪烁后变为稳定 “On”，当 “USER” LED 变为 “Off” 时松开 Reset 按钮）——设备将以 BOOTP 模式启动，使用 [Netinstall](./docs/getting-started/installation-and-upgrade/netinstall/) 重新安装 RouterOS。**MGMT/BOOT 以太网端口用于 Netinstall 过程。** 有关使用 Netinstall 恢复实用工具的详细信息，请参阅 RouterOS 文档。

无论使用上述哪种方式，如果在设备通电前按下按钮，系统将加载备份 RouterBOOT 加载程序。若只需加载备份 RouterBOOT 而不重置，请在 LED 开始闪烁前松开按钮。该功能适用于 RouterBOOT 调试和恢复。

Mode 按钮默认无功能，但可在菜单 `/system routerboard mode-button` 中为其分配任意脚本。

## LEDs

### 后面板 {#back-panel}

- 当路由器通电并连接到合适的电源单元时，PWR1/2 LED 点亮。
- USER LED 指示设备在不同启动模式下的状态，例如重置配置或启动设备以使用 Netinstall 工具时。
- 如果任何散热风扇出现问题，FAULT LED 点亮。
- 方形橙色和绿色以太网端口 LED 指示各 10G 以太网端口的活动。
- 三角形 25G SFP28 和 SFP+ 端口绿色 LED 指示各 25G SFP28 和 SFP+ 端口的活动。
- 带圆圈标记的 100G QSFP28 端口绿色 LED 指示各 100G QSFP28 端口的通道活动。

### 前面板 {#front-panel}

- USER LED 指示设备在不同启动模式下的状态，例如重置配置或为 Netinstall 实用程序启动设备时。
- 如果任何散热风扇出现问题，FAULT LED 会亮起。
- 路由器通电时，POWER LED 亮起。
- 2.5" 硬盘托架 LED（绿色和蓝色）指示相应托架中是否安装了硬盘。

## 配件 {#accessories}

包装中包含设备随附的以下配件：

- IEC 电源线，2 条。
- 机架安装耳（ROSE）。
- 小型后部支撑耳（ROSE）。
- 长型后部机架安装支撑耳（ROSE）。
- K-90 紧固套件。

![Included parts: two IEC cords, K-90 fastening set, rackmount ears, small rear support ears and long rear support ears](/img/e93539c89884ce79.png)

:::warning
随附的机架安装耳套件建议用于深度不超过 600 mm 的机架。
:::

## 操作系统支持 {#operating-system-support}

该设备支持 RouterOS v7 及以上版本。出厂预装的具体版本可在 `/system resource` 中查看。其他操作系统尚未经过测试。

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。
