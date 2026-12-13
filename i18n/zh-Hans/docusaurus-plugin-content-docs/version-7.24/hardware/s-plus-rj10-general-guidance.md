---
title: "S+RJ10 general guidance"
description: 'S+RJ10 is a MikroTik 6-speed RJ45 SFP+ module offering 10 Gbps speeds via copper cables, with guidance on its use in MikroTik devices, including recommended placement to prevent overheating when used alongside optical transceivers or in high-density SFP+ cages.'
tags:
  - 's-rj10'
  - 'transceiver-cooling'
source: https://manual.mikrotik.com/docs/7.24/hardware/s-plus-rj10-general-guidance
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T15:02:38.837Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

### 摘要 {#summary}

[MikroTik S+RJ10](https://mikrotik.com/product/s_rj10) 是一款独特的 6 速 RJ-45 SFP+ 模块，采用 Marvell 88X3310P 收发器。使用双绞线铜缆时，其速率最高可达 10 Gbps。目前所有配备 SFP+ 插槽的 MikroTik 设备均支持 S+RJ10 模块。本文为在采用被动和主动散热的 MikroTik 设备中使用 S+RJ10 提供指南。

### 通用指导 {#general-guidance}

#### 产品规格 {#product-specification}

The average power consumption of the transceiver is 2.7 W (10GBASE-T, 30 m link) which is relatively high compared with the [S+85DLC03D](https://mikrotik.com/product/Splus85DLC03D) optical module with a maximum 0.8W power consumption. The operating temperature is 0 to +70 C, but the transceiver itself can heat up to 90 C.

#### S+RJ10 Positioning in devices

Due to high operating temperatures, it is recommended to use S+RJ10 transceivers while an optical transceiver or an unused SFP+ interface is in between them. Take a look at the transceivers' capable distance [comparison table](/docs/wired-connections/mikrotik-wired-interface-compatibility#srj10).

As mentioned, S+RJ10 heat up more than regular transceivers, and keeping them side by side can result in overheating, especially in devices with 4 linear SFP cages. It is recommended to place S+RJ10 in every second interface while keeping an optical transceiver or an empty port in between them.

![](/img/c4b6662ea4dfd009.webp)

Even when using devices that come with separated SFP+ cages, for example, CRS309-1G-8S+, it is still not recommended to deploy the S+RJ10 transceivers beside each other. Use S+RJ10 in every second interface to avoid transceiver overheating, which may cause unpredictable behavior.

![](/img/2d992e1b7e676ab7.webp)Recommended S+RJ10 placement![](/img/a6b05df0baa08711.webp)It is not recommended to place transceivers side by side

Devices that come with 4 or 8-block SFP+ cages are not exceptions. It is recommended to use one S+RJ10 transceiver per 4xSFP+ cage block and avoid placing them side by side. Keep at least one vertical row empty (without S+RJ10) after plugging the S+RJ10 transceiver.

![](/img/ed806fb16ee9ffe7.webp)Recommended S+RJ10 placement![](/img/2bbeed8af60d549a.webp)We do not recommend placing transceivers side by side

### Using the S+RJ10 Side by Side or with passive cooling devices

There might be situations when it is not possible to use the recommended layout of the transceivers. In such cases where two or more S+RJ10 transceivers are plugged in beside one another or modules are used in passive cooling devices, the network administrator has to ensure additional cooling. The airflow around the device should be increased or the overall ambient temperature should be lowered to keep the temperature of the transceivers within the recommended range.
