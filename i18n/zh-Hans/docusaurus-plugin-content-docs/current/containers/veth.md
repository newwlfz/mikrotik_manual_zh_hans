---
sidebar_key: "containers/veth"
sidebar_position: 2
title: "VETH"
description: "veth 将 Container 连接到 RouterOS：一端为路由器接口，另一端为 Container 的网络接口。将 Container 置于 NAT 之后，或通过 DHCP、IPv4 和 IPv6 接入 LAN。"
tags:
  - 'veth'
  - 'ipv6'
source: https://manual.mikrotik.com/docs/containers/veth
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:47:46.515Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "memory"
---

veth（虚拟以太网）是一对相互连接的以太网端点。一端是 `/interface/veth` 中的 RouterOS 接口；另一端是 container 的网络接口。在 container 内部，该接口使用 veth 的名称和 `container-mac-address`。veth 的地址、网关和 DHCP 设置在 container 内部应用，不在路由器上应用。

在使用它的 container 启动之前，veth 不运行。在此之前，其 MAC 地址显示为 `00:00:00:00:00:00`，路由器在其上配置的 IP 地址会标记为 invalid。

有关创建和运行 container，请参阅 [Container](/docs/containers)。[Apps](/docs/containers/apps) 会自动创建其 veth。

## 将 container 置于 NAT 之后 {#put-a-container-behind-nat}

Container 使用独立子网，路由器是其网关，并将 Container 的流量转换至互联网。使用 Container 的地址和网关创建 veth，在 veth 上为路由器配置网关地址，并对该子网配置 masquerade：

```ros
/interface/veth/add name=veth1 address=172.17.0.2/24 \
    gateway=172.17.0.1
/ip/address/add address=172.17.0.1/24 interface=veth1
/ip/firewall/nat/add chain=srcnat action=masquerade \
    src-address=172.17.0.0/24
```

然后将 veth 用于 Container：

```ros
/container/add remote-image=alpine:latest interface=veth1 \
    root-dir=usb1/alpine
```

Container 的地址为 172.17.0.2/24，并通过 veth 上路由器的地址 172.17.0.1 建立默认路由。masquerade 规则使 Container 能够访问互联网。如需从外部访问 Container 中的服务，请添加一条 `dst-nat` 规则，将端口转发至 172.17.0.2（参见 [NAT](/docs/firewall-and-quality-of-service/firewall/nat)）。

## 将 Container 放置在 LAN 中 {#put-a-container-on-the-lan}

Container 从 LAN 的 DHCP Server 获取地址，如同 LAN 上的其他设备。使用 `dhcp=yes` 创建 veth，并将其添加到 LAN 网桥：

```ros
/interface/veth/add name=veth2 dhcp=yes
/interface/bridge/port/add bridge=bridge interface=veth2
```

RouterOS 运行 Container 的 DHCP Client，并将租约应用到 Container 内：Container 通过 DHCP 获取租约地址和默认路由。`/interface/veth/print` 的 `dhcp-address` 列显示租约地址。

DHCP Server 收到 veth 在路由器一侧的 MAC 地址（`mac-address`）和主机名 `<identity>-<veth name>`，例如 `MikroTik-veth2`。Container 的静态租约必须使用 `mac-address`，不能使用 `container-mac-address`。

Container 的 DNS 服务器来自 Container 设置，而不是来自 DHCP；请参阅 [Container](/docs/containers)。

在网桥上启用路由通告后，Container 还会根据通告的前缀（SLAAC）配置 IPv6 地址和 IPv6 默认路由。

## 静态 IPv4 和 IPv6 地址 {#static-ipv4-and-ipv6-addresses}

`address` 可设置多个地址，以逗号分隔，可以是 IPv4 地址，也可以是 IPv6 地址。`gateway` 和 `gateway6` 分别设置 Container 内部的 IPv4 和 IPv6 默认路由。在路由器的 veth 接口上配置对应的网关地址：

```ros
/interface/veth/add name=veth1 \
    address=172.17.0.2/24,2001:db8:17::2/64 \
    gateway=172.17.0.1 gateway6=2001:db8:17::1
/ip/address/add address=172.17.0.1/24 interface=veth1
/ipv6/address/add address=2001:db8:17::1/64 interface=veth1 \
    advertise=no
```

在更改其 veth 设置之前停止 Container，之后再重新启动。

## 检查 veth {#check-the-veth}

在 `/interface/veth/print` 中，标记 `R` 表示某个正在运行的 Container 使用该 veth。`MAC-ADDRESS` 为路由器端，`CONTAINER-MAC-ADDRESS` 为 Container 端；启动 Container 时同时设置两者。对于设置了 `dhcp=yes` 的 veth，`DHCP-ADDRESS` 显示租用的地址。

在 Container 内部查看地址和路由时，使用 `/container/shell` 打开其 shell，并运行 `ip addr` 和 `ip route`（如果 Container 镜像包含 `ip` 命令）。

所有参数请参阅 [`/interface/veth`](/docs/containers/veth) CLI 参考。
