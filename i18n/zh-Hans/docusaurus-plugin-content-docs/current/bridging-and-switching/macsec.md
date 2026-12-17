---
sidebar_key: "bridging-and-switching/macsec"
sidebar_position: 4
title: "MACsec"
description: 'Configure MACsec on RouterOS with manual CAK/CKN keys, direct and bridged links, cipher selection, MTU planning, monitoring, and troubleshooting.'
tags:
  - 'macsec'
source: https://manual.mikrotik.com/docs/bridging-and-switching/macsec
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T12:44:42.589Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

媒体访问控制安全（MACsec）由 IEEE 802.1AE 定义，通过机密性、完整性和真实性保护以太网流量。协商完成后，MACsec 保护第 2 层有效载荷，包括 ARP、DHCP、LLDP 及更高层协议。

RouterOS 无需专用硬件即可在软件中运行 MACsec。硬件卸载仅在选定的端口和模块上可用；`H` 标志表示卸载已启用。

:::warning
RouterOS 需要手动配置连接关联密钥（CAKs）和连接关联名称（CKNs）。它不会通过 dot1x 自动预配或轮换这些值。软件 MACsec 和 MACsec 硬件卸载均不支持重放保护。
:::

## 保护直连链路 {#secure-a-direct-link}

本示例在两台路由器之间创建一条路由式 MACsec 链路。每台路由器都以 `ether5` 作为物理父接口，并使用一个 MACsec 接口承载 IP 流量。如果该父接口已经是管理接口，请改用其他父接口，并先将其从任何网桥中移除。一个父接口上只能存在一个 MACsec 接口。

在 Router1 上，创建不带 CAK 或 CKN 的 MACsec 接口，以生成随机值：

```ros
/interface/macsec/add name=macsec1 interface=ether5
/ip/address/add address=192.0.2.1/24 interface=macsec1
/interface/macsec/print show-sensitive
```

在 Router2 上，创建具有相同 CAK 和 CKN 的接口。以下值仅属于本示例；请使用在您自己的路由器上生成的值：

```ros
/interface/macsec/add name=macsec1 interface=ether5 \
    cak=30E8EE41D1127D738016A22475AC6459 \
    ckn=F5032E94636D5B68F3D31A9BB17A1F689B9EC4AD0EC6EC2C6E4BEC652112FD59
/ip/address/add address=192.0.2.2/24 interface=macsec1
```

协商完成后，`print show-sensitive` 会显示生成的值以及打开状态：

```text
Flags: R - RUNNING
1  R name="macsec1" mtu=1468 interface=ether5 status="open-encrypted"
     cak=30E8EE41D1127D738016A22475AC6459
     ckn=F5032E94636D5B68F3D31A9BB17A1F689B9EC4AD0EC6EC2C6E4BEC652112FD59
     profile=default
```

CAK 属于敏感信息。请保护包含 CAK 的配置导出文件和终端输出。

检查协商后的角色和加密算法：

```ros
/interface/macsec/monitor [find name=macsec1] once
```

```text
    key-server: yes        
  cipher-suite: aes-gcm-128
```

在本示例中，Router1 是密钥服务器。当优先级相同时，由较低的 MAC 地址决定该角色。

确认路由连通性：

```ros
/ping 192.0.2.2 count=3
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 192.0.2.2                                  56  64 558us     
    1 192.0.2.2                                  56  64 407us     
    2 192.0.2.2                                  56  64 363us     
    sent=3 received=3 packet-loss=0% min-rtt=363us avg-rtt=442us 
   max-rtt=558us 
```

## 桥接两条 MACsec 链路 {#bridge-two-macsec-links}

在此拓扑中，Host1 连接到 Switch 的 `ether2`，Host2 连接到 Switch 的 `ether3`。交换机为每个主机提供一个独立密钥的 MACsec 接口，并将这些接口添加到 `bridge1`。不要将物理父接口添加到同一网桥。

在 Host1 和 Host2 上，创建不带密钥的 MACsec 以生成独立的值，然后使用 `print show-sensitive` 读取它们：

```ros
# Host1
/interface/macsec/add name=macsec1 interface=ether2
/ip/address/add address=10.255.10.10/24 interface=macsec1

# Host2
/interface/macsec/add name=macsec1 interface=ether2
/ip/address/add address=10.255.10.20/24 interface=macsec1
```

将每个主机的 CAK 和 CKN 复制到对应的交换机接口。这些示例值不适合生产环境部署：

```ros
# Switch: link to Host1
/interface/macsec/add name=macsec1 interface=ether2 \
    comment=Host1 \
    cak=7A5DF27E34AA7CDDCE49663FEB43B12C \
    ckn=A682055203B82FF163026274E3127DFF5EBBE5F8E1EAD9ED8BC2D3A606EC26EE

# Switch: link to Host2
/interface/macsec/add name=macsec2 interface=ether3 \
    comment=Host2 \
    cak=9ECB5F80D68594B80C1039F01A7A4BC7 \
    ckn=C3CB27F1FB0AB62FEE848536A7F45C4B173FC3DC6320AF60C662DCF1A71B962C
```

当两条链路都达到 `open-encrypted` 后，仅将 MACsec 接口添加到网桥：

```ros
/interface/bridge/add name=bridge1 protocol-mode=none
/interface/bridge/port/add bridge=bridge1 interface=macsec1
/interface/bridge/port/add bridge=bridge1 interface=macsec2
```

之后，Host1 即可通过加密网桥访问 Host2：

```ros
# Host1
/ping 10.255.10.20 count=5
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 10.255.10.20                               56  64 981us     
    1 10.255.10.20                               56  64 571us     
    2 10.255.10.20                               56  64 605us     
    3 10.255.10.20                               56  64 953us     
    4 10.255.10.20                               56  64 855us     
    sent=5 received=5 packet-loss=0% min-rtt=571us avg-rtt=793us 
   max-rtt=981us 
```

## 管理密钥与加密套件 {#manage-keys-and-ciphers}

CAK 为 16 字节（32 个十六进制字符），CKN 为 32 字节（64 个十六进制字符）。如果省略其中任一值，RouterOS 会自动生成。两端需要使用相同的 CAK 和 CKN；两者不匹配时，链路会一直处于协商状态，无法转发数据。

MACsec Key Agreement（MKA）协议为每条点对点连接选举一个密钥服务器，并维护对等端的存活状态。密钥服务器生成并分发安全关联密钥（SAK）。数据包编号耗尽会触发 SA 替换。`aes-gcm-xpn-128` 可扩展数据包编号空间，并减少因编号耗尽而触发的替换；但无法消除这类替换。

配置文件控制选举和加密套件：

- `server-priority` 默认值为 10。数值越小越优先。优先级相同时，使用 MAC 地址最低者作为密钥服务器。
- 自定义配置文件必须指定 `ciphers`。内置默认配置文件使用 `aes-gcm-128`。另一个受支持的套件是 `aes-gcm-xpn-128`；不支持 AES-GCM-256。
- 密钥服务器按照自身配置文件中的顺序选择第一个共同套件。没有共同套件的对等端无法转发流量。请检查两端：一端可能报告 `open-encrypted`，而另一端仍处于 `negotiating`。

在两台路由器上创建 XPN 配置文件，并将其分配给 MACsec 接口：

```ros
/interface/macsec/profile/add name=site-xpn \
    ciphers=aes-gcm-xpn-128 server-priority=20
/interface/macsec/set [find name=macsec1] profile=site-xpn
```

使用单一匹配套件，以确保配置具有确定性。列出多个套件时，请使用 `/interface/macsec/monitor` 检查所选值。

## Plan MTU

MACsec 会增加 32 字节。只读 L2MTU 为父接口 L2MTU 减去这 32 字节后的值，且不能直接修改。MACsec 的默认 MTU 为 1468，可适配 1500 字节的父接口 MTU。

要承载 1500 字节的内层 IP 数据包，请将物理 MTU 增大到 1532，并在两台路由器上都将 MACsec MTU 设置为 1500。确保物理 L2MTU 也有足够的余量：

```ros
/interface/ethernet/set [find default-name=ether5] mtu=1532
/interface/macsec/set [find name=macsec1] mtu=1500
```

更改 MTU 后，等待状态变为 `open-encrypted`，然后测试所需的数据包大小：

```ros
/ping 192.0.2.2 size=1500 do-not-fragment
```

Insufficient L2MTU can silently drop traffic even when ping or MACsec negotiation succeeds. Test application-sized packets and every bridge in the path rather than relying on negotiation status alone.

## Monitor and troubleshoot

Use these commands to inspect negotiation, roles and detailed counters:

```ros
/interface/macsec/print detail
/interface/macsec/monitor [find name=macsec1] once
/interface/macsec/print stats
```

`open-encrypted` indicates local encrypted state, not successful peer negotiation or end-to-end forwarding. Check both peers and then work through the path:

1. **Compare CAK and CKN.** Different values prevent negotiation. Use `print show-sensitive` when reading them.
2. **Compare profiles.** Both peers need a common cipher suite. Check `cipher-suite` and `key-server` on both monitors.
3. **Check the parent.** A parent already in a bridge produces an invalid interface with `Interface is already a slave`. A second MACsec on the same parent is rejected with `interface already used`.
4. **Check MTU and L2MTU.** Small packets can pass while larger application traffic is dropped. Increase physical headroom or reduce the MACsec MTU.
5. **Check forwarding.** Test routed traffic, bridge traffic and non-IP discovery protocols separately. `/ip/neighbor/print` can help verify CDP, LLDP and MNDP through a MACsec bridge.

The detailed statistics include aggregate Secure Channel (SC) counters and per-Secure Association (SA) values. They cover encrypted/decrypted traffic, validation failures and other error conditions defined by IEEE 802.1AE. Reset all detailed counters when starting a new measurement:

```ros
/interface/macsec/reset-counters [find name=macsec1]
```

## Hardware offload

Software MACsec consumes CPU but requires no special MACsec hardware. Offload is optional and depends on the Ethernet port, pluggable module, board revision and cipher suite. XPN support is not available on every MACsec-capable port or module.

The `H` flag indicates active hardware offload; its absence does not prevent software forwarding. Do not infer offload support from the device family alone or assume that offloaded forwarding is always faster.

For all interface, profile, monitor and counter-reset details, see the [MACsec CLI reference](/docs/bridging-and-switching/macsec).
