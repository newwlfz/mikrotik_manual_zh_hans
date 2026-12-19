---
title: "FTC21-ups"
slug: /ftc21-ups
source: https://manual.mikrotik.com/hardware/ftc21-ups
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:08:08.082Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本指南可下载为 <a href="/assets/files/ftc21-ups-e51112449cb810c7cac3a5b08e986bf1.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![FTC21-ups front view](/img/b1af4c483480665f.webp) ![FTC21-ups with the lid open showing the Ethernet ports, SFP port and cable entries](/img/cba1723b8ed02117.webp)

## [FTC21-ups](https://mikrotik.com/product/ftc21_ups)

一款防风雨的光纤到铜缆转换器，配备 2.5G SFP 端口和两个千兆以太网端口，包括 Ether2 上的 PoE-out。其集成电池在短暂断电期间保持链路稳定，避免不必要的重新协商和设备重启。完整规格和宣传册请参阅 [FTC21-ups 产品页面](https://mikrotik.com/product/ftc21_ups)。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作前，请了解电路相关的危险，并熟悉防止事故的标准操作规范。
- 本产品的最终处置应遵循所有国家法律法规。
- 设备的安装必须符合当地和国家的电气规范。
- 本产品用于室外，安装在电线杆或墙壁上。开始安装前请仔细阅读安装说明。未使用正确的硬件或未遵循正确的步骤，可能导致人员危险和系统损坏。
- 仅使用制造商批准的电源和附件，这些物品可在本产品的原始包装中找到。
- 将系统连接到电源前，请阅读安装说明。
- AC/DC 电源适配器仅限室内使用。插座应安装在设备附近且便于触及的位置。
- 设备内置锂离子电池。请勿打开、损坏或尝试更换电池；维修和更换必须由授权人员执行。
- 请勿将需要 802.3af/at 协商的设备连接到被动 PoE-out 端口。
- 无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，操作风险自负！
- 设备出现故障时，请断开电源。最快的断开方式是将电源适配器从插座上拔下。

## 快速开始 {#quickstart}

- 找到以太网和 SFP 端口；
- 将 PC 的 IP 设置为 `192.168.88.2/24`；
- 连接设备并通电：
  - 使用 PoE-in（802.3af/at 48-57 V）：
    - 使用以太网线将设备连接到随附 PoE 注入器的数据+电源端；
    - 将 PoE 注入器的数据端连接到计算机；
    - 将电源适配器连接到 PoE 注入器；
  - 使用 DC 插孔（24-57 V）：
    - 使用随附的电源适配器通过 DC 插孔为设备供电；
- 在 Web 浏览器中打开 `http://192.168.88.1`。使用“**admin**”作为用户名（默认无密码）；
- 从 mikrotik.com/download 下载最新的 SwOS Lite。在“**Upgrade**”选项卡中上传，然后让设备重启；
- 设置密码以保护设备；
- 如有需要，可将设备安装在杆上或墙上；
- 包装内随附带膨胀管的螺钉。

## 安装 {#mounting}

可使用随附的 K-95 紧固套件和喉箍将设备安装在杆上或墙上。

将设备安装到墙上：

- 将支架放在安装位置并标记钻孔点；
- 钻孔，必要时插入随附的膨胀管；
- 用螺钉将支架固定在墙上；
- 将设备安装到支架上并调整对齐；
- 拧下底部盖板，将线缆穿过开口并连接到相应端口；
- 盖上底部盖板并用螺钉固定。

将设备安装到杆上：

- 使用随附的软管卡箍将支架固定到杆上；
- 将设备安装到支架上并调整对齐；
- 拧下底部盖板，将线缆穿过开口并连接到相应端口；
- 盖上底部盖板并用螺钉固定。

在户外安装时，确保所有线缆开口朝下。该设备的 IP 防护等级为 IP67。使用 Cat5/6 线缆，并正确连接机壳接地。

## 供电 {#powering}

该设备有两个直流输入：

- DC 插孔接受 24-57 V DC；
- Ether1 接受 802.3af/at PoE-in，48-57 V DC。

最大功耗为 28 W。不连接附件时，功耗为 3 W。

### 连接 PoE 适配器 {#connecting-to-a-poe-adapter}

- 将设备的以太网线连接到 PoE 适配器的 **PoE + DATA** 端口；
- 将本地网络（LAN）的以太网线连接到 PoE 适配器的 **DATA** 端口；
- 将电源线连接到适配器，然后插入电源插座。

### PoE Output

Ether2 提供无源 PoE-out。输出电压通过硬件开关选择：24 V 或 48 V。输出不进行 802.3af/at 协商。

- 低压 PoE-out 电流限制：0.625 A。
- 高压 PoE-out 电流限制：0.315 A。
- 总输出功率：15 W。

请勿将需要 802.3af/at 协商的设备连接到 Ether2。

### Battery

设备内置锂离子电池，可在短时断电和电压暂降期间保持链路及所连接设备运行。该电池不适用于长时间运行。

电池在运输期间处于非激活状态，首次上电时激活。可通过 SwOS Lite 远程将电池置于运输模式。电池不可由用户更换。

运行时间取决于所连接的负载、电池状态和环境温度。

## LED indicators

- PWR LED 指示电源。
- PoE-in LED 指示 PoE 输入。
- ETH1 和 ETH2 LED 指示以太网链路和活动。
- SFP LED 指示 SFP 链路和活动。

## 复位按钮和备份固件 {#reset-button-and-backup-firmware}

复位按钮位于底部盖板下方。在设备通电并启动期间按住数秒，可重置配置并加载备份 SwOS Lite 固件。

加载备份固件后，在 Web 浏览器中连接到 `192.168.88.1`（或 DHCP Server 分配的地址），并安装最新 SwOS Lite 固件。

## 规格 {#specifications}

| Parameters | Description |
| --- | --- |
| **Product Code** | FTC21-ups |
| **Switch chip model** | 88E6341 |
| **Operating System** | SwOS Lite |
| **10/100/1000 Ethernet ports** | 2 |
| **1G Ethernet ports with PoE-out** | 1 |
| **SFP ports** | 1 (2.5G supported) |
| **Number of DC inputs** | 2 (DC jack, PoE-in) |
| **DC jack input voltage** | 24-57 V |
| **PoE-in** | 802.3af/at |
| **PoE-in input voltage** | 48-57 V |
| **PoE-out ports** | Ether2 |
| **PoE-out** | Passive PoE, 24 V or 48 V selected with a hardware switch |
| **Low voltage PoE-out current limit** | 0.625 A |
| **High voltage PoE-out current limit** | 0.315 A |
| **Total output power** | 15 W |
| **Max power consumption** | 28 W |
| **Max power consumption without attachments** | 3 W |
| **Battery** | Li-Ion, 8.4 V, 3500 mAh |
| **Battery discharge temperature** | -20 °C to +65 °C |
| **Dimensions** | 268 × 113 × 44 mm |
| **Operating temperature** | -40 °C to +70 °C |
| **MTBF** | Approximately 100,000 hours at 25 °C |
| **Cooling type** | Passive |
| **PCB temperature monitor** | Yes |
| **Certification** | CE, EAC, ROHS |
| **IP rating** | IP67 |

## 配件 {#accessories}

包装中包含设备随附的以下配件：

![Accessories: K-95 kit, 48 V 0.95 A power adapter, Gigabit PoE injector and hose clamp](/img/6fb7adf18655cfe9.webp)

- 48 V、0.95 A 电源适配器。
- 千兆 PoE 注入器。
- 软管卡箍（1 个）。
- K-95 固定套件。

不包含 SFP 模块。

## 操作系统支持 {#operating-system-support}

该设备运行 SwOS Lite。出厂预装版本列于 SwOS Lite Web 界面中。不支持其他操作系统。
