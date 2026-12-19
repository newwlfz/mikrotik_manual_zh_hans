---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/ip-scan"
sidebar_position: 16
title: "IP 扫描"
description: "IP scan 可查找网络中的设备：扫描地址范围以列出主机及其 MAC 地址、响应时间、DNS 和 SNMP 名称，或在接口上监听以查看设备使用的地址，包括静态地址未知的设备。"
tags:
  - 'ip'
  - 'arp'
  - 'scanning'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/ip-scan
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "IP 扫描"
---

IP scan 可查找网络中的设备。提供两种工作方式：

- 扫描地址范围：路由器探测该范围内的每个地址，并列出有响应的主机，包括其 MAC 地址、响应时间、DNS 名称和 SNMP 名称。
- 在接口上侦听：路由器从在该接口上看到的第一个数据包中获取子网，并像扫描地址范围一样扫描该子网，因此会列出自身不发送任何数据的主机。

使用 IP scan 查找打印机或摄像头的地址，在分配地址前确认地址未被占用，或查看网段中的设备。IP scan 仅适用于 IPv4。在 SMIPS 架构设备上不可用；通过 `/system/resource/print` 中的 `architecture-name` 查看路由器的架构。

## 查找局域网中的设备 {#find-the-devices-on-your-lan}

扫描 LAN 子网：

```ros
/tool/ip-scan address-range=192.168.88.0/24
```

```text
Columns: ADDRESS, MAC-ADDRESS, TIME, DNS, SNMP
ADDRESS        MAC-ADDRESS        TIME  DNS                  SNMP
192.168.88.1                      1ms
192.168.88.20  FE:2F:28:FC:FE:16  1ms   printer.office.lan.  Test2
192.168.88.21  FE:A2:FB:A4:C8:34  1ms
```

扫描将持续运行，直至按 <kbd>Control</kbd>+<kbd>C</kbd> 停止，或持续 `duration` 指定的时间，例如 `duration=30s`。各列的含义如下：

- `ADDRESS` - 主机的地址。范围内路由器的自身地址也会列出，但不显示 MAC 地址。
- `MAC-ADDRESS` - 主机 ARP 应答中的 MAC 地址。
- `TIME` - ICMP 回显请求的响应时间。
- `DNS` - 通过路由器的 [DNS 解析器](/docs/network-management/dns) 进行反向 DNS 查询得到的名称，例如静态 DNS 条目。许多 LAN 没有反向名称，此时该列为空。
- `SNMP` - 主机的系统名称，前提是主机以团体字符串 `public` 响应 SNMP 查询。打印机、交换机和路由器通常在此处显示其名称或型号。
- `NETBIOS` - NetBIOS 名称，前提是主机响应 NetBIOS 名称查询，例如 Windows 计算机。

仅当主机有对应值时，该列才会出现。要将主机与设备对应，请将主机的 MAC 地址与设备标签或 [DHCP Server 租约](/docs/network-management/dhcp/server#leases) 中的主机名进行比较。

主机响应 ARP 时会出现在列表中，因此防火墙丢弃 Ping 的计算机仍会显示，只是 `TIME` 为空。

## 检查地址是否空闲 {#check-that-an-address-is-free}

检查单个地址时，仅扫描该地址：

```ros
/tool/ip-scan address-range=192.168.88.50 duration=5s
```

列表为空表示该时刻没有设备响应。设备关机时也不会响应，因此在将该地址作为静态地址分配给服务器之前，还需检查该地址是否位于 DHCP Server 地址池之外且不存在租约。

## 查找地址未知的设备 {#find-a-device-with-an-unknown-address}

静态地址属于其他子网的设备（例如摄像头或使用出厂地址的交换机）不会响应针对 LAN 范围的扫描。此时改为在接口上监听：设备发送的第一个数据包（例如针对其网关的 ARP 请求）会确定路由器随后扫描的子网。设备在启动时会发送此类流量，因此在扫描运行期间重启该设备：

```ros
/tool/ip-scan interface=bridge duration=30s
```

```text
Columns: ADDRESS, MAC-ADDRESS, TIME, SNMP
ADDRESS        MAC-ADDRESS        TIME  SNMP
172.16.99.5    FE:6B:12:9C:3A:05
172.16.99.20   CC:2D:E0:1A:44:71  3ms
```

扫描覆盖发送第一个数据包的设备所在的整个 172.16.99.0/24 子网，因此会列出该子网中响应的主机，而不仅是发送方。要从路由器访问该设备，请在需要期间将属于该子网的地址添加到网桥，之后将其移除：

```ros
/ip/address/add address=172.16.99.1/24 interface=bridge
/ping 172.16.99.5 count=3
/ip/address/remove [find address="172.16.99.1/24"]
```

路由器可直接在其子网中访问该设备。LAN 上的计算机仅在设备的网关为所添加的地址时，才能经路由器访问该设备；否则，请为计算机分配第二个该设备子网中的地址。

在此模式下，路由器等待接口上到达其 CPU 的第一个数据包，取该发送方的 /24 作为范围并进行扫描。在启用硬件卸载的网桥上，只有广播流量（例如 ARP 请求）以及发往路由器的流量会到达 CPU，因此此类流量出现时才开始扫描；两台其他设备之间的流量不会被看到。范围设定后，该子网中所有应答的主机都会显示出来，包括不发送任何数据的主机。

## 扫描远程网络 {#scan-a-remote-network}

扫描范围可以是路由器后面的网络，例如通过 VPN 访问的分支机构。该网络上的主机通过 Ping 发现，因此列表中没有 MAC 地址，丢弃 Ping 的主机不会出现在列表中：

```ros
/tool/ip-scan address-range=198.51.100.0/29 duration=8s
```

```text
Columns: ADDRESS, TIME, SNMP
ADDRESS       TIME  SNMP
198.51.100.1  0ms   Test2
198.51.100.2  0ms   Test2
198.51.100.3  0ms   Test2
```

在该网络中发现的主机同样会收到 SNMP 和 NetBIOS 查询。

同时指定 `address-range` 和 `interface` 时，路由器会从该接口扫描该地址范围。只有当主机位于该接口所在网段时，结果中才会包含其 MAC 地址；通过其他路由器到达的地址范围只能通过 Ping 发现。

## 技术细节 {#technical-details}

对于直连子网中的地址范围，路由器向每个地址发送 ARP 请求。对于每个作出应答的主机，路由器发送：

- 发送 ICMP 回显请求，用于 `TIME`。
- 发送 SNMPv1 请求查询系统名称（`sysName`），团体字为 `public`，用于 `SNMP`。
- 向 UDP 端口 137 发送 NetBIOS 名称查询，用于 `NETBIOS`。

还通过 DNS 解析器查询每个地址的名称，用于 `DNS`。

在两种模式下，路由器还会在接口上发送一个 BOOTP 请求。能够应答 BOOTP 请求的 DHCP Server 可将一个地址租给路由器的 MAC 地址。RouterOS DHCP Server 默认仅应答静态租约的 BOOTP 请求（`bootp-support=static`），设置 `bootp-support=dynamic` 时应答所有客户端的请求。

有关参数，请参阅 [`/tool/ip-scan` CLI 参考](/docs/diagnostics-monitoring-and-troubleshooting/ip-scan)。
