---
title: "IAQM-THC2PV-W and IAQM-THC2PV-G"
slug: /iaqm-thc2pv-w-and-iaqm-thc2pv-g
source: https://manual.mikrotik.com/hardware/iaqm-thc2pv-w-and-iaqm-thc2pv-g
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T18:59:40.157Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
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

Tap (50 ms – 1 s) to reach **Factory Reset** and hold (1 s) to select it. Hold (1 s) on **Confirm Factory Reset**; the device resets and reboots.

#### Reboot

Tap (50 ms – 1 s) to reach **Reboot** and hold (1 s) to reboot the device.

:::note
Factory Reset is necessary for situations where the device button is locked.
:::

## Claire and Google Nest

If you have a Google Nest speaker or display with a Thread radio and would like to pair Claire with this ecosystem:

### Claire

1. Hold the side button for 3 seconds to open the menu. Choose **Pairing code** option (you can short press the button for 50ms to 1s to cycle through the other menu settings). With **Pairing code** selected, press side button for 1 second and it will display the **Matter QR code**.

### Phone

1. Open Google **Home** app and tap **(+)** **Add** → **(+)** **Device**:
2. Scan the **Matter QR code** shown on the **Claire**'s display with your phone (camera).
3. Follow the remaining prompts to complete the pairing process.

## Claire and Apple HomePod

If you have an Apple HomePod or Apple TV with a Thread radio and would like to pair the device with this ecosystem:

### Claire

1. Hold the side button for 3 seconds to open the menu. Choose **Pairing code** option (you can short press the button for 50ms to 1s to cycle through the other menu settings). With **Pairing code** selected, press side button for 1 second and it will display the **Matter QR code**.

### iPhone

1. Open **Home** app and tap **Add Accessory** (+).
2. Scan the **Matter QR code** shown on the **Claire**'s display with your iPhone (camera).
3. Follow the remaining prompts to complete the pairing process.

Once paired, the device will appear in your Apple **Home** app, and you can view air quality data from there.

:::tip
If you have trouble pairing the device, sometimes it is beneficial to restart your iPhone first.
:::

## Claire and Amazon Alexa

If you have an Amazon Alexa device (that supports Matter) and would like to pair Claire with this ecosystem:

### Claire

1. Hold the side button for 3 seconds to open the menu. Choose **Pairing code** option (you can short press the button for 50ms to 1s to cycle through the other menu settings). With **Pairing code** selected, press side button for 1 second and it will display the **Matter QR code**.

### Phone

1. In the **Amazon Alexa app**, select **Add device** → **Other** → **Matter**, then continue with the steps, which will lead you to scan the QR code.
2. Scan the **Matter QR code** shown on the **Claire**'s display with your phone (camera).
3. Follow the remaining prompts to complete the pairing process.

After pairing, you will be asked to set up multiple devices/sensors (you can put them into the same group).

## Mounting instruction

1. To mount the device on a wall and supply power via the DC terminal, remove the small cover using a flat-head screwdriver or a utility knife. Ensure correct polarity when connecting the DC power wires. Do not reverse the polarity.
2. Use the supplied mounting template to mark the required drill holes for the wall bracket and, if needed, the cable entry hole.
    - Position 1 – mounting with the security screw (recommended for public installations). Use two screws at the sides for fixation.
    - Position 2 – mounting without the security screw.
3. For concrete or brick surfaces, drill the holes using a 5 mm drill bit.
4. Install the mounting bracket: insert wall plugs, align the bracket, insert the screws, and tighten firmly.
5. Attach the device to the mounting bracket.
6. For public installations, secure the device using the included security screw. Use a T9 Torx drive bit to tighten the screw.

![Wall mounting of the device in Position 1 and Position 2, with bracket, screws and wall plugs](/img/b16b32e4439ceeb0.webp)

## Eurasian Conformity Mark

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

Изготовитель: Mikrotikls SIA, Unijas iela 2, Riga, LV-1039, Латвия, support@mikrotik.com. Сделано см. на упаковке.

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## CE Declaration of Conformity

![CE mark](/img/6f53abac46c9e31f.jpg)

Manufacturer: Mikrotikls SIA, Unijas iela 2, Riga, Latvia, LV1039.

Hereby, Mikrotīkls SIA declares that the radio equipment IAQM-THC2PV-W and IAQM-THC2PV-G is in compliance with Directive 2014/53/EU. The full text of the EU declaration of conformity is available at the following internet address: https://mikrotik.com/products

## UK compliance notice

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

The CE marking on this device satisfies the requirements of applicable UK regulations.

### Bluetooth / IEEE 802.15.4 (LR-WPAN)

| (EN) Operating Frequency / output power (DE) Betriebsfrequenz / Ausgangsleistung (FR) Fréquence de fonctionnement / puissance de sortie (IT) Frequenza operativa / potenza di uscita (ES) Frecuencia de funcionamiento / potencia de salida (RU) Рабочая частота / выходная мощность | Bluetooth LE | 2400-2483.5 MHz / 8 dBm (Max EIRP) |
| --- | --- | --- |
| | IEEE 802.15.4 (LR-WPAN) | 2400-2483.5 MHz / 8 dBm (Max EIRP) |

**Bluetooth Qualified Product**

![Bluetooth logo](/img/cf3c8d2919f980e2.webp)

This product has successfully completed Bluetooth Qualification Process. For more information on Bluetooth Qualified products please use the following link: https://launchstudio.bluetooth.com/Listings/Search

The Bluetooth® word mark and logos are registered trademarks owned by Bluetooth SIG, Inc. and any use of such marks by Mikrotikls SIA is under license. Other trademarks and trade names are those of their respective owners.

:::note

The regulatory label and manufacturer information for this device are printed on a label affixed to the bottom of the unit.
Please refer to this label for the model number, serial number, and compliance markings.

:::

*Note. The information contained here is subject to change. Please visit the product page on [www.mikrotik.com](https://www.mikrotik.com/) for the most up to date version of this document.*

## Federal Communication Commission Interference Statement

| Model | FCC ID |
| --- | --- |
| IAQM-THC2PV-W, IAQM-THC2PV-G | TV7THC2PV |

This equipment has been tested and found to comply with the limits for a Class B digital device, pursuant to Part 15 of the FCC Rules. These limits are designed to provide reasonable protection against harmful interference in a residential installation.

![FCC mark](/img/ce6fc3eb10b9a1e6.webp)

This equipment generates, uses, and can radiate radio frequency energy and, if not installed and used in accordance with the instructions, may cause harmful interference to radio communications. However, there is no guarantee that interference will not occur in a particular installation. If this equipment does cause harmful interference to radio or television reception, which can be determined by turning the equipment off and on, the user is encouraged to try to correct the interference by one or more of the following measures:

- Reorient or relocate the receiving antenna.
- Increase the separation between the equipment and receiver.
- Connect the equipment into an outlet on a circuit different from that to which the receiver is connected.
- Consult the dealer or an experienced radio/TV technician for help.

**FCC Caution:** Any changes or modifications not expressly approved by the party responsible for compliance could void the user’s authority to operate this equipment.

This device complies with Part 15 of the FCC Rules. Operation is subject to the following two conditions: (1) This device may not cause harmful interference, and (2) this device must accept any interference received, including interference that may cause undesired operation.

*Note: This unit was tested with shielded cables on the peripheral devices. Shielded cables must be used with the unit to ensure compliance.*

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the FCC radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 20 centimeters from your body, occupational user, or the general public.

## Innovation, Science and Economic Development Canada

| Model | IC ID |
| --- | --- |
| IAQM-THC2PV-W, IAQM-THC2PV-G | 7442A-THC2PV |

This device contains license-exempt transmitter(s)/receiver(s) that comply with Innovation, Science and Economic Development Canada’s license-exempt RSS(s). Operation is subject to the following two conditions: (1) This device may not cause interference. (2) This device must accept any interference, including interference that may cause undesired operation of the device.

L’émetteur/récepteur exempt de licence contenu dans le présent appareil est conforme aux CNR d’Innovation, Sciences et Développement économique Canada applicables aux appareils radio exempts de licence. L’exploitation est autorisée aux deux conditions suivantes: 1) L’appareil ne doit pas produire de brouillage; 2) L’appareil doit accepter tout brouillage radioélectrique subi, même si le brouillage est susceptible d’en compromettre le fonctionnement.

This Class B digital apparatus complies with Canadian ICES-003.

Cet appareil numérique de la classe [B] est conforme à la norme NMB-003 du Canada.

CAN ICES-003 (B) / NMB-003 (B)

**Exposure to Radio Frequency Radiation:** This MikroTik equipment complies with the IC radiation exposure limits set forth for an uncontrolled environment. This MikroTik device should be installed and operated no closer than 20 centimeters from your body, occupational user, or the general public.

**Exposition aux rayonnements de radiofréquence :** cet équipement MikroTik est conforme aux limites d’exposition aux rayonnements IC définies pour un environnement non contrôlé. Cet appareil MikroTik doit être installé et utilisé à moins de 20 centimètres de votre corps, de l’utilisateur professionnel ou du grand public.

\#92994
