---
sidebar_key: "wireless/abgn/capsman/capsman-with-vlans"
sidebar_position: 2
title: "Wi-Fi for an office with CAPsMAN (wireless package)"
description: 'Build the Wi-Fi of an office with the CAPsMAN of the wireless package: a staff SSID and a guest SSID on every access point, each in its own VLAN with DHCP, guests kept out of the office LAN by the default firewall, VLAN filtering on the router, access points pinned to the router, local forwarding with VLAN tags on the access points, manager forwarding through the router, and certificates for the CAP connections.'
tags:
  - 'capsman'
  - 'vlan'
  - 'bridging'
source: https://manual.mikrotik.com/docs/wireless/abgn/capsman/capsman-with-vlans
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:40:13.013Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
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

## Let the VLANs through the default firewall

Add the staff VLAN to the `LAN` list, let guests use the router's DNS server, and drop traffic from guests to the `LAN` list (the office LAN and the staff VLAN):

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

## Create the CAPsMAN profiles

On the router, create a channel profile for each band, a security profile for each SSID, a datapath for each VLAN and the configuration profiles:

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

- Set `country` to the country of the access points.
- `extension-channel=XX` lets the 5 GHz radios use 40 MHz and choose the position of the extension channel. `skip-dfs-channels=yes` keeps them off channels that need a radar check; that leaves few 80 MHz channels, so 40 MHz gives the access points more channels to choose from.
- The datapaths use local forwarding: the access points tag the client traffic with VLAN 10 or VLAN 20 and send it to the switch. `client-to-client-forwarding=yes` lets staff devices on the same interface reach each other. It is off by default, so guests on the same interface cannot reach each other; guests on another band or another access point can, through VLAN 20.
- `cfg-guest` has no channel or country: it runs as a second SSID on the radio of the master configuration.

## Provision the access points and turn on CAPsMAN

Add provisioning rules for the 5 GHz radios (802.11ac, then 802.11n) and the 2.4 GHz radios. Each rule creates a master interface (the radio, with the staff SSID) and a slave interface (a second SSID on the same radio, the guests). An 802.11ac radio also supports `an`, so the `ac` rule has to come first. Let CAPsMAN answer only on the LAN bridge, and turn it on:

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

An entry in `/caps-man/manager/interface` is created disabled, so the block sets `disabled=no`. Keep a provisioning rule that matches every radio of your access points: a radio that no rule matches gets interfaces without a configuration and can start as an access point without your settings.

## Connect the access points

On each access point, set its identity and connect it to the router's address only:

```ros
/system/identity
set name=ap-reception
/interface/wireless/cap
set caps-man-addresses=192.168.99.1 discovery-interfaces=""
```

On the router, the access point is connected (`Run`), and each radio has a staff and a guest interface:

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

Without a certificate, CAPsMAN shows the access point by its base MAC address (the first MAC address of the device). `I` (inactive) marks interfaces that do not run yet, for example while the radio starts. In local forwarding, the access point adds its interfaces to `bridgeLocal` as dynamic ports with the VLAN as PVID (port VLAN ID); the wireless settings that the access point shows for them are not the ones CAPsMAN applied, so check the settings on the router.

## Check the clients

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

## Forward the client traffic through the router

If the switches cannot carry VLANs, let the access points send the client traffic to the router (manager forwarding):

```ros
/caps-man/datapath
set dp-staff local-forwarding=no bridge=bridge
set dp-guest local-forwarding=no bridge=bridge
```

The VLAN settings stay as they are. Access points that connect over IP send the traffic to UDP port 5247 of the router, **unencrypted**: anyone with access to the switches between them can read it. The switches see only this traffic, not the VLANs inside it. The router adds the access point interfaces to its bridge with their VLAN, and the clients get the same addresses as before:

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

On the access point, the wireless interfaces are now disabled, and their comment says `CAPsMAN forwarding`; this is expected, because the access point no longer forwards their traffic itself.

## Secure the connections of the access points

On the router, let CAPsMAN create its certificate authority and certificate:

```ros
/caps-man/manager
set ca-certificate=auto certificate=auto
```

On each access point, request a certificate and lock the access point to this CAPsMAN. If the router is reset or replaced, its certificate authority is lost and locked access points refuse the new CAPsMAN; on each of them, set `lock-to-caps-man=no`, remove its certificates and set `certificate=request` again:

```ros
/interface/wireless/cap
set certificate=request lock-to-caps-man=yes
```

CAPsMAN now lists the access point by the name of its certificate:

```ros
/caps-man/remote-cap/print
```

```text
Columns: ADDRESS, NAME, STATE, RADIOS
#  ADDRESS             NAME              STATE  RADIOS
0  192.168.99.8/46934  CAP-488F5AA465EF  Run         2
```

When every access point has a certificate, check that `/caps-man/remote-cap/print` lists only your access points, then require certificates. All access points reconnect, so their clients reconnect too:

```ros
/caps-man/manager
set require-peer-certificate=yes
```

While certificates are required, a new access point cannot get its first certificate. To add one, set `require-peer-certificate=no`, wait until the new access point is in `/caps-man/remote-cap/print` with its `CAP-<MAC>` name, and set it to `yes` again.

## Give one access point only the staff SSID

A rule that matches the identity of one access point, placed before the other rules, gives its 5 GHz radio only the staff SSID. Provisioning that access point again applies it; its clients reconnect:

```ros
/caps-man/provisioning
add action=create-dynamic-enabled identity-regexp="^ap-reception\$" \
    hw-supported-modes=ac master-configuration=cfg-staff-5g \
    name-format=prefix-identity name-prefix=5g place-before=0
/caps-man/remote-cap
provision [find identity=ap-reception]
```

Inside the quotes, `\$` is a literal `$` (the end of the identity). In the same way, a rule for its 2.4 GHz radio can create no guest interface, or `action=none` can leave a radio off.

## Related pages

- [How CAPsMAN works](/docs/wireless/abgn/capsman/ap-controller-capsman)
- [WiFi CAPsMAN](/docs/wireless/wifi) and its [office guide](/docs/wireless/wifi/capsman/office-network), for `wifi-qcom` and `wifi-qcom-ac` access points.
- [VLAN example: trunk and access ports](/docs/bridging-and-switching#vlan-example-trunk-and-access-ports)
- CLI reference: [`/caps-man/manager`](/docs/cli-reference/caps-man/manager) and the other `/caps-man` menus.
