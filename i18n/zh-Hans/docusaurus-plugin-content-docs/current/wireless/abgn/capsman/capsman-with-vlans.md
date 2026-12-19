---
sidebar_key: "wireless/abgn/capsman/capsman-with-vlans"
sidebar_position: 2
title: "使用 CAPsMAN 的办公室 Wi-Fi（wireless 软件包）"
description: "使用无线软件包的 CAPsMAN 构建办公 Wi-Fi：每个接入点上设有员工 SSID 和访客 SSID，各自位于独立的 VLAN 中并启用 DHCP；默认防火墙阻止访客访问办公 LAN；路由器上启用 VLAN 过滤；接入点固定到路由器；接入点上使用带 VLAN 标签的本地转发；通过路由器进行管理器转发；为 CAP 连接配置证书。"
tags:
  - 'capsman'
  - 'vlan'
  - 'bridging'
source: https://manual.mikrotik.com/docs/wireless/abgn/capsman/capsman-with-vlans
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:11:40.428Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "使用 CAPsMAN 的办公室 Wi-Fi（wireless 软件包）"
---

**软件包：** `wireless`

本指南介绍如何为办公室搭建 Wi-Fi：接入点运行 `wireless` 软件包，并由一台运行 CAPsMAN（`/caps-man`）的路由器统一管理：

- `Office` 是员工 SSID，位于 VLAN 10，网段为 `192.168.10.0/24`。
- `Office-Guest` 是访客 SSID，位于 VLAN 20，网段为 `192.168.20.0/24`。访客无法访问办公局域网或员工 VLAN。
- 每个接入点在 5 GHz 和 2.4 GHz 上同时发送两个 SSID，并且只连接到办公路由器。

有关 CAPsMAN 的工作原理，请参阅 [How CAPsMAN works](/docs/wireless/abgn/capsman/ap-controller-capsman)。如果接入点使用 `wifi-qcom` 或 `wifi-qcom-ac` 软件包，请改为参阅 [Wi-Fi for an office with CAPsMAN](/docs/wireless/wifi/capsman/office-network)。

## 开始之前 {#before-you-begin}

- 办公路由器采用默认配置：LAN 网桥 `bridge`、`LAN` 接口列表和默认防火墙。本指南中，办公 LAN 为 `192.168.99.0/24`，路由器为 `192.168.99.1`。即使没有 Wi-Fi 射频，路由器也需要 `wireless` 软件包才能使用 `/caps-man`；安装方法请参阅[软件包](/docs/getting-started/installation-and-upgrade/packages)。
- 接入点运行 `wireless` 软件包（`/system/package/print` 可显示该软件包；使用 `wifi-qcom` 或 `wifi-qcom-ac` 软件包的接入点使用 [WiFi CAPsMAN](/docs/wireless/wifi/capsman/office-network)）。它们处于 CAP 模式（`/system/reset-configuration caps-mode=yes`）：接入点将所有端口桥接在 `bridgeLocal` 中，并在其上运行 DHCP Client，使用 CAPsMAN 管理其所有无线接口，并使用 `bridgeLocal` 进行本地转发。可在路由器的 DHCP 租约或 `/ip/neighbor` 中找到其地址。
- 路由器和接入点之间的交换机在通往路由器和接入点的端口上带标签传递 VLAN 10 和 VLAN 20；接入点的管理流量和办公 PC 的流量保持无标签。请参阅 [VLAN 示例：Trunk 端口和 Access 端口](/docs/bridging-and-switching#vlan-example-trunk-and-access-ports)。如果交换机无法承载 VLAN，或你不确定，请使用管理器转发，如本指南后文所述。

## 在路由器上创建 VLAN {#create-the-vlans-on-the-router}

创建员工和访客 VLAN，并配置地址和 DHCP Server。路由器是两个 VLAN 的 DNS 服务器：

```ros
/interface/vlan
add name=vlan10-staff vlan-id=10 interface=bridge
add name=vlan20-guest vlan-id=20 interface=bridge
/ip/address
add address=192.168.10.1/24 interface=vlan10-staff
add address=192.168.20.1/24 interface=vlan20-guest
/ip/pool
add name=pool-staff ranges=192.168.10.100-192.168.10.250
add name=pool-guest ranges=192.168.20.100-192.168.20.250
/ip/dhcp-server
add name=dhcp-staff interface=vlan10-staff address-pool=pool-staff
add name=dhcp-guest interface=vlan20-guest address-pool=pool-guest
/ip/dhcp-server/network
add address=192.168.10.0/24 gateway=192.168.10.1 dns-server=192.168.10.1
add address=192.168.20.0/24 gateway=192.168.20.1 dns-server=192.168.20.1
/ip/dns
set allow-remote-requests=yes
```

开启 VLAN 过滤，并仅在网桥本身以及每个通向接入点或带接入点的交换机的端口（此处为 `ether2`）上允许这两个 VLAN 通过。如果不启用 VLAN 过滤，任何 LAN 端口上使用 VLAN 10 标记流量的设备都会获得员工地址。无标签的 LAN 流量（包括接入点的管理流量）不受影响。请先开启[安全模式](/docs/getting-started/configuration-management#work-safely-with-safe-mode)：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=bridge,ether2 vlan-ids=10,20
/interface/bridge
set bridge vlan-filtering=yes
```

## 允许 VLAN 通过默认防火墙 {#let-the-vlans-through-the-default-firewall}

将员工 VLAN 添加到 `LAN` 列表，允许访客使用路由器的 DNS 服务器，并丢弃从访客发往 `LAN` 列表（办公 LAN 和员工 VLAN）的流量：

```ros
/interface/list/member
add list=LAN interface=vlan10-staff
/ip/firewall/filter
add chain=input action=accept in-interface=vlan20-guest \
    protocol=udp dst-port=53 comment="guests: DNS" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=accept in-interface=vlan20-guest \
    protocol=tcp dst-port=53 comment="guests: DNS over TCP" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=forward action=drop in-interface=vlan20-guest \
    out-interface-list=LAN comment="guests: no access to the LAN"
```

## 创建 CAPsMAN 配置文件 {#create-the-capsman-profiles}

在路由器上，为每个频段创建信道配置文件，为每个 SSID 创建安全配置文件，为每个 VLAN 创建 datapath，并创建配置配置文件：

```ros
/caps-man/channel
add name=ch-5ghz band=5ghz-a/n/ac control-channel-width=20mhz \
    extension-channel=XX skip-dfs-channels=yes
add name=ch-2ghz band=2ghz-b/g/n control-channel-width=20mhz \
    extension-channel=disabled
/caps-man/security
add name=sec-staff authentication-types=wpa2-psk encryption=aes-ccm \
    passphrase="change-this-staff-passphrase"
add name=sec-guest authentication-types=wpa2-psk encryption=aes-ccm \
    passphrase="change-this-guest-passphrase"
/caps-man/datapath
add name=dp-staff local-forwarding=yes vlan-mode=use-tag vlan-id=10 \
    client-to-client-forwarding=yes
add name=dp-guest local-forwarding=yes vlan-mode=use-tag vlan-id=20
/caps-man/configuration
add name=cfg-staff-5g ssid=Office country=latvia channel=ch-5ghz \
    security=sec-staff datapath=dp-staff
add name=cfg-staff-2g ssid=Office country=latvia channel=ch-2ghz \
    security=sec-staff datapath=dp-staff
add name=cfg-guest ssid=Office-Guest security=sec-guest \
    datapath=dp-guest
```

- 将 `country` 设置为接入点所在的国家或地区。
- `extension-channel=XX` 允许 5 GHz 射频使用 40 MHz 并选择扩展信道的位置。`skip-dfs-channels=yes` 使其避开需要雷达检测的信道；这样可用的 80 MHz 信道很少，因此 40 MHz 可为接入点提供更多可选信道。
- 数据路径使用本地转发：接入点用 VLAN 10 或 VLAN 20 标记客户端流量，并将其发送到交换机。`client-to-client-forwarding=yes` 允许同一接口上的员工设备互相访问。该选项默认关闭，因此同一接口上的访客无法互相访问；但通过 VLAN 20，位于另一频段或另一接入点上的访客可以互相访问。
- `cfg-guest` 没有信道或国家/地区设置：它在主配置的射频上作为第二个 SSID 运行。

## 预配接入点并启用 CAPsMAN {#provision-the-access-points-and-turn-on-capsman}

为 5 GHz 射频（802.11ac，然后是 802.11n）和 2.4 GHz 射频添加预配规则。每条规则创建一个主接口（即射频，使用员工 SSID）和一个从接口（同一射频上的第二个 SSID，供访客使用）。802.11ac 射频也支持 `an`，因此 `ac` 规则必须放在前面。让 CAPsMAN 仅在 LAN 网桥上响应，然后启用它：

```ros
/caps-man/provisioning
add action=create-dynamic-enabled hw-supported-modes=ac \
    master-configuration=cfg-staff-5g slave-configurations=cfg-guest \
    name-format=prefix-identity name-prefix=5g
add action=create-dynamic-enabled hw-supported-modes=an \
    master-configuration=cfg-staff-5g slave-configurations=cfg-guest \
    name-format=prefix-identity name-prefix=5g
add action=create-dynamic-enabled hw-supported-modes=gn \
    master-configuration=cfg-staff-2g slave-configurations=cfg-guest \
    name-format=prefix-identity name-prefix=2g
/caps-man/manager/interface
set [find default=yes] forbid=yes
add interface=bridge disabled=no
/caps-man/manager
set enabled=yes
```

`/caps-man/manager/interface` 中的条目创建时处于禁用状态，因此该代码块设置 `disabled=no`。保留一条匹配接入点所有射频的预配规则：如果某个射频不匹配任何规则，其接口将没有配置，并且可能在未应用你的设置的情况下作为接入点启动。

## 连接接入点 {#connect-the-access-points}

在每个接入点上设置其身份，并仅将其连接到路由器的地址：

```ros
/system/identity
set name=ap-reception
/interface/wireless/cap
set caps-man-addresses=192.168.99.1 discovery-interfaces=""
```

在路由器上，接入点处于已连接状态（`Run`），且每个射频都有一个 staff 接口和一个 guest 接口：

```ros
/caps-man/remote-cap/print
/caps-man/interface/print
```

```text
Columns: ADDRESS, NAME, STATE, RADIOS
#  ADDRESS             NAME                 STATE  RADIOS
0  192.168.99.8/52356  [48:8F:5A:A4:65:EF]  Run         2

Flags: M - MASTER; D - DYNAMIC; B - BOUND; I - INACTIVE
Columns: NAME, RADIO-MAC, MASTER-INTERFACE
#      NAME                 RADIO-MAC          MASTER-INTERFACE 
0 MDBI 2g-ap-reception-1    48:8F:5A:A4:65:F4  none             
1  DBI 2g-ap-reception-1-1  00:00:00:00:00:00  2g-ap-reception-1
2 MDB  5g-ap-reception-1    48:8F:5A:A4:65:F5  none             
3  DB  5g-ap-reception-1-1  00:00:00:00:00:00  5g-ap-reception-1
```

未使用证书时，CAPsMAN 通过接入点的基础 MAC 地址（设备的第一个 MAC 地址）显示该接入点。`I`（inactive）标记尚未运行的接口，例如在射频启动期间。在本地转发中，接入点会将其接口作为动态端口添加到 `bridgeLocal`，并将 VLAN 作为 PVID（端口 VLAN ID）；接入点为这些接口显示的无线设置并非 CAPsMAN 应用的设置，因此请在路由器上检查设置。

## 检查客户端 {#check-the-clients}

```ros
/caps-man/registration-table/print
/ip/dhcp-server/lease/print
```

```text
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, RX-SIGNAL
#  INTERFACE            SSID          MAC-ADDRESS        UPTIME    RX-SIGNAL
0  2g-ap-reception-1-1  Office-Guest  02:00:00:00:20:01  17s540ms  -42      
1  5g-ap-reception-1    Office        02:00:00:00:30:01  14s750ms  -54      

Flags: D - DYNAMIC
Columns: ADDRESS, MAC-ADDRESS, HOST-NAME, SERVER, STATUS, LAST-SEEN
#   ADDRESS         MAC-ADDRESS        HOST-NAME     SERVER      STATUS  LAS
0 D 192.168.10.250  02:00:00:00:30:01  mario-laptop  dhcp-staff  bound   11s
1 D 192.168.20.248  02:00:00:00:20:01  guest-phone   dhcp-guest  bound   10s
```

## 通过路由器转发客户端流量 {#forward-the-client-traffic-through-the-router}

如果交换机无法承载 VLAN，可让接入点将客户端流量发送至路由器（管理器转发）：

```ros
/caps-man/datapath
set dp-staff local-forwarding=no bridge=bridge
set dp-guest local-forwarding=no bridge=bridge
```

VLAN 设置保持不变。通过 IP 连接的接入点将流量发送至路由器的 UDP 端口 5247，**不加密**：任何能够访问其间的交换机的人都可以读取这些流量。交换机只能看到这些流量，看不到其中的 VLAN。路由器将接入点接口及其 VLAN 添加到网桥，客户端获得的地址与之前相同：

```ros
/interface/bridge/port/print where dynamic
/ip/dhcp-server/lease/print
```

```text
Flags: I - INACTIVE; D - DYNAMIC
Columns: INTERFACE, BRIDGE, HORIZON, TRUSTED, TRUSTED-RA, TRUSTED-DHCPV6, 
         TRUSTED-ARP, TRUSTED-IPSG, FAST-LEAVE, BPDU-GUARD, EDGE
#    INTERFACE            BRIDGE  HORI  TR  TR  TR  TR  TR  FA  BP  EDGE
4  D 5g-ap-reception-1    bridge  none  no  no  no  no  no  no  no  yes 
5 ID 5g-ap-reception-1-1  bridge  none  no  no  no  no  no  no  no  yes 
6 ID 2g-ap-reception-1    bridge  none  no  no  no  no  no  no  no  yes 
7  D 2g-ap-reception-1-1  bridge  none  no  no  no  no  no  no  no  yes 

Flags: D - DYNAMIC
Columns: ADDRESS, MAC-ADDRESS, HOST-NAME, SERVER, STATUS, LAST-SEEN
#   ADDRESS         MAC-ADDRESS        HOST-NAME     SERVER      STATUS  LAS
0 D 192.168.10.250  02:00:00:00:30:01  mario-laptop  dhcp-staff  bound   11s
1 D 192.168.20.248  02:00:00:00:20:01  guest-phone   dhcp-guest  bound   10s
```

在接入点上，无线接口现已禁用，其注释为 `CAPsMAN forwarding`；这是预期行为，因为接入点不再自行转发其流量。

## 保护接入点的连接 {#secure-the-connections-of-the-access-points}

在路由器上，让 CAPsMAN 创建其证书颁发机构和证书：

```ros
/caps-man/manager
set ca-certificate=auto certificate=auto
```

在每台接入点上，请求证书并将该接入点锁定到此 CAPsMAN。如果路由器被重置或更换，其证书颁发机构将丢失，已锁定的接入点会拒绝新的 CAPsMAN；请在每台接入点上设置 `lock-to-caps-man=no`，删除其证书，并再次设置 `certificate=request`：

```ros
/interface/wireless/cap
set certificate=request lock-to-caps-man=yes
```

CAPsMAN 现在按其证书名称列出接入点：

```ros
/caps-man/remote-cap/print
```

```text
Columns: ADDRESS, NAME, STATE, RADIOS
#  ADDRESS             NAME              STATE  RADIOS
0  192.168.99.8/46934  CAP-488F5AA465EF  Run         2
```

当每个接入点都有证书后，检查 `/caps-man/remote-cap/print` 是否仅列出你的接入点，然后要求证书。所有接入点都会重新连接，因此其客户端也会重新连接：

```ros
/caps-man/manager
set require-peer-certificate=yes
```

需要证书时，新接入点无法获取其第一个证书。要添加一个接入点，请设置 `require-peer-certificate=no`，等待新接入点以 `CAP-<MAC>` 名称出现在 `/caps-man/remote-cap/print` 中，然后再次将其设置为 `yes`。

## 为一个接入点仅分配 staff SSID {#give-one-access-point-only-the-staff-ssid}

匹配某个接入点身份标识且位于其他规则之前的规则，使其 5 GHz 射频仅分配员工 SSID。再次配置该接入点时会应用该规则；其客户端会重新连接：

```ros
/caps-man/provisioning
add action=create-dynamic-enabled identity-regexp="^ap-reception\$" \
    hw-supported-modes=ac master-configuration=cfg-staff-5g \
    name-format=prefix-identity name-prefix=5g place-before=0
/caps-man/remote-cap
provision [find identity=ap-reception]
```

引号内，`\$` 是字面量 `$`（身份标识的结尾）。同样，针对其 2.4 GHz 射频的规则可以不创建访客接口，或者 `action=none` 可使射频保持关闭。

## 相关页面 {#related-pages}

- [CAPsMAN 如何工作](/docs/wireless/abgn/capsman/ap-controller-capsman)
- [WiFi CAPsMAN](/docs/wireless/wifi) 及其 [办公网络指南](/docs/wireless/wifi/capsman/office-network)，适用于 `wifi-qcom` 和 `wifi-qcom-ac` 接入点。
- [VLAN 示例：trunk 和 access 端口](/docs/bridging-and-switching#vlan-example-trunk-and-access-ports)
- CLI 参考：[`/caps-man/manager`](/docs/cli-reference/caps-man/manager) 以及其他 `/caps-man` 菜单。
