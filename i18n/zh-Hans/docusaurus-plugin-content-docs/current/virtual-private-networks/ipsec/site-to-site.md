---
sidebar_key: "virtual-private-networks/ipsec/site-to-site"
sidebar_position: 1
title: "站点到站点隧道"
description: "RouterOS 中的站点到站点 IPsec：使用 IKEv2 隧道连接两个办公室的网络，让 NAT 和 FastTrack 避开隧道流量，开放防火墙，并在其中一个办公室没有静态地址时通过 IPsec 承载 GRE 隧道。"
tags:
  - 'ipsec'
  - 'ike'
  - 'site-to-site'
source: https://manual.mikrotik.com/docs/virtual-private-networks/ipsec/site-to-site
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:11:35.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "站点到站点隧道"
---

站点到站点隧道通过互联网连接两个办公室的本地网络。每台路由器加密发往另一个网络的流量，并将其发送到另一台路由器。本页介绍具有静态公网地址的两台路由器之间的隧道，以及适用于没有静态地址的办公室的基于 IPsec 的 GRE 隧道。

在示例中，办公室 1 具有公网地址 203.0.113.1 和网络 10.1.202.0/24。办公室 2 具有 203.0.113.2 和 10.1.101.0/24：

```mermaid
graph LR
    lan1["Office 1 network<br />10.1.202.0/24"] --- r1["<b>Office 1</b><br />public 203.0.113.1"]
    r1 ---|"IPsec tunnel over the internet"| r2["<b>Office 2</b><br />public 203.0.113.2"]
    r2 --- lan2["Office 2 network<br />10.1.101.0/24"]
```

两个办公室必须使用不同的网络：如果两者都使用 192.168.88.0/24，请先更改其中一个。

## 连接两个办公室 {#connect-two-offices}

### Office 1

添加阶段 1 配置文件和阶段 2 提议。两台路由器上的算法必须相同。为每个隧道使用单独的条目，以便之后更改一个隧道时不影响其他隧道：

```ros
/ip/ipsec/profile/add name=office2 hash-algorithm=sha256 \
    enc-algorithm=aes-256 dh-group=ecp256
/ip/ipsec/proposal/add name=office2 auth-algorithms=sha256 \
    enc-algorithms=aes-256-cbc pfs-group=ecp256
```

使用另一台路由器的地址添加对等体，并使用预共享密钥添加身份：

```ros
/ip/ipsec/peer/add name=office2 address=203.0.113.2/32 \
    exchange-mode=ike2 profile=office2
/ip/ipsec/identity/add peer=office2 secret=Example-psk-1
```

为两个网络之间的流量添加策略：

```ros
/ip/ipsec/policy/add peer=office2 tunnel=yes \
    src-address=10.1.202.0/24 dst-address=10.1.101.0/24 \
    proposal=office2
```

### Office 2

The configuration is the same with the addresses changed:

```ros
/ip/ipsec/profile/add name=office1 hash-algorithm=sha256 \
    enc-algorithm=aes-256 dh-group=ecp256
/ip/ipsec/proposal/add name=office1 auth-algorithms=sha256 \
    enc-algorithms=aes-256-cbc pfs-group=ecp256
/ip/ipsec/peer/add name=office1 address=203.0.113.1/32 \
    exchange-mode=ike2 profile=office1
/ip/ipsec/identity/add peer=office1 secret=Example-psk-1
/ip/ipsec/policy/add peer=office1 tunnel=yes \
    src-address=10.1.101.0/24 dst-address=10.1.202.0/24 \
    proposal=office1
```

:::warning
预共享密钥的强度取决于密钥本身。请使用长随机密钥。为获得更好的安全性，请使用证书（`auth-method=digital-signature`）。
:::

### 检查隧道 {#check-the-tunnel}

对端处于 `established` 状态，并且每个方向各有一个安全关联（SA）：

```ros
[admin@Office1] > /ip/ipsec/active-peers/print
Columns: ID, STATE, UPTIME, PH2-TOTAL, REMOTE-ADDRESS
# ID           STATE        UPTIME  PH2-TOTAL  REMOTE-ADDRESS
0 203.0.113.2  established  15s             1  203.0.113.2   

[admin@Office1] > /ip/ipsec/installed-sa/print
Flags: S - SEEN-TRAFFIC; E - ESP
Columns: SPI, STATE, SRC-ADDRESS, DST-ADDRESS, AUTH-ALGORITHM, ENC-ALGORITHM, 
         ENC-KEY-SIZE
#    SPI         STATE   SRC-ADDRESS  DST-ADDRESS  AUTH-A  ENC-ALGORITHM  ENC
0 SE 0xAAD44FE4  mature  203.0.113.2  203.0.113.1  sha256  aes-cbc        256
1 SE 0x990D4C75  mature  203.0.113.1  203.0.113.2  sha256  aes-cbc        256
```

如果对端没有进入 `established` 状态，响应方的路由器的防火墙可能是原因：请参阅本页的“在防火墙中允许 IPsec”。标志 `S` 表示该 SA 已传输过流量。要从路由器进行测试，请从本地网络的一个地址 Ping 另一网络的一个地址：`/ping 10.1.101.1 src-address=10.1.202.1`。不带 `src-address` 的 Ping 会从公网地址发出，不会匹配策略。

## 使 NAT 避开隧道流量 {#keep-nat-away-from-the-tunnel-traffic}

源 NAT 规则会在 IPsec 看到数据包之前更改这些数据包的源地址。这些数据包随后不再匹配策略，也不会被加密：隧道已建立，但没有流量通过。

默认配置中的 masquerade 规则带有 `ipsec-policy=out,none`，因此不会干扰 IPsec 策略的流量，无需其他操作。不带此匹配条件的 masquerade 规则（例如 `chain=srcnat action=masquerade out-interface=ether1`）需要在其前面有一条接受两个网络之间流量的规则。
在 Office 1 路由器上：

```ros
/ip/firewall/nat/add chain=srcnat action=accept place-before=0 \
    src-address=10.1.202.0/24 dst-address=10.1.101.0/24
```

在 Office 2 路由器上：

```ros
/ip/firewall/nat/add chain=srcnat action=accept place-before=0 \
    src-address=10.1.101.0/24 dst-address=10.1.202.0/24
```

- 该规则必须位于所有其他源 NAT 规则之前。
- 在添加该规则之前尝试过的连接会保留其 NAT。使用 `/ip/firewall/connection/remove [find dst-address~"10.1.101."]` 将其删除（在 Office 1 上），或重启两台路由器。

## 避免 FastTrack 处理隧道流量 {#keep-fasttrack-away-from-the-tunnel-traffic}

经 FastTrack 处理的数据包不会经过 IPsec 策略，因此当 FastTrack 命中隧道连接时，连接会变慢或出现丢包。

默认配置是安全的：在 FastTrack 规则之前有两条接受 IPsec 策略转发流量的规则（`ipsec-policy=in,ipsec` 和 `ipsec-policy=out,ipsec`），因此隧道连接不会被 FastTrack 处理。如果防火墙中有 FastTrack 规则，但其前面没有这两条规则，则需要采用以下方法之一。

在两台路由器上，在 FastTrack 规则之前接受隧道的已建立连接：

```ros
/ip/firewall/filter
add chain=forward action=accept connection-state=established,related \
    src-address=10.1.101.0/24 dst-address=10.1.202.0/24 \
    place-before=[find action=fasttrack-connection]
add chain=forward action=accept connection-state=established,related \
    src-address=10.1.202.0/24 dst-address=10.1.101.0/24 \
    place-before=[find action=fasttrack-connection]
```

当隧道数量多、流量大时，这些规则会增加 CPU 负载。另一种方法是不让隧道流量进入连接跟踪。这样就不需要这些过滤规则，并且 CPU 负载可降低约 30%：

```ros
/ip/firewall/raw
add chain=prerouting action=notrack \
    src-address=10.1.101.0/24 dst-address=10.1.202.0/24
add chain=prerouting action=notrack \
    src-address=10.1.202.0/24 dst-address=10.1.101.0/24
```

## 在防火墙中允许 IPsec {#allow-ipsec-in-the-firewall}

默认防火墙会丢弃来自 Internet 的连接。主动发起 IKE 连接的路由器会收到应答，但等待连接的路由器收不到第一个数据包。在两台路由器上，于默认丢弃规则之前接受来自另一台路由器的 IKE（UDP 端口 500；如果路由器之间存在 NAT，还包括 4500）和 ESP：

```ros
/ip/firewall/filter
add chain=input action=accept protocol=udp dst-port=500,4500 \
    src-address=203.0.113.2 comment="accept IKE" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=accept protocol=ipsec-esp \
    src-address=203.0.113.2 comment="accept IPsec ESP" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

默认配置已允许进出 IPsec 隧道的转发流量（带有 `ipsec-policy` 的规则）。

## 基于 IPsec 的无静态地址办公室 GRE 隧道 {#gre-tunnel-over-ipsec-for-an-office-without-a-static-address}

在 IPsec 之上建立 GRE 隧道后，每台路由器都会获得一个通往另一办公室的接口。随后即可使用路由，并且隧道流量无需为每一对网络分别配置 IPsec 策略。在本示例中，只有服务器办公室需要一个对端可访问的地址：可以是静态地址，也可以是 DNS 名称，例如 [IP Cloud](/docs/network-management/cloud) 的名称。

本示例中 Office 1 为服务器，Office 2 为客户端：

```mermaid
graph LR
    lan1["Office 1 network<br />10.1.202.0/24"] --- r1["<b>Office 1 (server)</b><br />203.0.113.1 or a DNS name<br />loopback 192.168.99.1<br />gre-tunnel1 172.16.1.1/30"]
    r1 ---|"GRE tunnel inside IPsec<br />192.168.99.1 to 192.168.99.2"| r2["<b>Office 2 (client)</b><br />any address<br />192.168.99.2 from mode config<br />gre-tunnel1 172.16.1.2/30"]
    r2 --- lan2["Office 2 network<br />10.1.101.0/24"]
```

服务器通过 mode config 向客户端分配地址 192.168.99.2。GRE 隧道运行在该地址与服务器的地址 192.168.99.1 之间，IPsec 恰好保护这一对地址。

:::tip
当两个办公室都拥有静态地址时，GRE 接口的 `ipsec-secret` 是使用 IPsec 保护 GRE 隧道的一种更简便的方法：请参阅 [GRE](/docs/virtual-private-networks/gre) 及其[参考文档](/docs/virtual-private-networks/gre)。
:::

### Server

添加一个不带端口的网桥作为环回接口，并为其配置 GRE 隧道所用的地址：

```ros
/interface/bridge/add name=loopback
/ip/address/add address=192.168.99.1 interface=loopback
```

添加配置文件（profile）和提议（proposal）。本示例的对端监听所有 IKEv2 连接，因此路由器上的其他 IKEv2 配置（例如 road warrior）也使用同一配置文件：

```ros
/ip/ipsec/profile/add name=ike2 dh-group=ecp256,modp2048 \
    enc-algorithm=aes-256,aes-192,aes-128
/ip/ipsec/proposal/add name=ike2-gre auth-algorithms="" \
    enc-algorithms=aes-128-gcm pfs-group=none
```

AES-GCM 提议需要设置 `auth-algorithms=""`：该算法自身会对数据包进行认证。

添加 mode config，为客户端分配其地址以及服务器环回接口的地址；再添加策略组，以及针对这两个地址的策略模板：

```ros
/ip/ipsec/mode-config/add name=ike2-gre address=192.168.99.2 \
    address-prefix-length=32 split-include=192.168.99.1/32 \
    system-dns=no
/ip/ipsec/policy/group/add name=ike2-gre
/ip/ipsec/policy/add template=yes group=ike2-gre \
    proposal=ike2-gre src-address=192.168.99.1/32 \
    dst-address=192.168.99.2/32
```

添加用于监听 IKEv2 连接的对等体（若路由器已有对等体，请跳过）和标识。客户端没有固定地址，因此服务器上针对 IKE 和 ESP 的防火墙规则不得包含 `src-address`：

```ros
/ip/ipsec/peer/add name=ike2 exchange-mode=ike2 passive=yes \
    profile=ike2
/ip/ipsec/identity/add peer=ike2 secret=Example-psk-1 \
    generate-policy=port-strict mode-config=ike2-gre \
    policy-template-group=ike2-gre
```

添加 GRE 接口、为其添加地址，并添加通往另一个办公室网络的路由：

```ros
/interface/gre/add name=gre-tunnel1 local-address=192.168.99.1 \
    remote-address=192.168.99.2
/ip/address/add address=172.16.1.1/30 interface=gre-tunnel1
/ip/route/add dst-address=10.1.101.0/24 gateway=172.16.1.2
```

### 客户端 {#client}

客户端连接到服务器，因此其配置文件可以指定确切的算法。这些算法必须位于服务器的列表中：

```ros
/ip/ipsec/profile/add name=ike2-gre dh-group=ecp256 \
    enc-algorithm=aes-256
/ip/ipsec/proposal/add name=ike2-gre auth-algorithms="" \
    enc-algorithms=aes-128-gcm pfs-group=none
```

添加一个向服务器请求设置的 mode config、一个策略组和一个模板：

```ros
/ip/ipsec/mode-config/add name=ike2-gre responder=no
/ip/ipsec/policy/group/add name=ike2-gre
/ip/ipsec/policy/add template=yes group=ike2-gre \
    proposal=ike2-gre src-address=192.168.99.2/32 \
    dst-address=192.168.99.1/32
```

添加对等体，填写服务器的 DNS 名称或地址以及身份标识。使用 DNS 名称时，`address` 例如为 `address=example.sn.mynetname.net`：

```ros
/ip/ipsec/peer/add name=office1 address=203.0.113.1 \
    exchange-mode=ike2 profile=ike2-gre
/ip/ipsec/identity/add peer=office1 secret=Example-psk-1 \
    generate-policy=port-strict mode-config=ike2-gre \
    policy-template-group=ike2-gre
```

连接建立后，客户端获得的地址为 192.168.99.2，`/ip/ipsec/policy/print detail` 会显示一条从 192.168.99.2/32 到 192.168.99.1/32 的动态策略，且 `ph2-state=established`。

添加 GRE 接口、地址和路由：

```ros
/interface/gre/add name=gre-tunnel1 local-address=192.168.99.2 \
    remote-address=192.168.99.1
/ip/address/add address=172.16.1.2/30 interface=gre-tunnel1
/ip/route/add dst-address=10.1.202.0/24 gateway=172.16.1.1
```

两个办公室现在通过 GRE 隧道互相访问，IPsec 对 GRE 数据包进行加密。

## 阅读更多 {#read-more}

- [IPsec](/docs/virtual-private-networks/ipsec)：IKE 的工作原理、各菜单和算法
- [基于路由的 IPsec 与 XFRM](/docs/virtual-private-networks/ipsec/route-based-ipsec-xfrm)
- [IPsec 的防火墙与路由](/docs/virtual-private-networks/ipsec/firewall-and-routing)
- [故障排除](/docs/virtual-private-networks/ipsec/troubleshooting)
- [GRE](/docs/virtual-private-networks/gre)
