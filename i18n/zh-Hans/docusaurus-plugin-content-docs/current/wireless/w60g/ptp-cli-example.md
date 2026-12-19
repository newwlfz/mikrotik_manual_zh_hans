---
sidebar_key: "wireless/w60g/ptp-cli-example"
sidebar_position: 5
title: "PtP CLI 示例"
description: "本页提供一个分步 CLI 示例，用于在两台 MikroTik W60G 设备之间配置透明无线网桥，包括通过 MAC-Telnet 连接、使用接口成员设置网桥，以及在网桥模式下建立无线连接。"
tags:
  - 'bridging'
  - 'wireless'
  - 'ptp'
source: https://manual.mikrotik.com/docs/wireless/w60g/ptp-cli-example
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "PtP CLI 示例"
---

## 摘要 {#summary}

本示例演示如何在 CLI 中在一台 W60G 设备与另一台 W60G 设备之间配置透明无线网桥。

本示例在空配置状态下使用 [[WinBox](https://mikrotik.com/download)] 工具完成。

## 逐步连接设备 {#connect-to-the-device-step-by-step}

- 配置重置后，仅可使用 mac-telnet。
   通过设备的 MAC 地址连接设备，或使用 WinBox 中的 New terminal，执行以下命令以查找 W60G 设备的 MAC 地址：

```ros
/ip/neighbor/print
```

- 要连接到 W60G 设备，请执行以下命令：

```ros
/tool/mac-telnet/mac-address
```

- 输入用户名和密码。默认用户名为 **admin**，且未设置密码：

```ros
[admin@KD_GW] > /tool/mac-telnet C4:AD:34:84:EE:5D
Login: admin
Password:
Trying C4:AD:34:84:EE:5D...
Connected to C4:AD:34:84:EE:5D
```

## 配置网桥 {#configure-bridge}

- 要添加新网桥并为其分配网桥成员，请执行以下命令：

```ros
/interface/bridge/add name=bridge
```

&emsp;&emsp;   要检查网桥是否已创建，请执行命令：

```ros
[admin@MikroTik] > /interface/bridge/print
Flags: X - disabled, R - running
0 R name="bridge" mtu=auto actual-mtu=1500 l2mtu=65535 arp=enabled arp-timeout=auto mac-address=1A:7F:BB:41:B0:94 protocol-mode=rstp  fast-forward=yes igmp-snooping=no auto-mac=yes ageing-time=5m priority=0x8000 max-message-age=20s forward-delay=15s transmit-hold-count=6  vlan-filtering=no dhcp-snooping=no
```

- 将接口成员（ether1 和 wlan60-1）添加到新建的网桥：

```ros
[admin@MikroTik] > /interface/bridge/port/add interface=ether1 bridge=bridge
[admin@MikroTik] > /interface/bridge/port/add interface=wlan60-1 bridge=bridge
[admin@MikroTik] > /interface/bridge/port/print
Flags: X - disabled, I - inactive, D - dynamic, H - hw-offload
#     INTERFACE                              BRIDGE                              HW   PVID PRIORITY  PATH-COST INTERNAL-PATH-COST    HORIZON
0     ether1                                 bridge                             yes     1     0x80         10                 10       none
1 I   wlan60-1                               bridge                                     1     0x80         10                 10       none
```

## 设置无线连接 {#set-up-wireless-connection}

之前说明的所有步骤与 Bridge 和 Station 设备相同。配置无线接口时，需要使用不同的模式。  
  
### 用于网桥设备 {#for-bridge-device}

- 选择 SSID、密码、频率，并选择 bridge 模式选项，该选项将在本配置中充当 **网桥**，请参见示例；
- 设置所需参数后，启用 W60G 接口：

```ros
[admin@MikroTik] > /interface/w60g/set wlan60-1 mode=bridge frequency=auto ssid=MySSID password=choosepassword put-stations-in-bridge=bridge isolate-stations=yes
[admin@MikroTik] > /interface/w60g/print
Flags: X - disabled, R - running 
0 X name="wlan60-1" mtu=1500 l2mtu=1600 mac-address=C4:AD:34:84:EE:5E arp=enabled arp-timeout=auto region=no-region-set mode=bridge ssid="MySSID"  frequency=auto default-scan-list=58320,60480,62640,64800 password="choosepassword" tx-sector=auto put-stations-in-bridge=bridge isolate-stations=yes
[admin@MikroTik] > /interface/w60g/enable wlan60-1
```

### 用于 station 设备 {#for-station-device}

- 选择与网桥设备相同的 SSID、密码和频率，并选择 station-bridge 模式选项，该选项将在本配置中充当 **站点**，请参见示例；
- 设置所需参数后，启用 W60G 接口：

```ros
[admin@MikroTik] > /interface/w60g/set wlan60-1 mode=station-bridge frequency=auto ssid=MySSID password=choosepassword
[admin@MikroTik] > /interface/w60g/print
Flags: X - disabled, R - running 
0 X name="wlan60-1" mtu=1500 l2mtu=1600 mac-address=C4:AD:34:84:EE:5E arp=enabled arp-timeout=auto region=no-region-set mode=station-bridge  ssid="MySSID" frequency=auto default-scan-list=58320,60480,62640,64800 password="choosepassword" tx-sector=auto put-stations-in-bridge=bridge isolate-stations=yes
[admin@MikroTik] > /interface/w60g/enable wlan60-1
```

## 附加配置 {#additional-configuration}

应在完成前面说明的所有步骤后再建立链路。建议在两台设备上都设置管理员密码。

## 故障排除 {#troubleshooting}

执行命令检查序列号和型号等设备设置，确保已连接到正确的设备：

```ros
[admin@MikroTik] > /system/routerboard/print
```

如果 bridge 设置中的 wlan60-1 接口处于非活动状态，且配置已正确完成，要在设备上启用该接口，请执行命令：

```ros
[admin@MikroTik] > /interface/w60g/enable wlan60-1 
```
