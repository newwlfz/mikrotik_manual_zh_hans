---
sidebar_key: "hardware/s-plus-rj10-general-guidance"
sidebar_position: 11
title: "S+RJ10 通用指南"
description: "S+RJ10 是 MikroTik 的 6 速 RJ45 SFP+ 模块，可通过铜缆提供 10 Gbps 速率，并给出其在 MikroTik 设备中的使用指导，包括与光模块同时使用或在密集型 SFP+ 插槽中使用时，为防止过热而推荐的安装位置。"
tags:
  - 's-rj10'
  - 'transceiver-cooling'
source: https://manual.mikrotik.com/docs/hardware/s-plus-rj10-general-guidance
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:46:58.961Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "S+RJ10 通用指南"
---

## 摘要 {#summary}

[MikroTik S+RJ10](https://mikrotik.com/product/s_rj10) 是一款独特的 6 速 RJ-45 SFP+ 模块，采用 Marvell 88X3310P 收发器。使用双绞线铜缆时，其速率最高可达 10 Gbps。目前所有配备 SFP+ 插槽的 MikroTik 设备均支持 S+RJ10 模块。本文为在采用被动和主动散热的 MikroTik 设备中使用 S+RJ10 提供指南。

## 通用指南 {#general-guidance}

### 产品规格 {#product-specification}

该收发器的平均功耗为 2.7 W（10GBASE-T，30 m 链路），与最大功耗为 0.8 W 的 [S+85DLC03D](https://mikrotik.com/product/Splus85DLC03D) 光模块相比相对较高。工作温度为 0 至 +70 C，但收发器本身可升温至 90 C。

### S+RJ10 在设备中的定位 {#srj10-positioning-in-devices}

由于工作温度较高，建议在使用 S+RJ10 收发器时，在其之间保留一个光模块或未使用的 SFP+ 接口。请参阅收发器支持距离的[对比表](/docs/wired-connections/mikrotik-wired-interface-compatibility#srj10)。

如前所述，S+RJ10 的发热量高于普通收发器，将它们并排使用可能导致过热，尤其是在具有 4 个线性排列的 SFP 插槽的设备中。建议每隔一个接口安装一个 S+RJ10，并在它们之间保留一个光模块或空端口。

![Front of a switch with 16 SFP+ ports, S+RJ10 modules in every second port of the first eight](/img/c4b6662ea4dfd009.webp)

即使使用带有独立 SFP+ 笼的设备（例如 CRS309-1G-8S+），仍不建议将 S+RJ10 收发器相邻部署。每隔一个接口使用 S+RJ10，以避免收发器过热，过热可能导致不可预测的行为。

![Recommended placement: S+RJ10 modules in every second SFP+ port of a CRS309-1G-8S+](/img/2d992e1b7e676ab7.webp)Recommended S+RJ10 placement![Placement to avoid: four S+RJ10 modules side by side in adjacent SFP+ cages](/img/a6b05df0baa08711.webp)It is not recommended to place transceivers side by side

带有 4 块或 8 块一组 SFP+ 笼的设备也不例外。建议每个 4xSFP+ 笼块使用一个 S+RJ10 收发器，并避免将它们并排安装。插入 S+RJ10 收发器后，至少留出一个空的垂直行（不安装 S+RJ10）。

![Switch front with blocks of SFP cages and a few modules spread apart, not side by side](/img/ed806fb16ee9ffe7.webp)Recommended S+RJ10 placement![Switch front with SFP cages and a few S+RJ10 modules, leaving neighbouring ports empty](/img/2bbeed8af60d549a.webp)We do not recommend placing transceivers side by side

## 并排使用 S+RJ10 或配合被动散热设备使用 {#using-the-srj10-side-by-side-or-with-passive-cooling-devices}

有时可能无法采用推荐的收发器布局。在两个或更多 S+RJ10 收发器相邻插入，或在被动散热设备中使用模块的情况下，网络管理员必须确保额外散热。应增加设备周围的气流，或降低整体环境温度，以使收发器温度保持在推荐范围内。
