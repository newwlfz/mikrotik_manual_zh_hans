---
title: "mANT 系列"
slug: /mant-series
source: https://manual.mikrotik.com/hardware/mant-series
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T14:36:35.545Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "mANT 系列"
---

本指南可下载为 <a href="/assets/files/mant-series-df9ad6870463f468b62db035d32bdc35.pdf" target="_blank" rel="noopener">PDF 文件</a>。

:::info[本文包含]

- **[mANT 15s](https://mikrotik.com/product/MTAS-5G-15D120)**（MTAS-5G-15D120）
- **[mANT 19S](https://mikrotik.com/product/MTAS-5G-19D120)**（MTAS-5G-19D120）
:::

![mANT series](/img/45d623b2886f4717.webp)

mANT 是一款双极化扇区天线，配备两个 RP-SMA 连接器，波束宽度为 120°。它有 15 dBi 和 19 dBi 两种型号，可与 BaseBox、NetBox、NetMetal 及其他室外无线设备配合使用。完整规格和宣传册请参阅 [mANT 15s](https://mikrotik.com/product/MTAS-5G-15D120) 和 [mANT 19S](https://mikrotik.com/product/MTAS-5G-19D120) 产品页面。

## 安全警告 {#safety-warnings}

- 在对任何设备进行操作之前，请了解与电路相关的危险，并熟悉防止事故的常规做法。
- 在将系统连接到电源之前，请阅读安装说明。
- 本设备应由受过培训的合格人员按照本安装说明进行安装。安装人员负责就安装结构的完整性取得当地主管部门或检验部门要求的任何当地或国家安全检查。
- 在任意墙面安装接入点的所有安装方式均须获得当地管辖部门的认可。
- 设备的安装必须符合当地和国家的电气规范。
- 本设备设计为在室外安装在立杆上。开始安装前，请仔细阅读安装说明。未使用正确的硬件和配置，或未遵循正确的操作步骤，可能导致人员处于危险境地并损坏系统。
- 我们无法保证不会因天线使用不当而发生事故或损坏。请谨慎使用本产品，风险自负。
- 将天线连接到 MikroTik 设备时，请将设备更新到最新的 RouterOS 版本，以确保符合当地主管部门的规定。
- 客户有责任遵守当地国家的规定，包括在合法频率信道内工作、输出功率、布线要求以及动态频率选择（DFS）要求。所有 MikroTik 无线电天线必须由专业人员安装。

## 快速入门 {#quickstart}

- 手动拧松盖板螺钉并打开盖板；
- 将线缆连接到天线的 RP-SMA 接口；
- 确认设备已断电，然后将线缆连接到设备；
- 安装并固定组件，参见[安装](./hardware/mant-series/#mounting)；
- 将天线接地，参见[接地](./hardware/mant-series/#grounding)；
- 将线缆固定在桅杆上，以免其重量拉扯接头。

## 安装 {#mounting}

### mANT 15s

mANT 15s 随附 quickMOUNT PRO 适配器，可使用随附的螺丝将其固定在墙上，或使用随附的金属安装环将其固定在杆上。QuickMount 支持对天线进行水平和垂直方向的调节。

![mANT 15s antenna on a pole with the quickMOUNT PRO bracket](/img/5e9c3b20fa6ecb3a.webp)

1. 将 QuickMount 安装到天线背面；
2. 将天线固定到杆上；
3. 使用随附的钢制夹具固定。夹紧直径为 35-70 mm。

![mANT antenna on a pole with the bracket, numbered arrows at the bolts and clamp](/img/f1b9c851a1837362.webp)

![Close-up of the quickMOUNT PRO bracket on a pole](/img/006d6b97c4c91436.webp)

避免将松动的以太网线缆连接到以太网端口。应将线缆固定在墙上或杆上，距离天线不超过 2 m，以免线缆重量拉扯端口或导致接头脱落。请使用 Cat6 屏蔽线缆。

### mANT 19S

mANT 19S 随附金属杆支架，可夹紧在金属杆上。

1. 将安装底座固定到天线背面；
2. 用安装支架将天线固定到立杆上；
3. 用支架和螺钉固定天线；
4. 调整对准方向。

![mANT 19S antenna on a pole with brackets, numbered arrows at the bolts](/img/605f9373d3b55718.webp)

避免将松散的线缆连接到连接器。将线缆固定在墙壁或立杆上，距离天线不超过 2 m，以免线缆重量拉扯连接器或使其脱落。

## 接地 {#grounding}

安装基础设施（铁塔和桅杆）以及路由器本身必须正确接地。天线的外壳门后方有一个接地线固定螺钉。将接地线连接到接地螺钉，然后将另一端连接到已接地的桅杆。这可显著降低 ESD 和雷击损坏的风险。

![Open case door with the cable connectors and a red arrow at the grounding screw](/img/f5b76b224e6106fb.webp)

天线包含接地连接（标记为 ⏚）。

## 打开盖板 {#opening-the-cover}

打开盖板时，用手逆时针转动手拧螺钉并将其提起。

![Drawing of the antenna cover with the captive screw](/img/c9aa40a174a2b89d.webp)

## 随附部件 {#included-parts}

![Included parts: quickMOUNT PRO, K-41 screw kit and metal ring](/img/2da781ba7a16e5d7.webp)

- mANT 15s 附带 quickMOUNT PRO。
- mANT 19S 附带金属 U 型螺栓安装件。

## 配件 {#accessories}

flex-guide 线缆可单独购买：

![Blue flex-guide cable with connectors at both ends](/img/beb93a76913dfa9e.webp)

## 规格 {#specifications}

| 参数 | mANT 15s | mANT 19S |
| --- | --- | --- |
| **产品代码** | MTAS-5G-15D120 | MTAS-5G-19D120 |
| **频率范围** | 5.17-5.825 GHz | 5.17-5.825 GHz |
| **增益** | 15 dBi | 19 dBi |
| **波束宽度** | 方位角 120°，俯仰角 10° | 方位角 120°，俯仰角 5° |
| **极化方式** | 垂直和水平 | 垂直和水平 |
| **连接器** | 两个 RP-SMA | 两个 RP-SMA |
| **交叉极化** | > 30 dB | > 30 dB |
| **前后比** | > 30 dB | > 30 dB |
| **端口间隔离度** | 最小值 > 40 dB | 最小值 > 40 dB |
| **VSWR** | 典型值 1.43，最大值 1.8 | 典型值 1.43，最大值 1.8 |
| **尺寸** | 140 × 348 × 82 mm | 152 × 598 × 78 mm |
| **重量** | 734 g | 1270 g |
| **安装方式** | quickMOUNT PRO，SXT 类型 | 金属 U 型螺栓抱杆支架 |

有关该产品的更多信息、规格和图片，请访问以下网页：https://mikrotik.com/product/MTAS-5G-15D120 和 https://mikrotik.com/product/MTAS-5G-19D120

## 安全须知 {#safety-notice}

为避免污染环境，请将设备与生活垃圾分开，并以安全方式处置，例如送至指定的废弃物处置场所。请熟悉将设备妥善运送至所在地区指定处置场所的相关流程。

## UKCA marking

![UKCA mark](/img/5d0fc80f851cbbdf.webp)

## 欧亚符合性标志 {#eurasian-conformity-mark}

Информация о дате изготовления устройства указана в конце серийного номера на его наклейке через дробь. Первая цифра означает номер года (последняя цифра года), две последующие означают номер недели.

制造商：MikroTikls SIA，Aizkraukles iela 23，里加，LV-1006，拉脱维亚，support@mikrotik.com。中国、拉脱维亚或立陶宛制造。见包装。

Для получения подробных сведений о гарантийном обслуживании обратитесь к продавцу. Информация об импортерах продукции MikroTik в Российскую Федерацию: https://mikrotik.com/buy/europe/russia

Продукты MikroTik, которые поставляются в Евразийский таможенный союз, оцениваются с учетом соответствующих требований и помечены знаком EAC, как показано ниже:

![EAC conformity mark](/img/984ad54320693690.webp)

## Norma Oficial Mexicana

EFICIENCIA ENERGETICA CUMPLE CON LA NOM-029-ENER-2017.

本设备的运行须满足以下两个条件：

- 本设备或装置可能不会造成有害干扰，并且。
- 本设备必须接受任何干扰，包括可能导致其非预期运行的干扰。

制造商：MikroTikls SIA, Brivibas gatve 214i, Riga, LV-1039, Latvia。

原产国：拉脱维亚；立陶宛；中国（中华人民共和国）；美利坚合众国；墨西哥。

如需咨询区域相关问题，请联系当地经销商。进口商列表可在主页上查看：https://mikrotik.com/buy/latinamerica/mexico。

## CE Declaration of Conformity

制造商：Mikrotīkls SIA，Brivibas gatve 214i Riga, Latvia, LV1039。

欧盟符合性声明的全文可在以下网址获取：https://mikrotik.com/products
