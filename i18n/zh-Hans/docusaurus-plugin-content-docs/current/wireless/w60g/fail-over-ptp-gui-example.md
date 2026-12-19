---
sidebar_key: "wireless/w60g/fail-over-ptp-gui-example"
sidebar_position: 4
title: "Fail-over PtP GUI example"
description: 'This guide demonstrates configuring automatic failover between a 60GHz wireless bridge and a bonded 5GHz interface using MikroTik RouterOS GUI, including bridge setup, wireless mode selection, and security profile creation for seamless redundancy.'
tags:
  - 'bonding'
  - 'wireless'
  - 'winbox'
source: https://manual.mikrotik.com/docs/wireless/w60g/fail-over-ptp-gui-example
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:11:40.428Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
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

### For bridge device

1. Open the **Interfaces** menu;
2. Double click on the **wlan1** interface;
3. Press on the **Wireless** sub-menu and set mode to **bridge** (or **ap-bridge** for PtmP);
4. Set **SSID**, **password** and **country**;
5. Press on the **Advanced Mode**;

![WinBox wlan1 dialog on the Wireless tab with mode bridge, 5 GHz band, SSID and country etsi highlighted](/img/b548cbf46135d6c8.webp)

1. Choose your **Security Profile**;
2. **Apply** your changes;
3. Press **enable** to start transmitting.

![WinBox wlan1 wireless dialog in bridge mode with Security Profile set to PasswordProfile](/img/111658df04501ba6.webp)

### For station device

1. Open the **Interfaces** menu;
2. Double click on the **wlan1** interface;
3. Open the **Wireless** sub-menu and set mode to **station-bridge**;
4. Set **SSID**, **password** and **country**;
5. Open the **advanced** mode (similar to the bridge device\*);
6. Choose **Security Profile**;
7. **Apply** your changes;
8. Press **enable** to start transmitting.

![WinBox wlan1 wireless dialog in station bridge mode with the PasswordProfile security profile highlighted](/img/ccd706458bd9b7df.webp)

*If everything is done correctly - running (R) flags should appear as shown in the screenshot:*  
![Two WinBox Interface lists with the running R flag on the wireless interfaces](/img/6c356acee6743a8a.webp)

## Configure bonding

*Configure bonding and assign slave interfaces in this setup it is selected as the built-in wlan1 interface, but it can also be an ether interface in other kinds of setups.*

### For bridge device

1. Press the **Bonding** sub-menu;
2. Add a new member with "**+**";
3. Add interface members (**wlan1** and **wlan60-station-1**) to the **bonding** interface as **Slaves**;
4. Add interface member **wlan60-station-1** as the **Primary** interface;
5. Choose Mode as **active backup**;
6. **Apply** the configuration.

![WinBox bonding interface dialog on the bridge device with active-backup mode and the primary interface](/img/5dcc3469009f324b.webp)

### For station device

1. Press on the **Bonding** sub-menu;
2. Add a new member with "**+**";
3. Add interface members (**wlan1** and **wlan60-1**) to the **bonding** interface as **Slaves**;
4. Add the interface member **wlan60-1** as the **Primary** interface;
5. Choose Mode as **active backup**;
6. **Apply** the configuration.

![WinBox bonding interface dialog on the station device with active-backup mode and the primary interface](/img/d305d625521b39c0.webp)

## Add ether1 and bonding1 to the bridge

*Configuring bridge settings including the bonding interface is mandatory for the active-backup to work on used devices (In this case bridge and station device settings are the same):*

1. Press on the **Bridge** sub-menu;
2. Add a new member with "**+**";
3. Add the interface member as **ether1** and the Bridge member as **bridge1**;
4. **Apply** the configuration;

*![WinBox Bridge Ports dialog adding ether1 to bridge1](/img/e4b242fa377fc206.webp)*

1. Press on the **Bridge** sub-menu;
2. Add a new member with "**+**";
3. Add the interface member as **bonding1** and the Bridge member as **bridge1**;
4. **Apply** the configuration.

*![WinBox Bridge Ports dialog adding the bonding1 interface to bridge1](/img/3efb230842ca5e1b.webp)*

## Additional configuration

Interfaces, when enabled from greyed out, will become active.

Link should be established after all previously explained steps are done. It's recommended to set up an administrator password on both devices.
