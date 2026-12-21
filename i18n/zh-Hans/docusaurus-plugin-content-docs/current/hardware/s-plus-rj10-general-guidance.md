---
sidebar_key: "hardware/s-plus-rj10-general-guidance"
sidebar_position: 11
title: "S+RJ10 通用指南"
description: "S+RJ10 是 MikroTik 的 6 速 RJ45 SFP+ 模块，可通过铜缆提供 10 Gbps 速率，并给出其在 MikroTik 设备中的使用指导，包括与光模块同时使用或在密集型 SFP+ 插槽中使用时，为防止过热而推荐的安装位置。"
tags:
  - 's-rj10'
  - 'transceiver-cooling'
source: https://manual.mikrotik.com/docs/hardware/s-plus-rj10-general-guidance
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "S+RJ10 通用指南"
---

## 摘要 {#summary}

[MikroTik S+RJ10](https://mikrotik.com/product/s_rj10) 是一款基于 Marvell 88X3310P 收发器的 6 速 RJ45 SFP+ 模块。它通过双绞铜缆提供最高 10 Gbps 的速率。所有当前带有 SFP+ 插槽的 MikroTik 设备均支持 S+RJ10 模块。本页给出在采用被动散热和主动散热的 MikroTik 设备中使用 S+RJ10 的指导。

## 一般指导 {#general-guidance}

### 产品规格 {#product-specification}

该收发器的平均功耗为 2.7 W（10GBASE-T，30 m 链路）。与最大功耗为 0.8 W 的 [S+85DLC03D](https://mikrotik.com/product/Splus85DLC03D) 光模块相比，这一功耗较高。工作温度为 0 至 +70 °C，但收发器本身可升温至 90 °C。

### S+RJ10 在设备中的安装位置 {#srj10-positioning-in-devices}

由于工作温度较高，应在 S+RJ10 收发器之间保留一个光模块或一个未使用的 SFP+ 接口。有关收发器支持的距离，请参阅[对照表](../wired-connections/mikrotik-wired-interface-compatibility.md#srj10)。

S+RJ10 收发器的发热量高于其他收发器。并排安装时它们可能过热，在具有 4 个线性 SFP 插槽的设备中尤其如此。请每隔一个接口安装一个 S+RJ10，并在它们之间放置一个光模块或留空一个端口。

![Front of a switch with 16 SFP+ ports, S+RJ10 modules in every second port of the first eight](/img/c4b6662ea4dfd009.webp)

具有独立 SFP+ 插槽的设备（例如 CRS309-1G-8S+）也不例外：同样不要在这些设备上将 S+RJ10 收发器相邻安装。请每隔一个接口使用一个 S+RJ10，以避免收发器过热，过热可能导致不可预测的行为。

![Recommended placement: S+RJ10 modules in every second SFP+ port of a CRS309-1G-8S+](/img/2d992e1b7e676ab7.webp)

*推荐的 S+RJ10 安装位置*

![Placement to avoid: four S+RJ10 modules side by side in adjacent SFP+ cages](/img/a6b05df0baa08711.webp)

*应避免的安装方式：收发器并排*

具有 4 块或 8 块 SFP+ 笼的设备也不例外。每 4xSFP+ 笼块使用一个 S+RJ10 收发器，且不要将它们并排放置。在装有 S+RJ10 收发器的端口之后，至少保留一个垂直行为空（不安装 S+RJ10）。

![Switch with two rows of SFP cages, S+RJ10 modules in ports 2, 3, 12 and 15, none directly beside or above another](/img/ed806fb16ee9ffe7.webp)

*推荐的 S+RJ10 安装方式*

![Switch with two rows of SFP cages, S+RJ10 modules in ports 2 and 3 and in ports 9 and 10, one directly above another](/img/2bbeed8af60d549a.webp)

*应避免的安装方式：收发器并排*

## 并排使用 S+RJ10 或在被动散热设备中使用 {#use-srj10-side-by-side-or-in-passively-cooled-devices}

有时无法采用推荐的布局。当两个或多个 S+RJ10 收发器相邻插入时，或在被动散热设备中使用这些模块时，必须提供额外散热。增加设备周围的气流或降低环境温度，使收发器温度保持在推荐范围内。
