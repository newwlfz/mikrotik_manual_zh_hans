---
sidebar_key: "hardware/grounding"
sidebar_position: 2
title: "接地"
description: "MikroTik RouterOS 设备的接地要求强调：应正确安装屏蔽电缆、避雷器，并使用 2.5-4 mm² 铜线和耐腐蚀连接器构建可靠的接地基础设施，包括 RouterBOARD 设备上的特定连接点。"
tags:
  - 'grounding'
source: https://manual.mikrotik.com/docs/hardware/grounding
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "接地"
---

将屏蔽线缆安装基础设施（塔架和桅杆）、天线以及路由器本身妥善接地。在所有外部天线线缆上安装避雷器，位置靠近天线或直接安装在天线上，以防止设备损坏和人身伤害。避雷器若未正确接地，则无法发挥作用。

接地时使用 2.5-4 mm² Cu（AWG 11–13）导线和耐腐蚀连接器。确保所用的接地基础设施完全可用，而不只是像某些安装中那样仅作摆设：

1. 对于屏蔽连接器，使用屏蔽线缆，因为屏蔽线缆能提供更好的抗干扰能力。
2. 将接地导线连接到 RouterBOARD 的接地线连接点（如果设备上有该连接点）。将此导线连接到塔架底座，并确保连接符合接地标准。在 RouterBOARD 室外机箱附近连接天线接地导线。可以将其与 RouterBOARD 使用的同一根接地导线接在一起。

## 屏蔽和非屏蔽 RJ45 端口 {#shielded-and-unshielded-rj45-ports}

### 带屏蔽端口的设备 {#device-with-shielded-ports}

![hEX router whose Ethernet ports have metal shields](/img/48f8692224741bf1.webp)

### 带非屏蔽端口的设备 {#device-with-unshielded-ports}

![hEX lite router whose Ethernet ports have no metal shields](/img/530cf2c71e14e527.png)

### 带屏蔽连接器的 PoE 注入器 {#poe-injector-with-shielded-connectors}

![Gigabit PoE injector with shielded RJ45 connectors](/img/deaecaccb525b0c4.webp)

## RouterBOARD 接地线连接点 {#routerboard-grounding-wire-attachment-points}

![LtAP with the grounding screw marked by a red circle on the mounting flange](/img/c43fbb0b3ab9927f.webp)

![Board inside an outdoor case with the grounding screw marked by a red circle](/img/c43fbb0b3ab9927f.webp)

![Grounding screw with a wing nut and a serrated washer](/img/01c1bd7ce52982e8.webp)

:::info
请勿使用正极连接到保护接地（PE）的供电设备（PSE）为 MikroTik 设备供电。否则可能造成短路，危及人身安全并损坏设备。
:::
