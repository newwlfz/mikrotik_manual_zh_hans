---
sidebar_key: "wireless/w60g/fail-over-ptp-gui-example"
sidebar_position: 4
title: "故障切换 PtP GUI 示例"
description: "本指南演示如何使用 MikroTik RouterOS 图形界面，在 60GHz 无线网桥与绑定的 5GHz 接口之间配置自动故障转移，包括网桥设置、无线模式选择以及创建安全配置文件以实现无缝冗余。"
tags:
  - 'bonding'
  - 'wireless'
  - 'winbox'
source: https://manual.mikrotik.com/docs/wireless/w60g/fail-over-ptp-gui-example
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "故障切换 PtP GUI 示例"
---

## 摘要 {#summary}

本示例演示如何在 GUI 中将 5Ghz 链路配置为自动故障转移（bonding），并与 60Ghz 设备配合使用。  
当 60Ghz 无线连接断开时，将自动使用 bonding 接口。  
本示例在空配置状态下使用 [[WinBox](https://mikrotik.com/download)] 工具完成。

## 连接到设备 {#connect-to-the-device}

配置重置后，只能使用 mac-telnet 连接。在 WinBox 主界面中点击 Neighbours，选择设备的 MAC 地址，然后点击 Connect：

1. 选择正确的设备 **MAC Address**。
2. 默认登录名为“**admin**”，且未设置密码。
3. 点击 **Connect**。

![WinBox login window with the login admin, the device MAC address and the Connect button highlighted](/img/fa8bab19f7283e15.webp)

## 配置网桥 {#configure-bridge}

添加新网桥：

1. 打开 Bridge 子菜单；
2. 点击“+”添加新网桥；
3. 应用更改。

![WinBox Bridge menu with the add button and the new bridge dialog with Apply highlighted](/img/c99185067ee63bea.webp)

*在后续说明中，需要为其分配网桥成员。这样无需路由，即可将流量从 Ethernet 接口传递到 W60G 接口。*

## 设置 60Ghz 无线连接 {#set-up-60ghz-wireless-connection}

前面说明的所有步骤对 **bridge** 和 **station** 设备完全相同。配置无线接口时需要使用不同的模式。

按如下方式配置 **bridge** 设备：

1. 打开 Interface 菜单；
2. 双击 wlan60-1 接口；
3. 单击 Wireless 子菜单，并将 mode 设置为 **bridge**（PtmP 使用 **ap-bridge**）；
4. 设置 SSID、密码和区域；
5. 在“Put Stations In Bridge”下选择之前创建的网桥；
6. 应用更改；
7. 按 Enable 开始发送。

![WinBox wlan60-1 dialog on the Wireless tab with mode bridge, frequency, SSID, password and region highlighted](/img/d697b1afd1973489.webp)

按以下方式配置 **station** 设备：

1. 打开 Interface 菜单；
2. 双击 wlan60-1 接口；
3. 进入 Wireless 子菜单，将 mode 设置为 **station bridge**；
4. 设置 SSID 和密码；
5. 应用更改；
6. 点击 enable 开始发送。

![WinBox wireless interface dialog for the 60 GHz station with SSID and password highlighted](/img/b95c7f99cf4ba6e1.webp)

## 设置 5Ghz 无线连接 {#set-up-5ghz-wireless-connection}

### 为您的设备选择 Security Profile {#choose-security-profile-for-your-devices}

1. 选择 **Wireless** 菜单；
2. 选择 **Security Profiles** 子菜单；
3. 使用“**+**”号添加新配置文件；
4. 选择 **a name**、**mode**、**authentication type** 和安全密码；
5. **Apply** 配置。

**![WinBox Security Profiles dialog with dynamic keys and WPA2 pre-shared key highlighted](/img/152343ce0e0acf7d.webp)**

### 用于网桥设备 {#for-bridge-device}

1. 打开 **Interfaces** 菜单；
2. 双击 **wlan1** 接口；
3. 点击 **Wireless** 子菜单，并将 mode 设置为 **bridge**（对于 PtmP 使用 **ap-bridge**）；
4. 设置 **SSID**、**password** 和 **country**；
5. 点击 **Advanced Mode**；

![WinBox wlan1 dialog on the Wireless tab with mode bridge, 5 GHz band, SSID and country etsi highlighted](/img/b548cbf46135d6c8.webp)

1. 选择 **Security Profile**；
2. **Apply** 更改；
3. 点击 **enable** 开始发射。

![WinBox wlan1 wireless dialog in bridge mode with Security Profile set to PasswordProfile](/img/111658df04501ba6.webp)

### 用于 station 设备 {#for-station-device}

1. 打开 **Interfaces** 菜单；
2. 双击 **wlan1** 接口；
3. 打开 **Wireless** 子菜单，并将模式设置为 **station-bridge**；
4. 设置 **SSID**、**password** 和 **country**；
5. 打开 **advanced** 模式（类似于网桥设备\*）；
6. 选择 **Security Profile**；
7. **Apply** 使更改生效；
8. 按 **enable** 开始发送。

![WinBox wlan1 wireless dialog in station bridge mode with the PasswordProfile security profile highlighted](/img/ccd706458bd9b7df.webp)

*如果所有操作均正确完成，应出现运行 (R) 标志，如截图所示：*  
![两个 WinBox Interface 列表，无线接口上显示运行 R 标志](/img/6c356acee6743a8a.webp)

## 配置 bonding {#configure-bonding}

*配置 bonding 并分配从接口：本设置中将其选为内置的 wlan1 接口，但在其他类型的设置中也可以是 ether 接口。*

### 用于网桥设备 {#for-bridge-device-1}

1. 点击 **Bonding** 子菜单；
2. 使用“**+**”添加新成员；
3. 将接口成员（**wlan1** 和 **wlan60-station-1**）作为 **Slaves** 添加到 **bonding** 接口；
4. 将接口成员 **wlan60-station-1** 添加为 **Primary** 接口；
5. 将 Mode 选择为 **active backup**；
6. **Apply** 该配置。

![WinBox bonding interface dialog on the bridge device with active-backup mode and the primary interface](/img/5dcc3469009f324b.webp)

### 用于 station 设备 {#for-station-device-1}

1. 点击 **Bonding** 子菜单；
2. 使用“**+**”添加新成员；
3. 将接口成员（**wlan1** 和 **wlan60-1**）作为 **Slaves** 添加到 **bonding** 接口；
4. 将接口成员 **wlan60-1** 添加为 **Primary** 接口；
5. 将模式选择为 **active backup**；
6. **应用**配置。

![WinBox bonding interface dialog on the station device with active-backup mode and the primary interface](/img/d305d625521b39c0.webp)

## 将 ether1 和 bonding1 添加到网桥 {#add-ether1-and-bonding1-to-the-bridge}

*配置网桥设置（包括 bonding 接口）对于 active-backup 在所使用设备上生效是必需的（本例中网桥与 station 设备的设置相同）：*

1. 点击 **Bridge** 子菜单；
2. 使用“**+**”添加新成员；
3. 将接口成员添加为 **ether1**，并将网桥成员添加为 **bridge1**；
4. **应用**配置；

*![WinBox Bridge Ports dialog adding ether1 to bridge1](/img/e4b242fa377fc206.webp)*

1. 点击 **Bridge** 子菜单；
2. 使用“**+**”添加新成员；
3. 将接口成员设为 **bonding1**，将网桥成员设为 **bridge1**；
4. **应用**配置。

*![WinBox Bridge Ports dialog adding the bonding1 interface to bridge1](/img/3efb230842ca5e1b.webp)*

## 附加配置 {#additional-configuration}

接口从灰色状态启用后即变为活动状态。

完成上述所有步骤后，应已建立链路。建议在两台设备上都设置管理员密码。
