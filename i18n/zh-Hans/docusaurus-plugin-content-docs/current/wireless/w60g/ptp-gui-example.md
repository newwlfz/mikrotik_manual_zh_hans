---
sidebar_key: "wireless/w60g/ptp-gui-example"
sidebar_position: 6
title: "PtP GUI 示例"
description: "本指南演示如何使用 WinBox 在两台 MikroTik W60G 设备之间配置透明无线网桥，涵盖接口设置、创建网桥、为网桥与 station 两种角色配置无线模式，以及额外的安全建议。"
tags:
  - 'bridging'
  - 'wireless'
  - 'winbox'
source: https://manual.mikrotik.com/docs/wireless/w60g/ptp-gui-example
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "PtP GUI 示例"
---

## 摘要 {#summary}

本示例演示如何在 GUI 中将一台 W60G 设备配置为到另一台设备的透明无线网桥。

示例在空配置状态下使用 [WinBox](https://mikrotik.com/download) 工具完成。

## 连接到设备 {#connect-to-the-device}

配置重置后，只能使用 mac-telnet 连接。在 WinBox 主界面中点击 Neighbours，选择设备的 MAC 地址，然后点击 Connect：

![WinBox login window with the Neighbors tab and the device MAC address highlighted](/img/35b82e384ea98fed.webp)

## 配置网桥 {#configure-bridge}

添加新网桥并为其分配网桥成员。这样无需路由即可将以太网流量传递到 W60G 接口：

1. 打开 Bridge 子菜单；
2. 点击“+”添加新网桥；
3. 应用更改。

![WinBox Bridge menu with the add button and the new bridge dialog with Apply highlighted](/img/c99185067ee63bea.webp)

将接口成员（ether1 和 wlan60-1）添加到新建的网桥：

1. 点击 Ports 子菜单；
2. 使用“+”添加新成员；
3. 选择正确的接口；
4. 应用设置。

![WinBox Bridge Ports dialog adding the wlan60-1 interface to bridge1](/img/d0275e2820cf50b4.webp)

![WinBox Bridge Ports dialog adding the ether1 interface to bridge1](/img/2d6695312a5e1d14.webp)

## 设置无线连接 {#set-up-wireless-connection}

前面说明的所有步骤对 **bridge** 和 **station** 设备完全相同。配置无线接口时需要使用不同的模式。

按如下方式配置 **bridge** 设备：

1. 打开 Interface 菜单；
2. 双击 wlan60-1 接口；
3. 进入 Wireless 子菜单，将 mode 设置为 **bridge**；
4. 设置 SSID、password 和 region；
5. 在“Put Stations In Bridge”下选择之前创建的网桥；
6. 应用更改；
7. 点击 enable 开始发送。

![WinBox wlan60-1 wireless dialog in bridge mode with SSID, password, region and Enable highlighted](/img/7d465133495ed1ce.webp)

按以下方式配置 **station** 设备：

1. 打开 Interface 菜单；
2. 双击 wlan60-1 接口；
3. 进入 Wireless 子菜单，将 mode 设置为 **station bridge**；
4. 设置 SSID 和 password；
5. 应用更改；
6. 点击 enable 开始发送。

![WinBox wlan60-1 dialog with mode station bridge, SSID, password and region highlighted, plus Apply and Enable](/img/a09cd3c87e452fe7.webp)

## 附加配置 {#additional-configuration}

接口从灰色状态启用后即变为活动状态。

应在完成前面说明的所有步骤后再建立链路。建议在两台设备上都设置管理员密码。

要创建点对多点配置：网桥设备上必须设置为 ap-bridge，站点则设置为 station-bridge。
