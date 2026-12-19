---
sidebar_key: "hardware/grounding"
sidebar_position: 2
title: "接地"
description: "MikroTik RouterOS 设备的接地要求强调：应正确安装屏蔽电缆、避雷器，并使用 2.5-4 mm² 铜线和耐腐蚀连接器构建可靠的接地基础设施，包括 RouterBOARD 设备上的特定连接点。"
tags:
  - 'grounding'
source: https://manual.mikrotik.com/docs/hardware/grounding
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:46:58.961Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "接地"
---

## 简介 {#introduction}

屏蔽电缆安装基础设施（铁塔和桅杆）、天线以及路由器本身必须正确接地。所有外部天线电缆上（天线附近或天线本体上）必须安装避雷器，以防设备损坏和人身伤害。请注意，避雷器如果未正确接地，将不会有效。

接地时请使用 2.5-4 mm² Cu（AWG 11–13）导线，并配用耐腐蚀连接器。请确保所使用的接地基础设施完全有效（而不只是摆设，正如在某些安装中所见）：

1. 对于屏蔽连接器，请使用屏蔽电缆，因为它们具有更好的抗扰度。
2. 接地线应连接到 RouterBOARD 的接地线连接点（如果设有该连接点）。然后，该导线应连接到塔基，并确保连接符合接地标准。天线的接地线应连接在 RouterBOARD 室外机箱附近，并可与 RouterBOARD 所用的同一条接地线相连。

## 屏蔽 RJ45 端口与非屏蔽 RJ45 端口 {#shielded-rj45-port-vs-unshielded-rj45-port}

### 带屏蔽端口的设备 {#device-with-shielded-ports}

![shielded.png](/img/48f8692224741bf1.webp)
![hEX router front panel with five Ethernet ports](/img/530cf2c71e14e527.png)

### 带非屏蔽端口的设备 {#device-with-unshielded-ports}

![unshielded.png](/img/7b2658fdb11cb76d.webp)

### 带屏蔽连接器的 PoE 注入器 {#poe-injector-with-shielded-connectors}

![poeinjector.png](/img/deaecaccb525b0c4.webp)

## RouterBOARD 接地线连接点 {#routerboard-grounding-wire-attachment-points}

![LtAP with the grounding screw marked by a red circle on the mounting flange](/img/c43fbb0b3ab9927f.webp)

![screw1.png](/img/01c1bd7ce52982e8.webp)

![screw2.png](/img/0d587a5baaa43769.webp)

:::info
如果供电设备（Power Sourcing Equipment，PSE）为 MikroTik 设备供电，请勿使用正极连接到保护接地（Protective Earth，PE）的 PSE。否则可能导致短路，对人身和设备造成伤害。
:::
