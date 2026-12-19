---
title: "IAQM-THC2PV-W 和 IAQM-THC2PV-G"
slug: /iaqm-thc2pv-w-and-iaqm-thc2pv-g
source: https://manual.mikrotik.com/hardware/iaqm-thc2pv-w-and-iaqm-thc2pv-g
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T19:30:20.324Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "IAQM-THC2PV-W 和 IAQM-THC2PV-G"
---

本指南可下载为 <a href="/assets/files/iaqm-thc2pv-w-and-iaqm-thc2pv-g-927674a7391e482b2eba3c445347e3bd.pdf" target="_blank" rel="noopener">PDF 文件</a>。

![IAQM-THC2PV-W white air quality monitor showing temperature, CO2, PM2.5 and humidity](/img/696eb4898c956f84.webp) ![IAQM-THC2PV-G dark grey air quality monitor showing temperature, CO2, PM2.5 and humidity](/img/f3e057ff78f46097.webp)

IAQM-THC2PV-W（白色）和 IAQM-THC2PV-G（灰色）、IAQM-THC2V-W（白色）和 IAQM-THC2V-G（灰色）、IAQM-THC2P-W（白色）和 IAQM-THC2P-G（灰色）是空气质量传感器设备，可测量温度（°C/°F）、相对湿度（RH）、二氧化碳（CO₂），并可选配颗粒物（PM）或挥发性有机化合物（VOC）。

完整规格和宣传册请参阅 [CLAIRE](https://mikrotik.com/product/claire) 和 [CLAIRE Lite](https://mikrotik.com/product/claire_lite) 产品页面。

型号命名规则：IAQM-THC2PV-W/G

- IAQM - 室内空气质量监测仪
- T - 温度 [°C/°F]
- H - 相对湿度 [%]
- C2 - 二氧化碳 [ppm]
- P - 颗粒物 [μg/m3]
- V - 挥发性有机化合物 [VOC Index]
- W - 白色
- G - 灰色

## 安全警告 {#safety-warnings}

在操作任何设备之前，应了解电气电路相关的危险，并熟悉防止事故的标准做法。
本产品的最终处置应遵循所有国家和地区的法律法规。
在任何墙面上安装接入点的所有安装方法均须获得当地管辖部门的认可。
设备安装必须符合当地和国家的电气规范。
本产品仅供室内安装。请将本产品远离水、火、潮湿或高温环境。
仅使用制造商认可且可在本产品原包装中找到的电源和附件。
建议使用符合 IEC 62368-1 的外部受限电源（LPS）为本设备供电。
仅使用额定为 LPS 的 AC/DC 适配器，其输出电压和电流应与产品上标示的数值相符。
我们无法保证因不当使用设备而不会发生事故或损坏。请谨慎使用本产品，并自行承担操作风险！
设备发生故障时，请断开其电源。最快的方法是拔下电源插座上的电源插头。
客户有责任遵守当地国家/地区的法规，包括在合法频率信道、输出功率和布线要求范围内运行。所有 MikroTik 无线电设备必须由专业人员安装。
为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请了解所在地区将设备运往指定处置场所的正确流程。

**射频辐射暴露：** 本 MikroTik 设备符合欧盟针对非受控环境规定的辐射暴露限制。无论职业用户还是公众，本 MikroTik 设备在安装和操作时，与身体的距离不得小于 20 厘米。

## 概述 {#overview}

兼容 Matter 连接标准的空气质量监测设备，内置所有基本传感器——二氧化碳（CO₂）、颗粒物传感器（PM2.5 和 PM10）、温度、相对湿度和 VOC 传感器。

适用于家庭、办公室、学校、酒店、养老院或其他公共场所。

## IAQM-THC2PV-W/G

- **温度传感器**量程 0..+50°C精度 ±0.5°C（典型值）
- **相对湿度传感器**量程 0..100 %RH精度 ±4%（典型值）
- **CO₂ 传感器**量程 400..2000 ppm精度 ±50.0 ppm ±5.0%自动自校准（ASC），每周暴露于 CO₂ 浓度为 400 ppm 的空气中
- **颗粒物 PM2.5 传感器**量程 0..1000 μg/m3精度 ±10%
- **颗粒物 PM10 传感器**量程 0..1000 μg/m3精度 ±25%
- **VOC 传感器**量程 1..500 VOC Index pointsVariation ±15%重复性 ±5%
- Matter 连接：支持，基于 Thread 的 Matter
- Bluetooth®：支持，仅用于简单的 Matter 配网（设备设置）
- 显示屏：2” 全彩显示屏，带背光
- 显示模式：用户可调节多种预定义显示模式
- 指示：以彩色编码的视觉警告提示空气变差或不健康
- 供电：USB Type-C 插口或用于 LPS 适配器的 5VDC 接线端子
- 整体尺寸：76x76x24mm
- 安装：桌面或壁挂支架，可选配安全螺钉
- 兼容控制器：Google、Amazon、Apple 的支持 Matter 的控制器，可与 Home Assistant App 集成

---

## 入门步骤 {#first-steps}

- 要为设备通电，请使用随附的 USB-C 适配器将其连接。
- 通电后，请等待最多 10 分钟，让系统稳定下来。
- 要更改显示模式，请按住侧边按钮 50 ms 至 3 秒。
- 要在 °C 和 °F 之间切换温度显示，请按住侧边按钮 3 秒。菜单出现后，短暂按一次按钮（50 ms 至 1 秒），导航到 Temperature unit 部分。要选择该部分，请按住按钮 1 秒。使用短按操作在 Celsius 和 Fahrenheit 之间切换，然后按住按钮 1 秒以确认选择。
- 所有传感器每 10 秒更新一次测量值，但 CO₂ 传感器每 30 秒更新一次，PM 传感器每 5 分钟更新一次。

有关如何将设备与支持 Matter over Thread 的智能家居系统配对的说明，请参阅此处提供的手册：

扫描二维码打开手册：https://mt.lv/claire-help

![QR code linking to the Claire manual](/img/5db169fb86344481.png)

## 按钮控制 {#button-controls}

设备通过位于侧面的单个多功能按钮进行操作。所有菜单导航和设置均通过该按钮完成。

| 操作 | 位置 | 结果 |
| --- | --- | --- |
| 短按（50 ms – 3 s） | 主屏幕 | 切换到下一个显示布局 |
| 长按（3 s） | 主屏幕 | 打开设置菜单 |
| 短按（50 ms – 1 s） | 设置菜单 | 切换到下一个菜单选项 |
| 长按（1 s） | 设置菜单 | 确认高亮显示的菜单项 |
| 无按键（30 s 无操作） | 设置菜单 | 自动返回主屏幕 |

### 设置菜单 {#settings-menu}

在主屏幕上长按（3 s）该按钮以打开设置菜单。菜单包含以下项目：

- 配对码
- 温度单位
- Matter 的 VOC 单位
- 解除配对
- CO₂ 传感器校准
- 显示设置
- 返回（退出）

点按（50 ms – 1 s）可循环切换各设置项；长按（1 s）可确认某一项。若 30 秒内未检测到输入，屏幕将自动恢复为主界面布局。

#### 配对码 {#pairing-code}

导航到 **配对码** 并长按（1 s）。屏幕将显示 Matter QR 配对码。长按（1 s）或等待 30 秒超时，即可返回主屏幕。

#### 温度单位 {#temperature-unit}

导航到 **Temperature unit** 并按住（1 秒）。选择 Celsius (°C)、Fahrenheit (°F) 或 Back。按住（1 秒）保存单位并返回主屏幕。

#### Matter 的 VOC 单位 {#voc-unit-for-matter}

导航到 **VOC unit for Matter** 并按住（1 秒）。选择 ppm、µg/m³ 或 Back。按住（1 秒）确认并返回主屏幕。

:::note
VOC 单元会影响空气质量数据在不同平台上的显示方式。使用 **Google Home** 应用时，选择 **ppm**；使用 **Apple HomePod** 和 **Amazon Alexa** 应用时，选择 **µg/m³**。
:::

#### Unpairing

进入 **Unpairing** 并长按（1 s），屏幕将显示“Ready to unpair BLE/Matter”。

- 如果 30 秒超时，屏幕会恢复原状，且不会取消配对。
- 轻按（50 ms – 3 s）可取消配对；屏幕会确认成功。等待 5 秒超时或轻按即可返回。

:::note
如果 **Claire** 已与其他家庭配对，请记得先**取消配对**，否则可能会阻碍新的配对。
:::

#### CO₂ 传感器校准 {#co-sensor-calibration}

导航到 **CO₂ sensor calibration** 并按住（1 s）。将设备置于新鲜空气中（约 400 ppm CO₂），等待 60 秒。出现开始校准的提示时，轻按（50 ms – 3 s）确认（超时 3 分钟后自动回退）。等待校准完成；系统将自动重启。

#### 显示设置 {#display-settings}

导航到 **Display settings** 并按住（1 s）以进入屏幕首选项：

- **Display anti-burn in** – 选择 **Display anti-burn in**（按住 1 s）。轻点（50 ms – 1 s）可在 **Enabled** 和 **Disabled** 之间切换（默认 = **Disabled**），或（前往）Back。按住（1 s）保存选择。此功能适用于在强光环境中全天候运行的设备：每 15 分钟短暂刷新显示（几秒钟），以减少烧屏。正常使用时亮度会自动调整，并在夜间调暗，因此不太可能发生烧屏，该功能默认关闭。

- **Display brightness** – 选择 **Display brightness**（按住 1 s）。轻点（50 ms – 1 s）可在 **Automatic**（通过环境光传感器调整）和 **Manual**（默认 = **Automatic**）之间切换，或（前往）Back。按住（1 s）确认选择。在 **Manual** 下，可轻点（50 ms – 1 s）在 **Set brightness** 和 **Night mode** 之间切换（或前往 Back）。按住（1 s）选择所需项：
  - **Set brightness** – 轻点（50 ms – 1 s）在 **2%, 10%, 25%, 50%, 75%, 100%** 之间切换（或前往 Back）。
  - **Night mode** – 轻点（50 ms – 1 s）切换 **ON** 或 **OFF**（或前往 Back）。**ON** 使用设定的亮度，但在黑暗环境中会降至 2%；**OFF** 则无论环境多暗都保持设定的亮度。
    按住（1 s）确认选择。
- **Back** – 选择 **Back** 并按住（1 s）返回设备设置列表。

#### 退出菜单 {#exit-menu}

选择 **Back** 并按住（1 s）返回主屏幕。

### 固件升级 / 恢复出厂设置 / 重启 {#firmware-upgrade--factory-reset--reboot}

要访问此菜单，请在按住按钮的同时给设备上电。请在接通电源**之前**按住按钮，并在设备上电期间保持按住。

#### 固件升级 {#firmware-upgrade}

通过 GUI 升级固件：

**Claire**

1. 按住按钮的同时通过 USB 将设备连接到计算机 — 设备开机并打开 Firmware upgrade / Factory reset / Reboot 菜单。
2. 短按（50 ms – 1 s）进入 **Firmware Upgrade**，长按（1 s）进行选择。
3. 该屏幕可用于选择 **Start Firmware Upgrade**（或返回 Back）；在 **Start Firmware Upgrade** 上长按（1 s）。
4. 设备进入 DFU 模式，并在 PC 上显示为名为“DFU in FS Mode”的新 USB 设备。

**PC**

1. 使用基于 Chromium 的浏览器（**Chrome** 或 **Edge**）。
2. 在浏览器中打开固件升级 Web GUI：**https://mikrotik.com/download/iot**。
3. 在该页面上依次完成以下步骤：**Connect** 并**选择** USB 接口，然后 **Update device**。
4. 等待更新完成 — 过程中请勿断开设备连接。

:::note
**Ubuntu / Linux：** 在添加 MikroTik 的 **udev rule** 之前，浏览器无法访问该设备。尝试连接时，Web GUI 会显示错误并给出所需的操作说明 — 按其操作，然后重新连接设备并再次尝试上传。
:::

#### 恢复出厂设置 {#factory-reset}

轻按（50 ms – 1 s）切换至 **Factory Reset**，按住（1 s）进行选择。在 **Confirm Factory Reset** 上按住（1 s）；设备将重置并重启。

#### Reboot

轻按（50 ms – 1 s）切换至 **Reboot**，按住（1 s）重启设备。

:::note
当设备按钮被锁定时，需要使用 Factory Reset。
:::

## Claire 和 Google Nest {#claire-and-google-nest}

如果您的 Google Nest 音箱或显示屏带有 Thread 无线电，并希望将 Claire 与该生态系统配对：

### Claire

1. 按住侧边按钮 3 秒以打开菜单。选择 **Pairing code** 选项（可短按按钮 50ms 至 1s，以循环切换其他菜单设置）。选中 **Pairing code** 后，按住侧边按钮 1 秒，屏幕上将显示 **Matter 二维码**。

### Phone

1. 打开 Google **Home** 应用，然后依次点按 **(+)** **Add** → **(+)** **Device**：
2. 使用手机（摄像头）扫描 **Claire** 显示屏上显示的 **Matter 二维码**。
3. 按照其余提示完成配对过程。

## Claire 和 Apple HomePod {#claire-and-apple-homepod}

如果你有带 Thread 射频的 Apple HomePod 或 Apple TV，并希望将该设备与此生态系统配对：

### Claire

1. 按住侧面按钮 3 秒以打开菜单。选择 **Pairing code** 选项（短按按钮 50 ms 至 1 s 可在其他菜单设置之间切换）。选中 **Pairing code** 后，按住侧面按钮 1 秒，屏幕将显示 **Matter QR code**。

### iPhone

1. 打开 **Home** app 并轻点 **Add Accessory**（+）。
2. 使用 iPhone（摄像头）扫描 **Claire** 显示屏上显示的 **Matter QR code**。
3. 按照其余提示完成配对过程。

配对完成后，设备将出现在你的 Apple **Home** app 中，你可以在其中查看空气质量数据。

:::tip
如果配对设备时遇到问题，有时先重启 iPhone 会有所帮助。
:::

## Claire 和 Amazon Alexa {#claire-and-amazon-alexa}

如果有支持 Matter 的 Amazon Alexa 设备，并希望将 Claire 与该生态系统配对：

### Claire

1. 按住侧边按钮 3 秒打开菜单。选择 **Pairing code** 选项（短按按钮 50ms 至 1s 可在其他菜单设置之间切换）。选中 **Pairing code** 后，按住侧边按钮 1 秒，将显示 **Matter QR code**。

### Phone

1. 在 **Amazon Alexa app** 中，选择 **Add device** → **Other** → **Matter**，然后继续按步骤操作，最终将进入扫描二维码的步骤。
2. 使用手机（摄像头）扫描 **Claire** 显示屏上显示的 **Matter 二维码**。
3. 按照其余提示完成配对过程。

配对后，系统将要求设置多个设备/传感器（可将它们放入同一组）。

## 安装说明 {#mounting-instruction}

1. 要将设备安装在墙上并通过 DC 端子供电，请使用一字螺丝刀或美工刀拆下小盖板。连接 DC 电源线时，确保极性正确。不得反接极性。
2. 使用随附的安装模板标记墙壁支架所需的钻孔位置，如有需要，同时标记电缆入口孔。
    - 位置 1 – 使用防盗螺丝安装（建议用于公共场所安装）。使用两侧的两颗螺丝固定。
    - 位置 2 – 不使用防盗螺丝安装。
3. 对于混凝土或砖墙表面，使用 5 mm 钻头钻孔。
4. 安装支架：插入膨胀管，对齐支架，插入螺丝，然后拧紧。
5. 将设备安装到支架上。
6. 公共场所安装时，使用随附的防盗螺丝固定设备。使用 T9 Torx 批头拧紧螺丝。

![Wall mounting of the device in Position 1 and Position 2, with bracket, screws and wall plugs](/img/b16b32e4439ceeb0.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：Mikrotikls SIA, Unijas iela 2, Riga, LV-1039, 拉脱维亚，support@mikrotik.com。生产信息请见包装。

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## CE Declaration of Conformity

![CE mark](/img/6f53abac46c9e31f.jpg)

制造商：Mikrotikls SIA, Unijas iela 2, Riga, 拉脱维亚, LV1039。

Mikrotīkls SIA 特此声明，无线电设备 IAQM-THC2PV-W 和 IAQM-THC2PV-G 符合指令 2014/53/EU。欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products

## 英国合规声明 {#uk-compliance-notice}

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

本设备上的 CE 标志符合适用的英国法规要求。

### Bluetooth / IEEE 802.15.4 (LR-WPAN)

| (EN) Operating Frequency / output power (DE) Betriebsfrequenz / Ausgangsleistung (FR) Fréquence de fonctionnement / puissance de sortie (IT) Frequenza operativa / potenza di uscita (ES) Frecuencia de funcionamiento / potencia de salida (RU) Рабочая частота / выходная мощность | Bluetooth LE | 2400-2483.5 MHz / 8 dBm (Max EIRP) |
| --- | --- | --- |
| | IEEE 802.15.4 (LR-WPAN) | 2400-2483.5 MHz / 8 dBm (Max EIRP) |

**Bluetooth 认证产品**

![Bluetooth logo](/img/cf3c8d2919f980e2.webp)

本产品已成功完成 Bluetooth 认证流程。要了解 Bluetooth 认证产品的更多信息，请使用以下链接：https://launchstudio.bluetooth.com/Listings/Search

Bluetooth® 文字商标和徽标是 Bluetooth SIG, Inc. 拥有的注册商标，Mikrotikls SIA 对任何此类标记的使用均已获得许可。其他商标和商品名称均为其各自所有者的财产。

:::note

本设备的法规标签和制造商信息印在设备底部的标签上。
请参阅该标签以获取型号、序列号和合规标志。
:::

*注：此处包含的信息可能会发生变化。请访问 [www.mikrotik.com](https://www.mikrotik.com/) 上的产品页面以获取本文档的最新版本。*

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| IAQM-THC2PV-W, IAQM-THC2PV-G | TV7THC2PV |

本设备已经过测试，符合 FCC 规则第 15 部分对 B 类数字设备的限值要求。这些限值旨在为住宅安装环境中的有害干扰提供合理防护。

![FCC mark](/img/ce6fc3eb10b9a1e6.webp)

本设备会产生、使用并可能辐射射频能量，如果未按照说明进行安装和使用，可能会对无线电通信造成有害干扰。但是，并不保证在特定安装环境中不会发生干扰。如果本设备确实对无线电或电视接收造成有害干扰（可通过关闭和打开设备来判断），建议用户尝试通过以下一项或多项措施来纠正干扰：

- 调整接收天线的方向或位置。
- 增大设备与接收器之间的间距。
- 将设备连接到与接收器所接电路不同的插座上。
- 咨询经销商或有经验的无线电／电视技术人员以寻求帮助。

**FCC 警告：** 未经合规责任方明确批准的任何更改或修改，都可能导致用户无权操作本设备。

本设备符合 FCC 规则第 15 部分的规定。其运行须满足以下两个条件：(1) 本设备不得造成有害干扰；(2) 本设备必须接受任何接收到的干扰，包括可能导致意外运行的干扰。

*注：本设备已使用带屏蔽的线缆与外设进行测试。必须使用带屏蔽的线缆连接本设备，以确保符合要求。*

**射频辐射暴露：** 本 MikroTik 设备符合 FCC 针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与您的身体、职业用户或公众的距离不得小于 20 厘米。

## Innovation, Science and Economic Development Canada

| Model | IC ID |
| --- | --- |
| IAQM-THC2PV-W, IAQM-THC2PV-G | 7442A-THC2PV |

本设备包含符合加拿大创新、科学和经济发展部免许可 RSS 的免许可发射器/接收器。操作须满足以下两个条件：(1) 本设备不得造成干扰。(2) 本设备必须接受任何干扰，包括可能导致设备运行异常的干扰。

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

本 B 类数字设备符合加拿大 ICES-003 标准。

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**射频辐射暴露：** 本 MikroTik 设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与您的身体、职业用户或公众的距离不得小于 20 厘米。

**射频辐射暴露：** 本 MikroTik 设备符合 IC 针对非受控环境规定的辐射暴露限值。安装和操作本 MikroTik 设备时，与您的身体、职业用户或公众的距离不得小于 20 厘米。

\#92994
