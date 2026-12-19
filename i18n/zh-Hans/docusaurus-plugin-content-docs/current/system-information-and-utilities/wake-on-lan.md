---
sidebar_key: "system-information-and-utilities/wake-on-lan"
sidebar_position: 17
title: "Wake on LAN"
description: "从 RouterOS 发送 Wake on LAN 魔术数据包，唤醒局域网中的计算机：可按需唤醒、从网络外部经由路由器唤醒、按计划唤醒，或用一条命令唤醒多台计算机。"
tags:
  - 'wol'
  - 'ip-broadcast'
  - 'mac'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/wake-on-lan
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:43:40.281Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Wake on LAN（WoL）通过向已关机或休眠的计算机发送魔术数据包来将其唤醒：该数据包含 6 个 `FF` 字节，其后是计算机的 MAC 地址重复 16 次。路由器始终开机并连接至 LAN，因此即使您不在现场，或按设定的时间，也能唤醒计算机。

计算机必须支持 Wake on LAN，并在固件（BIOS 或 UEFI）和网卡设置中启用该功能。大多数计算机只能通过有线以太网连接唤醒。不支持 SecureOn 密码。

## 唤醒 LAN 中的计算机 {#wake-a-computer-on-the-lan}

提供计算机的 MAC 地址及其所连接的接口，例如 LAN 网桥：

```ros
/tool/wol mac=FE:4B:71:05:EA:8B interface=bridge
```

路由器在该接口上广播魔术数据包。当接口为网桥时，数据包会到达其所有端口；对于位于 VLAN 中的计算机，请指定 VLAN 接口。该命令无任何输出。要确认计算机是否已唤醒，请待其有足够时间启动后，对其执行 [ping](/docs/diagnostics-monitoring-and-troubleshooting/ping)。

始终指定 `interface`。若未指定，路由器会通过默认路由将魔术数据包作为 IP 广播发送；在大多数路由器上，该默认路由是互联网连接，而不是 LAN。

请在计算机开机时记下其 MAC 地址。[DHCP Server 租约](/docs/network-management/dhcp/server#leases)会将其与主机名一同显示，ARP 表则会将其与地址一同显示：

```ros
/ip/arp/print where address=192.168.88.20
```

计算机关机后，ARP 条目会在一段时间后消失，因此请保留 MAC 地址，例如保存在静态 DHCP 租约中。

## 在 WinBox 中发送唤醒数据包 {#send-a-wake-packet-in-winbox}

打开 **Tools > WoL**：

1. 输入目标设备的 **MAC 地址**。截图使用命令示例中的地址。
2. 在 **Interface** 中，选择可访问该计算机的接口，例如默认配置中的 `bridge`。

![WinBox Wake on LAN dialog with target MAC Address and outgoing Interface](/img/32574471dcb6d648.webp)

选择 **Wake on LAN** 发送数据包，或选择 **Cancel** 在不发送的情况下关闭对话框。目标设备必须在其自身硬件和操作系统中启用 Wake on LAN。

## 从网络外部唤醒计算机 {#wake-a-computer-from-outside-the-network}

通过 VPN 连接到路由器，例如 [Back To Home（远程回家）](/docs/network-management/cloud/back-to-home) 或 [WireGuard](/docs/virtual-private-networks/wireguard)。然后通过 VPN 打开 WinBox、WebFig，或打开到路由器的 SSH 会话，并在其中运行命令。路由器在 LAN 上发送魔术数据包，由计算机接收。

## 在设定时间唤醒计算机 {#wake-a-computer-at-a-set-time}

如需每天早晨 07:45 开启办公计算机，请添加一条 [scheduler](/docs/system-information-and-utilities/scheduler) 条目。调度器使用路由器的时钟，因此请在 [Clock](/docs/system-information-and-utilities/clock) 中检查其时间和时区：

```ros
/system/scheduler/add name=wake-office-pc interval=1d \
    start-time=07:45:00 \
    on-event="/tool/wol mac=FE:4B:71:05:EA:8B interface=bridge"
```

## 唤醒多台计算机 {#wake-several-computers}

要用一条命令唤醒一组计算机，请列出它们的 MAC 地址：

```ros
:foreach m in={"FE:4B:71:05:EA:8B";"FE:4B:71:05:EA:8C"} do={
    /tool/wol mac=$m interface=bridge
}
```

如果只在工作日唤醒该组计算机，请将循环放入脚本，并通过 `days` 从调度器中运行它：

```ros
/system/script/add name=wake-office-pcs source={
    :foreach m in={"FE:4B:71:05:EA:8B";"FE:4B:71:05:EA:8C"} do={
        /tool/wol mac=$m interface=bridge
    }
}
/system/scheduler/add name=wake-office days=mon,tue,wed,thu,fri \
    start-time=07:45:00 on-event=wake-office-pcs
```

## 技术细节 {#technical-details}

魔术数据包包含 6 个字节的 `FF`，其后是重复 16 次的目标 MAC 地址。RouterOS 以以下两种形式之一发送该数据包：

- 带 `interface` 参数时：发送 EtherType 为 `0x0842`（Wake on LAN）的以太网帧，从接口的 MAC 地址发往广播 MAC 地址 `FF:FF:FF:FF:FF:FF`。该方式无需 IP 配置，且仅在该二层网段内传输。
- 不带 `interface` 参数时：通过默认路由的接口，从路由器地址向 `255.255.255.255` 的端口 9 发送 UDP 数据包。

有关参数，请参阅 [`/tool/wol` CLI 参考](/docs/cli-reference/tool/wol)。
