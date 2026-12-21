---
sidebar_key: "high-availability-solutions/user-guides/bonding-examples"
sidebar_position: 1
title: "链路聚合示例"
description: "RouterOS 绑定示例：将两台路由器之间分别经由两条独立链路的两个 EoIP 隧道合并为一条绑定链路，并对其进行测试，然后添加 ARP 链路监控，以避免使用故障链路。"
tags:
  - 'bonding'
  - 'eoip'
source: https://manual.mikrotik.com/docs/high-availability-solutions/user-guides/bonding-examples
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T04:52:41.242Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "链路聚合示例"
---

## 在两条链路上绑定两个 EoIP 隧道 {#bond-two-eoip-tunnels-over-two-links}

两台路由器通过两条独立的 IP 链路连接，例如两条无线链路。此示例将两条链路合并为一条，以利用两条链路的容量，并在其中一条发生故障时保持连接。

绑定仅适用于第 2 层（以太网）接口，因此每条链路首先建立一个 [EoIP](/docs/virtual-private-networks/eoip) 隧道。然后绑定使用这两个隧道。

在示例中，第一条链路使用网络 10.0.1.0/24，第二条链路使用 10.2.2.0/24。R1 的地址为 10.0.1.2 和 10.2.2.2，R2 的地址为 10.0.1.1 和 10.2.2.1：

```mermaid
graph LR
    r1["<b>R1</b><br />bond1 192.168.0.1/24"] ---|"link 1, 10.0.1.0/24<br />10.0.1.2 to 10.0.1.1<br />eoip-tunnel1, tunnel-id 1"| r2["<b>R2</b><br />bond1 192.168.0.2/24"]
    r1 ---|"link 2, 10.2.2.0/24<br />10.2.2.2 to 10.2.2.1<br />eoip-tunnel2, tunnel-id 2"| r2
```

在每个路由器上，`bond1` 将 `eoip-tunnel1` 和 `eoip-tunnel2` 作为其从属接口。

### 配置 {#configuration}

在每条链路上添加一个 EoIP 隧道。在 R1 上：

```ros
/interface/eoip/add name=eoip-tunnel1 remote-address=10.0.1.1 \
    tunnel-id=1
/interface/eoip/add name=eoip-tunnel2 remote-address=10.2.2.1 \
    tunnel-id=2
```

在 R2 上：

```ros
/interface/eoip/add name=eoip-tunnel1 remote-address=10.0.1.2 \
    tunnel-id=1
/interface/eoip/add name=eoip-tunnel2 remote-address=10.2.2.2 \
    tunnel-id=2
```

添加一个 bonding 接口，将上述隧道作为从接口，并在该接口上添加地址。在 R1 上：

```ros
/interface/bonding/add name=bond1 mode=balance-rr \
    slaves=eoip-tunnel1,eoip-tunnel2
/ip/address/add address=192.168.0.1/24 interface=bond1
```

在 R2 上：

```ros
/interface/bonding/add name=bond1 mode=balance-rr \
    slaves=eoip-tunnel1,eoip-tunnel2
/ip/address/add address=192.168.0.2/24 interface=bond1
```

### 添加链路监控 {#add-link-monitoring}

默认的链路监控（MII）在此不起作用：bond 无法通过它察觉某条隧道的链路已失效，因此会继续向失效的隧道发送数据包，导致大部分流量丢失。请使用 ARP 监控，它会检查每条隧道是否确实在传递数据包。在 R1 上：

```ros
/interface/bonding/set [find name=bond1] link-monitoring=arp \
    arp-ip-targets=192.168.0.2
```

在 R2 上：

```ros
/interface/bonding/set [find name=bond1] link-monitoring=arp \
    arp-ip-targets=192.168.0.1
```

当链路发生故障时，bond 现在会将其隧道移至 `inactive-ports`，并使用另一条隧道：

```ros
[admin@R1] > /interface/bonding/monitor bond1 once
            mode: balance-rr  
    active-ports: eoip-tunnel1
  inactive-ports: eoip-tunnel2
```

### 测试 {#test}

两台路由器可通过 192.168.0.0/24 的地址相互访问。要查看流量是否使用了两条隧道，请在 R1 上使用 `/interface/monitor-traffic eoip-tunnel1,eoip-tunnel2` 监控隧道，并从 R2 使用 `/tool/bandwidth-test 192.168.0.1 direction=transmit` 发送流量。流量会分布到两条隧道上。

`balance-rr` 会将单个连接的数据包通过两条链路发送，因此当两条链路的延迟不同时，数据包可能乱序到达。

## 阅读更多 {#read-more}

- [Bonding](/docs/high-availability-solutions/bonding)
- [EoIP](/docs/virtual-private-networks/eoip)
