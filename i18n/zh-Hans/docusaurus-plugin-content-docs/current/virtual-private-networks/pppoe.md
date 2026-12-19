---
sidebar_key: "virtual-private-networks/pppoe"
title: "PPPoE"
description: "RouterOS 中的 PPPoE：使用 PPPoE 客户端将路由器连接到互联网服务提供商，为订户运行 PPPoE 服务器（访问集中器），选择服务名称，处理 1492 字节的 MTU，并了解 PPPoE 发现阶段和会话阶段的工作方式。"
tags:
  - 'pppoe'
  - 'discovery-phase'
  - 'mtu'
source: https://manual.mikrotik.com/docs/virtual-private-networks/pppoe
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:40:13.013Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

点到点协议以太网封装（PPPoE，[RFC 2516](https://tools.ietf.org/html/rfc2516)）用于在以太网网络上承载 PPP 链路。互联网服务提供商使用它为每个用户提供带用户名和密码的连接，以代替静态地址或 DHCP。RouterOS 同时支持两端：

- PPPoE 客户端将路由器连接到任意 PPPoE 服务器，例如连接到互联网服务提供商。
- PPPoE 服务器（也称为接入集中器）为众多 PPPoE 客户端提供服务。几乎所有操作系统和路由器都有对应的客户端。

两端均可在任意二层接口上工作：以太网、无线、VLAN、EoIP 等。PPPoE 服务器的用户及其设置位于 PPP 用户数据库或 RADIUS 服务器中：请参阅 [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)。

## 连接到互联网服务提供商 {#connect-to-an-internet-provider}

在连接到运营商的接口上添加 PPPoE 客户端，并使用运营商提供的用户名和密码：

```ros
/interface/pppoe-client/add name=pppoe-out1 interface=ether1 \
    user=alice password=Example-pass-1 add-default-route=yes \
    use-peer-dns=yes disabled=no
```

- `add-default-route=yes` 通过该连接添加默认路由。
- `use-peer-dns=yes` 使用运营商发送的 DNS 服务器。
- 在默认配置下，防火墙和 NAT 使用接口列表 `WAN`。将 PPPoE 客户端接口添加到此列表：`/interface/list/member/add list=WAN interface=pppoe-out1`。

`monitor` 显示连接状态、服务器和地址：

```ros
[admin@Client] > /interface/pppoe-client/monitor pppoe-out1 once
               status: connected            
               uptime: 12s                  
         active-links: 1                    
             encoding:                      
         service-name: internet             
              ac-name: Server               
               ac-mac: 52:54:0B:80:03:01    
                  mtu: 1492                 
                  mru: 1492                 
        local-address: 10.0.0.94            
       remote-address: 10.0.0.1             
   local-ipv6-address: fe80::7fe3:8e52:0:b  
  remote-ipv6-address: fe80::13af:5abb:f0:ae
```

`scan` 列出在接口上响应并附带其服务名称的 PPPoE 服务器：

```ros
[admin@Client] > /interface/pppoe-client/scan ether1 duration=5
Columns: SERVICE, MAC-ADDRESS, AC-NAME
SERVICE   MAC-ADDRESS        AC-NAME
          52:54:0B:80:03:01  Server 
internet  52:54:0B:80:03:01  Server 
```

- `service-name` 为空时，客户端连接到任意服务。指定名称时，仅连接到提供该服务的服务器。
- `ac-name` 将客户端限制为仅连接到具有该名称的接入集中器。
- 请勿在单台设备上使用大量 PPPoE 客户端。

## 运行 PPPoE 服务器 {#run-a-pppoe-server}

添加地址池、配置文件和用户，然后在客户端所在的接口上添加服务器：

```ros
/ip/pool/add name=pppoe-pool ranges=10.0.0.10-10.0.0.100
/ppp/profile/add name=subscribers local-address=10.0.0.1 \
    remote-address=pppoe-pool
/ppp/secret/add name=alice password=Example-pass-1 \
    profile=subscribers service=pppoe
/interface/pppoe-server/server/add service-name=internet \
    interface=ether3 default-profile=subscribers disabled=no
```

对于每个已连接的用户，服务器会添加一个动态接口，`/ppp/active` 会列出该用户及其客户端的 MAC 地址：

```ros
[admin@Server] > /interface/pppoe-server/print detail
Flags: D - DYNAMIC; R - RUNNING
0 DR name="<pppoe-alice>" user="alice" service="internet" mtu=1492 mru=1492
     remote-address="52:54:0B:81:03:01" encoding="" uptime=13s interface=ether3
```

- 一个接口上可以有多个服务器，它们使用不同的服务名。客户端根据服务名和接入集中器的名称选择服务器。
- 接入集中器的名称就是路由器的 [身份](/docs/system-information-and-utilities/identity)。
- 不要在运行 PPPoE 服务器的接口上为客户端使用静态地址或 DHCP，也不要为该接口分配 IP 地址：否则设备可能无需 PPPoE 登录即可使用网络。
- 服务器通过回显请求检查客户端是否仍然在线。使用 `keepalive-timeout=10`（默认值）时，服务器会关闭无响应的会话。设为 0 时，会话会一直保持，直到客户端注销或路由器重启；这种情况下 `one-session-per-host=yes` 会有所帮助。
- 某些 Windows 操作说明将“电话号码”写作 `MikroTik_AC\mt1`：即接入集中器的名称，后面是服务名。

## 发送全尺寸数据包 {#send-full-size-packets}

一个以太网帧承载 1500 字节。PPPoE 占用其中 6 字节，PPP 占用 2 字节，因此 PPPoE 链路的 MTU 为 1492 字节：1492 字节的数据包可以通过，而 1500 字节且不允许分片的数据包则无法通过。

TCP 连接通常借助路径 MTU 发现来找出较小的 MTU，但在路由器或防火墙丢弃其所需的 ICMP 报文时，该机制会失效。有两种方法可以应对：

- 降低经过 PPPoE 链路的 TCP 连接的 MSS：请参阅[更改 MSS](/docs/firewall-and-quality-of-service/firewall/mangle)。内置 PPP 配置文件通过 `change-tcp-mss=yes` 实现此目的。
- 在链路上使用 Multilink PPP。在服务器和客户端上配置 `mrru` 后，大包会被拆分并重新合并，1500 字节的数据包可以通过：请参阅[单链路和多链路 MLPPP](/docs/virtual-private-networks/pppoe/mlppp-over-single-and-multiple-links)。

## 使用一个服务器为多个 VLAN 提供服务 {#serve-vlans-with-one-server}

`pppoe-over-vlan-range` 使一个服务器能够在其接口上接受一定范围内 VLAN 中的客户端。随后 `accept-untagged=no` 会拒绝不带 VLAN 标签的客户端。

请勿将此设置与 VLAN ID 在该范围内的 VLAN 接口一起使用：

```ros
/interface/vlan
add interface=ether2 name=vlan15 vlan-id=15
/interface/pppoe-server/server
add disabled=no interface=ether2 pppoe-over-vlan-range=10-20
```

如果两者都需要，请将该 VLAN ID 从范围中移除，并在 VLAN 接口上添加第二个服务器：

```ros
/interface/vlan
add interface=ether2 name=vlan15 vlan-id=15
/interface/pppoe-server/server
add disabled=no interface=ether2 pppoe-over-vlan-range=10-14,16-20
add disabled=no interface=vlan15
```

## PPPoE 的工作原理 {#how-pppoe-works}

PPPoE 分为两个阶段：发现阶段和会话阶段。

### Discovery

在发现阶段，客户端查找服务器。经过四个数据包交互后，双方都会获知会话 ID 和对端的 MAC 地址，两者共同标识该会话：

```mermaid
sequenceDiagram
    participant C as PPPoE client
    participant S as PPPoE server
    C->>S: PADI (broadcast)
    S->>C: PADO
    C->>S: PADR
    S->>C: PADS (session ID)
    Note over C,S: Session phase: PPP (LCP, authentication, IPCP)
    C-->>S: PADT (either side ends the session)
```

1. **PADI（Active Discovery Initiation，主动发现发起）。** 客户端向广播地址发送 PADI 数据包。如果客户端设置了服务名称，则该数据包包含该服务名称。
2. **PADO（Active Discovery Offer，主动发现提供）。** 提供所请求服务的服务器向客户端地址回应 PADO 数据包。如果 PADI 中没有服务名称，则 PADO 会列出服务器提供的服务。
3. **PADR（Active Discovery Request，主动发现请求）。** 客户端针对第一个有效的 PADO，向服务器地址发送 PADR 数据包作为回应。如果 PADI 中没有服务名称，则 PADR 包含 PADO 中的第一个服务名称。
4. **PADS（Active Discovery Session-confirmation，主动发现会话确认）。** 服务器生成会话 ID，并通过 PADS 数据包将其发送给客户端。

任一方可随时使用 **PADT（Active Discovery Terminate，主动发现终止）** 数据包结束会话。

### 会话 {#session}

在会话阶段，PPP 帧封装在类型为 0x8864 的以太网帧中传输。PPP 从以下步骤开始：

1. LCP 协商链路。
2. 客户端进行认证（PAP、CHAP 或 MS-CHAP）。
3. IPCP 为客户端分配 IP 地址。

如果某一步失败，LCP 协商将重新开始。

## 故障排查 {#troubleshoot}

| 现象 | 检查项 |
| :-- | :-- |
| 客户端一直处于 `disconnected` 状态。 | 在该接口上运行 `scan`。如果列表中没有服务器，请检查网线、接口和 VLAN。如果列表中有服务器，请对比客户端的 `service-name` 和 `ac-name` 与列表中的值。 |
| 可以 Ping 通，但网页打开缓慢或完全无法打开。 | MTU：请参阅本页的“发送完整大小的数据包”。 |

## 阅读更多 {#read-more}

- [`/interface/pppoe-client`](/docs/cli-reference/interface/pppoe-client), [`/interface/pppoe-server/server`](/docs/cli-reference/interface/pppoe-server/server), [`/interface/pppoe-server`](/docs/cli-reference/interface/pppoe-server)
- [PPP AAA](/docs/authentication-authorization-accounting/ppp-aaa)
- [IPv6 PD over PPP](/docs/virtual-private-networks/pppoe/ipv6-pd-over-ppp)
- [MLPPP over single and multiple links](/docs/virtual-private-networks/pppoe/mlppp-over-single-and-multiple-links)
