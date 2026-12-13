---
title: "Manual Network Setup (No Default Configuration)"
description: 'How to manually set up a MikroTik router that has no default configuration: reset to a clean state, create a bridge, assign a LAN IP address, and configure a DHCP server using CLI or WinBox/WebFig.'
tags:
  - 'dhcp'
source: https://manual.mikrotik.com/docs/7.24/getting-started/manual-network-setup
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T09:40:18.989Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

大多数 MikroTik 路由器出厂时都带有[默认配置](/docs/getting-started/configuration-management/default-configurations)，其中已提供网桥、LAN IP 地址、DHCP Server 和基本防火墙。如果保留默认配置，可以跳过本页。

Follow the steps below only if your device has **no default configuration**, or if you have reset it to a clean state.

## 从空白配置开始 {#start-from-a-clean-configuration}

1. 将 Internet 线缆连接到路由器的 **ether1** 端口。
2. 将计算机连接到其他任意 **Ethernet** 端口。
3. 打开 WinBox，并使用 Neighbor Discovery 找到路由器。详细操作说明请参阅 [WinBox 文章](/docs/management-tools/winbox)。
4. 选择路由器的 MAC 地址，然后单击 **Connect**。

如需从完全干净的配置开始，请运行以下命令：

```ros
/system/reset-configuration no-defaults=yes skip-backup=yes
```

路由器将重启，且不会配置任何默认设置、防火墙规则或服务。

或通过 WinBox：

![](/img/36c689cf791cbd73.png)

## 创建网桥并分配 IP 地址 {#create-a-bridge-and-assign-an-ip-address}

Since a MAC connection can sometimes be unreliable, the first step is to enable IP connectivity. This involves three main tasks:

- Create a bridge interface and assign bridge ports
- Assign an IP address to the bridge interface
- Configure a DHCP server

<Tabs>
<TabItem value="cli" label="CLI" default>

Create a bridge interface, add the desired Ethernet port as a bridge port, and assign the IP address to the bridge:

```ros
/interface/bridge/add name=bridge1
/interface/bridge/port/add interface=ether2 bridge=bridge1
/ip/address/add address=192.168.88.1/24 interface=bridge1
```

</TabItem>
<TabItem value="winbox" label="WinBox / WebFig">

1. Open the **Bridge** window, ensuring the **Bridge** tab is selected.
   - Click the <kbd>**New**</kbd> or <kbd>**+**</kbd> button to open a new dialog box. You can either enter a custom bridge name or retain the default **bridge1**, then click <kbd>**OK**</kbd> to proceed.

     ![](/img/5e212f2237271f88.png)
2. Switch to the **Ports** tab and click the <kbd>**New**</kbd> or <kbd>**+**</kbd> button to open another dialog box.
   - Select **ether2** as the interface and **bridge1** as the bridge, then click <kbd>**OK**</kbd>. Repeat this step for each additional port that you want to add to the bridge.

     ![](/img/a838eb33fc38a49c.png)
   - You may close the bridge dialog.
3. Access the **IP** menu and navigate to the **Address** dialog.
   - Click the <kbd>**New**</kbd> or <kbd>**+**</kbd> button to open a new dialog box.
   - Enter IP address **`192.168.88.1/24`** and select interface **bridge1** from the dropdown list.

     ![](/img/895805f4eba17159.png)
   - Click <kbd>**OK**</kbd> to confirm the settings.

</TabItem>
</Tabs>

## Set up a DHCP server

<Tabs>
<TabItem value="cli" label="CLI" default>

To simplify and expedite this process, run the setup command. Most of the configuration options are automatically determined, so you simply need to press <kbd>Enter</kbd> to accept each value:

```ros
[admin@MikroTik] > ip dhcp-server/ setup [enter]
Select interface to run DHCP server on 

dhcp server interface: bridge1 [enter]
Select network for DHCP addresses 

dhcp address space: 192.168.88.0/24 [enter]
Select gateway for given network 

gateway for dhcp network: 192.168.88.1 [enter]
Select pool of ip addresses given out by DHCP server 

addresses to give out: 192.168.88.2-192.168.88.254 [enter]
Select DNS servers 

dns servers: 192.168.88.1 [enter]               
Select lease time 

lease time: 1800 [enter]
```

</TabItem>
<TabItem value="winbox" label="WinBox / WebFig">

The DHCP Server Setup wizard is also available in [WinBox](/docs/management-tools/winbox) and [WebFig](/docs/management-tools/webfig):

- Navigate to the **IP → DHCP Server** window, ensuring the **DHCP** tab is selected.
- Click the <kbd>**DHCP Setup**</kbd> button to open a new dialog.

  ![](/img/bc007e09d5e538fa.png)

- Select **bridge1** as the **DHCP Server Interface** and click <kbd>**Next**</kbd>.
- Follow the wizard to complete the setup.

</TabItem>
</Tabs>

Following these steps, the connected PC should obtain a dynamic IP address automatically. You can then close WinBox and reconnect to the router using the IP address **`192.168.88.1`**.

When IP connectivity is working, continue with [Configuring the internet connection](/docs/getting-started/first-time-configuration#configuring-the-internet-connection-wan) and the rest of the first-time guide.
