---
sidebar_key: "wireless/wifi/capsman/office-network"
sidebar_position: 1
title: "使用 CAPsMAN 的办公室 Wi-Fi"
description: "使用 CAPsMAN 构建办公室 Wi-Fi：在每个接入点上配置一个员工 SSID 和一个访客 SSID，二者分别处于各自的 VLAN 中并启用 DHCP；默认防火墙阻止访客进入办公室 LAN；将接入点固定到 CAPsMAN 路由器；为一个接入点设置例外；接入点使用 wifi-qcom-ac 软件包；当交换机不承载 VLAN 时，在 CAPsMAN 上处理客户端流量；为 CAP 连接配置证书。"
tags:
  - 'wifi'
  - 'capsman'
  - 'vlan'
source: https://manual.mikrotik.com/docs/wireless/wifi/capsman/office-network
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "使用 CAPsMAN 的办公室 Wi-Fi"
---

**Package:** `wifi-qcom`, `wifi-qcom-ac`

本指南介绍如何搭建办公室的 Wi-Fi，其中多个接入点由一台路由器通过 CAPsMAN 管理：

- `Office` 是员工 SSID。员工设备在 VLAN 10（`192.168.10.0/24`）中获取地址。
- `Office-Guest` 是访客 SSID。访客在 VLAN 20（`192.168.20.0/24`）中获取地址，无法在同一接入点上相互访问，也无法访问办公室 LAN 或员工 VLAN。
- 每个接入点都在 5 GHz 和 2.4 GHz 上广播两个 SSID。接入点仅连接到办公室路由器。

路由器保存所有 Wi-Fi 设置。接入点连接时会获取其设置，路由器上的更改会同时下发到所有接入点。有关 CAPsMAN 的工作方式，请参阅 [WiFi CAPsMAN](/docs/wireless/wifi/capsman/docs/wireless/wifi/capsman)。

## 开始之前 {#before-you-begin}

- 办公路由器采用默认配置：LAN 网桥 `bridge`、`LAN` 接口列表和默认防火墙。路由器不需要 Wi-Fi 射频。本指南中，办公 LAN 为 `192.168.99.0/24`，路由器为 `192.168.99.1`；若使用默认的 `192.168.88.0/24`，请在 `caps-man-addresses` 中使用 `192.168.88.1`。
- 接入点使用 `wifi-qcom` 软件包（802.11ax 接入点，例如 cAP ax）。使用 `wifi-qcom-ac` 软件包的接入点需要执行本指南后文专门针对它们的小节中的额外步骤；仍运行 `wireless` 软件包的 802.11ac 接入点需先安装 `wifi-qcom-ac` 软件包，请参阅[替换 wireless 软件包](/docs/wireless/wifi/capsman/docs/wireless/wifi#replacing-wireless-package)。
- 每个接入点均处于 CAP 模式，拥有各自的标识，并具有 `192.168.99.0/24` 中的地址（由路由器的 DHCP Server 分配或手动设置）。要将接入点置于 CAP 模式，请使用 `/system/reset-configuration caps-mode=yes` 将其重置。在 CAP 模式下，接入点将其所有端口桥接在 `bridgeLocal` 中，在该接口上运行 DHCP Client，并将其射频交由 CAPsMAN 管理。可在路由器的 DHCP 租约或邻居列表（`/ip/neighbor`）中查找其地址。
- 路由器和接入点之间的交换机在与路由器及接入点相连的端口上以 tagged 方式传递 VLAN 10 和 VLAN 20；接入点的管理流量和办公 PC 保持 untagged。请参阅 [VLAN 示例：trunk 和 access 端口](/docs/bridging-and-switching#vlan-example-trunk-and-access-ports)。如果交换机无法承载 VLAN，或你不确定，请改为在 CAPsMAN 上处理客户端流量，具体如本指南后文所述。

## 在路由器上创建 VLAN {#create-the-vlans-on-the-router}

在 LAN 网桥上创建 staff 和 guest VLAN，并配置地址和 DHCP Server。路由器是两个 VLAN 的 DNS 服务器：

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

在 LAN 网桥中关闭 VLAN 过滤（默认）时，路由器会从每个 LAN 端口接收 VLAN 10 和 VLAN 20 帧：任意 LAN 端口上使用 VLAN 10 标记流量的设备会获得 staff 地址。开启 VLAN 过滤，并仅允许这两个 VLAN 通过网桥本身以及通向接入点或带接入点的交换机的每个端口，此处为 `ether2`。未标记的 LAN 流量不受影响。先开启 [Safe Mode](/docs/getting-started/configuration-management#work-safely-with-safe-mode)，这样导致连接中断的误操作会被撤销：

```ros
/interface/bridge/vlan
add bridge=bridge tagged=bridge,ether2 vlan-ids=10,20
/interface/bridge
set bridge vlan-filtering=yes
```

接入点自身的端口也会传递带标签的帧：在 CAP 模式下，接入点的所有端口都位于其网桥中，且未启用 VLAN 过滤。接入点的其他端口仅用于受信任的设备，或者按照 `wifi-qcom-ac` 接入点部分所述，在接入点上开启 VLAN 过滤。

## 允许 VLAN 通过默认防火墙 {#let-the-vlans-through-the-default-firewall}

默认防火墙会丢弃从不在 `LAN` 列表中的接口发往路由器的流量。新的 VLAN 接口不在该列表中：DHCP Server 仍会分配地址，但从 VLAN 发往路由器的 DNS 查询会被丢弃。

将员工 VLAN 添加到 `LAN` 列表，使员工设备能够像办公室 LAN 中的设备一样访问路由器。允许访客使用路由器的 DNS 服务器（UDP 和 TCP 端口 53），并丢弃从访客发往 `LAN` 列表的流量；该列表现在包含办公室 LAN 网桥（及其所有设备，例如文件服务器）和员工 VLAN：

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

转发规则可以放在 forward 链的末尾：位于其前面的默认规则均不接受来自访客 VLAN 的新连接。从 LAN 和员工 VLAN 到访客的连接仍然有效。

## 创建 Wi-Fi 配置文件 {#create-the-wi-fi-profiles}

在路由器上，为每个频段创建信道配置文件，为每个 SSID 创建安全配置文件，为每个 VLAN 创建 datapath，并创建将这些内容组合起来的配置配置文件：

```ros
/interface/wifi/channel
add name=ch-5ghz band=5ghz-ax width=20/40/80mhz \
    skip-dfs-channels=10min-cac
add name=ch-2ghz band=2ghz-ax width=20mhz frequency=2412,2437,2462
/interface/wifi/security
add name=sec-staff authentication-types=wpa2-psk,wpa3-psk \
    passphrase="change-this-staff-passphrase" ft=yes ft-over-ds=yes
add name=sec-guest authentication-types=wpa2-psk,wpa3-psk \
    passphrase="change-this-guest-passphrase"
/interface/wifi/datapath
add name=dp-staff vlan-id=10
add name=dp-guest vlan-id=20 client-isolation=yes
/interface/wifi/configuration
add name=cfg-staff-5g ssid=Office country=Latvia channel=ch-5ghz \
    security=sec-staff datapath=dp-staff
add name=cfg-staff-2g ssid=Office country=Latvia channel=ch-2ghz \
    security=sec-staff datapath=dp-staff
add name=cfg-guest ssid=Office-Guest security=sec-guest \
    datapath=dp-guest
```

将 `country` 设置为接入点所在的国家。在本示例中：

- **信道：** 5 GHz 射频自行选择信道，宽度最高 80 MHz。`skip-dfs-channels=10min-cac` 会让它们避开在使用前需要进行 10 分钟雷达检查的信道。2.4 GHz 射频从互不重叠的信道 1、6 和 11 中选择。
- **漫游：** `ft=yes` 为员工设备开启接入点之间的快速漫游（802.11r）。
- **VLAN：** datapath 会将每个 SSID 放入其对应的 VLAN。`client-isolation=yes` 会隔离同一接入点上的访客；不同接入点上的访客位于同一 VLAN 中，仍可相互访问。
- **访客 SSID：** `cfg-guest` 没有自己的信道或国家设置。它作为第二个 SSID 在员工配置的射频上运行。

之后对这些配置文件的更改会一次性应用到所有接入点。客户端会重新连接，使用 DFS 信道的射频会为新的雷达检查保持关闭约一分钟。请在非办公时间进行更改；使用 `skip-dfs-channels=all` 时，射频完全不使用 DFS 信道。

## 配置接入点 {#provision-the-access-points}

预配规则决定接入点的每个射频采用哪套配置。为每个频段添加一条规则，将 staff 配置作为主配置，将 guest 配置作为从配置，并在 LAN 网桥上启用 CAPsMAN：

```ros
/interface/wifi/provisioning
add action=create-dynamic-enabled supported-bands=5ghz-ax \
    master-configuration=cfg-staff-5g slave-configurations=cfg-guest \
    name-format=%I-5g
add action=create-dynamic-enabled supported-bands=2ghz-ax \
    master-configuration=cfg-staff-2g slave-configurations=cfg-guest \
    name-format=%I-2g
/interface/wifi/capsman
set enabled=yes interfaces=bridge
```

`name-format=%I-5g` 会根据接入点的标识为每个接口命名，例如 `ap-meeting-5g`。同一射频上的 guest 接口会获得在相同名称末尾添加 `2` 的名称。

## 连接接入点 {#connect-the-access-points}

在每个接入点上设置其标识，并将其连接到路由器的地址：

```ros
/system/identity
set name=ap-meeting
/interface/wifi/cap
set caps-man-addresses=192.168.99.1 discovery-interfaces=""
```

CAP 模式会在其 LAN 网桥（`discovery-interfaces=bridgeLocal`）上查找 CAPsMAN，并连接到在其中找到的任何 CAPsMAN，也会连接到同一 LAN 中另一台路由器上的 CAPsMAN。使用 `caps-man-addresses` 且不配置发现接口时，接入点会连接到办公室路由器。当接入点无法到达该路由器时，它还可以尝试其邻居列表中的其他 CAPsMAN；本指南最后一节中的证书可防止这种情况。CAP 模式已将访客接口放入 `bridgeLocal`，其数据路径为 `capdp`（`slaves-datapath=capdp`）。

## 检查接入点和客户端 {#check-the-access-points-and-the-clients}

在路由器上，接入点已连接，且其射频已具有 staff 和访客接口：

```ros
/interface/wifi/capsman/remote-cap/print \
    proplist=address,identity,state,board-name
/interface/wifi/print
```

```text
Columns: ADDRESS, IDENTITY, STATE, BOARD-NAME
#  ADDRESS       IDENTITY    STATE  BOARD-NAME      
0  192.168.99.7  ap-meeting  Ok     cAPGi-5HaxD2HaxD

Flags: M - MASTER; D - DYNAMIC; B - BOUND; I - INACTIVE
Columns: NAME, MASTER-INTERFACE, CONFIGURATION.SSID, CHANNEL.FREQUENCY, 
         CHANNEL.WIDTH
#      NAME            MASTER-INTERFACE  CONFIGURATIO  CHAN  CHANNEL.WIDTH
;;; operated by CAP 192.168.99.7, traffic processing on CAP
0 MDB  ap-meeting-2g                     Office        2412  20mhz        
                                                       2437               
                                                       2462               
;;; operated by CAP 192.168.99.7
1  DBI ap-meeting-2g2  ap-meeting-2g     Office-Guest                     
;;; operated by CAP 192.168.99.7, traffic processing on CAP
2 MDBI ap-meeting-5g                     Office              20/40/80mhz  
;;; operated by CAP 192.168.99.7
3  DBI ap-meeting-5g2  ap-meeting-5g     Office-Guest                     
```

`CHANNEL.FREQUENCY` 显示射频可使用的频率；在接入点上，`/interface/wifi/print` 中每个接口的注释显示正在使用的信道。`I`（inactive）标记尚未运行的接口，例如在进行 DFS 信道雷达检测期间的 5 GHz 射频接口；在此之前，这些接口不会接入客户端。

客户端连接后，注册表会显示每个客户端使用的接入点、射频和 SSID，DHCP 租约会显示 VLAN：

```ros
/interface/wifi/registration-table/print
/ip/dhcp-server/lease/print
```

```text
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, DHCP-ADDRESS
#   INTERFACE       SSID          MAC-ADDRESS        DHCP-ADDRESS  
0 A ap-meeting-2g2  Office-Guest  02:00:00:00:20:01  192.168.20.248
1 A ap-meeting-5g   Office        02:00:00:00:30:01  192.168.10.250

Flags: D - DYNAMIC
Columns: ADDRESS, MAC-ADDRESS, HOST-NAME, SERVER, STATUS, LAST-SEEN
#   ADDRESS         MAC-ADDRESS        HOST-NAME     SERVER      STATUS  LAS
0 D 192.168.20.248  02:00:00:00:20:01  guest-phone   dhcp-guest  bound   11s
1 D 192.168.10.250  02:00:00:00:30:01  mario-laptop  dhcp-staff  bound   11s
```

要检查防火墙，让来宾设备尝试访问办公 LAN 中的设备，例如位于 `192.168.99.7` 的接入点。该尝试会失败，来宾规则会统计被丢弃的数据包：

```ros
/ip/firewall/filter/print stats where comment~"guests"
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION  BYTES  PACKETS
;;; guests: DNS
5 input    accept      0        0
;;; guests: DNS over TCP
6 input    accept      0        0
;;; guests: no access to the LAN
8 forward  drop      112        2
```

## 为单个接入点设置独立配置 {#give-one-access-point-its-own-settings}

带有 `radio-mac` 的规则仅匹配一个射频。请将其放在频段规则之前（`place-before=0` 会将其置于规则 0 之前，即第一条规则），因为 CAPsMAN 使用第一条匹配的规则。在射频列表中查找该射频的 MAC 地址：

```ros
/interface/wifi/radio/print
```

```text
Columns: CAP, RADIO-MAC, INTERFACE
# CAP                      RADIO-MAC          INTERFACE    
0 ap-meeting@192.168.99.7  48:A9:8A:E0:2C:00  ap-meeting-5g
1 ap-meeting@192.168.99.7  48:A9:8A:E0:2C:01  ap-meeting-2g
```

以下配置块将 `ap-meeting` 的 2.4 GHz 射频保持在信道 11，例如使其避开邻居的网络。新规则不会更改已配置的射频，因此最后一条命令会重新配置该接入点：

```ros
/interface/wifi/channel
add name=ch-2ghz-meeting band=2ghz-ax width=20mhz frequency=2462
/interface/wifi/configuration
add name=cfg-staff-2g-meeting ssid=Office country=Latvia \
    channel=ch-2ghz-meeting security=sec-staff datapath=dp-staff
/interface/wifi/provisioning
add action=create-dynamic-enabled radio-mac=48:A9:8A:E0:2C:01 \
    master-configuration=cfg-staff-2g-meeting \
    slave-configurations=cfg-guest name-format=%I-2g place-before=0
/interface/wifi/capsman/remote-cap
provision [find identity=ap-meeting]
```

重新配置会再次创建该接入点所有射频的接口，因此其客户端会重新连接。该射频现在仅使用 2462 MHz：

```ros
/interface/wifi/print where name~"ap-meeting-2g"
```

```text
Flags: M - MASTER; D - DYNAMIC; B - BOUND
Columns: NAME, MASTER-INTERFACE, CONFIGURATION.SSID, CHANNEL.FREQUENCY, 
         CHANNEL.WIDTH
#     NAME            MASTER-INTERFACE  CONFIGURATION.SSID  CHAN  CHANN
;;; operated by CAP 192.168.99.7, traffic processing on CAP
4 MDB ap-meeting-2g                     Office              2462  20mhz
;;; operated by CAP 192.168.99.7, traffic processing on CAP
5  DB ap-meeting-2g2  ap-meeting-2g     Office-Guest                   
```

另一方面，对配置文件的更改会应用到所有使用该配置文件的接入点，无需重新配置。

## 添加使用 wifi-qcom-ac 软件包的接入点 {#add-access-points-with-the-wifi-qcom-ac-package}

使用 `wifi-qcom-ac` 软件包的接入点（802.11ac 接入点，例如 hAP ac³）需要单独的配置文件：

- 其射频支持 `5ghz-ac` 和 `2ghz-n` 频段，因此使用 `5ghz-ax` 的信道配置文件不会为其提供任何信道。
- 它们无法从 CAPsMAN 获取 VLAN：当数据路径中配置了 `vlan-id` 时，接口会显示 `vlan-id configured, but interface does not support assigning vlans`。接入点则改为将其接口加入自身网桥上的 VLAN。

在路由器上，添加不带 VLAN 的配置文件以及针对这些频段的规则。在 `ax` 规则之后添加这些规则：`ax` 射频也支持 `ac` 和 `n` 频段，且以第一条匹配的规则为准：

```ros
/interface/wifi/channel
add name=ch-5ghz-ac band=5ghz-ac width=20/40/80mhz \
    skip-dfs-channels=10min-cac
add name=ch-2ghz-n band=2ghz-n width=20mhz frequency=2412,2437,2462
/interface/wifi/datapath
add name=dp-guest-ac client-isolation=yes
/interface/wifi/configuration
add name=cfg-staff-5g-ac ssid=Office country=Latvia \
    channel=ch-5ghz-ac security=sec-staff
add name=cfg-staff-2g-ac ssid=Office country=Latvia \
    channel=ch-2ghz-n security=sec-staff
add name=cfg-guest-ac ssid=Office-Guest security=sec-guest \
    datapath=dp-guest-ac
/interface/wifi/provisioning
add action=create-dynamic-enabled supported-bands=5ghz-ac \
    master-configuration=cfg-staff-5g-ac \
    slave-configurations=cfg-guest-ac name-format=%I-5g
add action=create-dynamic-enabled supported-bands=2ghz-n \
    master-configuration=cfg-staff-2g-ac \
    slave-configurations=cfg-guest-ac name-format=%I-2g
```

在接入点上，将其连接到路由器，不使用 CAP 模式数据路径（`!datapath` 和 `!slaves-datapath` 会移除该设置），并让 CAPsMAN 创建静态访客接口，这些接口可以作为带 VLAN（`pvid`）的网桥端口：

```ros
/system/identity
set name=ap-reception
/interface/wifi
set [find default-name=wifi1] configuration.manager=capsman !datapath
set [find default-name=wifi2] configuration.manager=capsman !datapath
/interface/wifi/cap
set enabled=yes caps-man-addresses=192.168.99.1 \
    discovery-interfaces="" slaves-static=yes !slaves-datapath
```

接入点配置完成后，在接入点上查找访客接口的名称：

```ros
/interface/wifi/print
```

```text
Flags: M - MASTER; B - BOUND; R - RUNNING
Columns: NAME, MASTER-INTERFACE
#     NAME    MASTER-INTERFACE
;;; managed by CAPsMAN 192.168.99.1, traffic processing on CAP
;;; mode: AP, SSID: Office, channel: 2437/n
0 MBR wifi1                   
;;; managed by CAPsMAN 192.168.99.1, traffic processing on CAP
;;; mode: AP, SSID: Office, channel: 5540/ac/eeCe/D
1 MBR wifi2                   
;;; managed by CAPsMAN 192.168.99.1, traffic processing on CAP
;;; mode: AP, SSID: Office-Guest
2  BR wifi9   wifi1           
;;; managed by CAPsMAN 192.168.99.1, traffic processing on CAP
;;; mode: AP, SSID: Office-Guest
3  BR wifi10  wifi2           
```

此处访客接口为 `wifi9` 和 `wifi10`；编号可能因接入点不同而异。CAP 模式会将每个以太网端口添加为独立的网桥端口；请同样将 Wi-Fi 接口添加为独立端口，因为 `interface=all` 条目无法为它们分配各自的 PVID。`ether1` 是连接交换机的端口；请在接入点上也使用 Safe Mode。将员工接口放入 VLAN 10，将访客接口放入 VLAN 20，在 `ether1` 上以带标签方式发送这两个 VLAN，最后启用 VLAN 过滤。管理地址保持不带标签：

```ros
/interface/bridge/port
add bridge=bridgeLocal interface=wifi1 pvid=10
add bridge=bridgeLocal interface=wifi2 pvid=10
add bridge=bridgeLocal interface=wifi9 pvid=20
add bridge=bridgeLocal interface=wifi10 pvid=20
/interface/bridge/vlan
add bridge=bridgeLocal tagged=ether1 untagged=wifi1,wifi2 vlan-ids=10
add bridge=bridgeLocal tagged=ether1 untagged=wifi9,wifi10 vlan-ids=20
/interface/bridge
set bridgeLocal vlan-filtering=yes
```

在路由器上，此接入点的客户端会在相同的 VLAN 中获得地址：

```ros
/interface/wifi/registration-table/print
/ip/dhcp-server/lease/print
```

```text
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, DHCP-ADDRESS
#   INTERFACE         SSID          MAC-ADDRESS        DHCP-ADDRESS  
0 A ap-reception-2g2  Office-Guest  02:00:00:00:20:01  192.168.20.248
1 A ap-reception-5g   Office        02:00:00:00:30:01  192.168.10.250

Flags: D - DYNAMIC
Columns: ADDRESS, MAC-ADDRESS, HOST-NAME, SERVER, STATUS, LAST-SEEN
#   ADDRESS         MAC-ADDRESS        HOST-NAME     SERVER      STATUS  LAS
0 D 192.168.10.250  02:00:00:00:30:01  mario-laptop  dhcp-staff  bound   11s
1 D 192.168.20.248  02:00:00:00:20:01  guest-phone   dhcp-guest  bound   11s
```

## 在 CAPsMAN 上处理客户端流量 {#process-the-client-traffic-on-capsman}

如果路由器与接入点之间的交换机无法承载 VLAN，请让接入点将客户端流量发送至路由器。随后，路由器将其放入自身网桥上的 VLAN 中，交换机只能看到接入点与路由器之间的流量：

```ros
/interface/wifi/datapath
set dp-staff traffic-processing=on-capsman-secure bridge=bridge
set dp-guest traffic-processing=on-capsman-secure bridge=bridge
```

`on-capsman-secure` 会加密接入点与路由器之间的客户端流量；`on-capsman` 则以未加密方式发送。随后，路由器承载所有接入点的客户端流量，这会增加其负载。更改后，接入点会重新连接其客户端。它们的接口现在是路由器网桥的动态端口，客户端获得的地址与之前相同：

```ros
/interface/wifi/print where name~"meeting"
/interface/bridge/port/print where dynamic
/ip/dhcp-server/lease/print
```

```text
Flags: M - MASTER; D - DYNAMIC; B - BOUND; R - RUNNING
Columns: NAME, MASTER-INTERFACE, CONFIGURATION.SSID, CHANNEL.FREQUENCY, 
         CHANNEL.WIDTH
#      NAME            MASTER-INTERFACE  CONFIGURATIO  CHAN  CHANNEL.WIDTH
;;; operated by CAP 192.168.99.7, traffic processing on CAPsMAN
6 MDB  ap-meeting-2g                     Office        2462  20mhz        
;;; operated by CAP 192.168.99.7, traffic processing on CAPsMAN
7  DBR ap-meeting-2g2  ap-meeting-2g     Office-Guest                     
;;; operated by CAP 192.168.99.7, traffic processing on CAPsMAN
8 MDBR ap-meeting-5g                     Office              20/40/80mhz  
;;; operated by CAP 192.168.99.7, traffic processing on CAPsMAN
9  DB  ap-meeting-5g2  ap-meeting-5g     Office-Guest                     

Flags: I - INACTIVE; D - DYNAMIC
Columns: INTERFACE, BRIDGE, HORIZON, TRUSTED, TRUSTED-RA, TRUSTED-DHCPV6, 
         TRUSTED-ARP, TRUSTED-IPSG, FAST-LEAVE, BPDU-GUARD, EDGE, 
         POINT-TO-POINT
#    INTERFACE       BRIDGE  HORI  TR  TR  TR  TR  TR  FA  BP  EDGE  PO
0  D ap-meeting-5g   bridge  none  no  no  no  no  no  no  no  auto  no
1 ID ap-meeting-2g   bridge  none  no  no  no  no  no  no  no  auto  no
2  D ap-meeting-2g2  bridge  none  no  no  no  no  no  no  no  auto  no
3 ID ap-meeting-5g2  bridge  none  no  no  no  no  no  no  no  auto  no

Flags: D - DYNAMIC
Columns: ADDRESS, MAC-ADDRESS, HOST-NAME, SERVER, STATUS, LAST-SEEN
#   ADDRESS         MAC-ADDRESS        HOST-NAME     SERVER      STATUS  LAS
0 D 192.168.20.248  02:00:00:00:20:01  guest-phone   dhcp-guest  bound   12s
1 D 192.168.10.250  02:00:00:00:30:01  mario-laptop  dhcp-staff  bound   11s
```

路由器的 VLAN 设置保持不变。

使用 `wifi-qcom-ac` 软件包的无线路由器无法将客户端流量发送到 CAPsMAN：其接口显示 `data channel not supported`。请按照上一节的做法，保留其不带 `traffic-processing` 的配置文件；此时其 VLAN 需要由能够承载这些 VLAN 的交换机来转发。

## 保护接入点的连接 {#secure-the-connections-of-the-access-points}

默认情况下，CAPsMAN 接受任何接入的接入点。使用证书时，CAPsMAN 仅接受拥有其自身证书颁发机构所颁发证书的接入点，并且每个接入点仅连接到其首次连接的设备（路由器）。

在路由器上，让 CAPsMAN 创建其证书颁发机构及其自身的证书：

```ros
/interface/wifi/capsman
set ca-certificate=auto certificate=auto
```

在每个接入点上，请求证书并将该接入点锁定到此 CAPsMAN：

```ros
/interface/wifi/cap
set certificate=request lock-to-caps-man=yes
```

在路由器上检查每个接入点是否都有证书：

```ros
/certificate/print
/interface/wifi/capsman/remote-cap/print \
    proplist=address,identity,state,common-name
```

```text
Flags: K - PRIVATE-KEY; A - AUTHORITY; I - ISSUED; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME
#      NAME                          TRUST-S  COMMON-NAME                 
0 KA T WiFi-CAPsMAN-CA-48A98AA4345A  capsman  WiFi-CAPsMAN-CA-48A98AA4345A
1 K I  WiFi-CAPsMAN-48A98AA4345A     capsman  WiFi-CAPsMAN-48A98AA4345A   
2   I  CAP-48A98AE02BFE              capsman  CAP-48A98AE02BFE            
3   I  CAP-488F5AA465EF              capsman  CAP-488F5AA465EF            

Columns: ADDRESS, IDENTITY, STATE, COMMON-NAME
#  ADDRESS       IDENTITY      STATE  COMMON-NAME     
0  192.168.99.7  ap-meeting    Ok     CAP-48A98AE02BFE
1  192.168.99.8  ap-reception  Ok     CAP-488F5AA465EF
```

当每个接入点都有证书后，请检查 `/interface/wifi/capsman/remote-cap/print` 是否仅列出你的接入点，然后要求提供证书：

```ros
/interface/wifi/capsman
set require-peer-certificate=yes
```

所有接入点都会重新连接，因此其客户端也会重新连接；请在非办公时间执行此操作。仅在最后一个接入点获得证书后再启用该功能：启用期间，没有证书的接入点无法获取证书，且路由器会为其记录 `ssl: empty certificate chain received`。如果稍后要添加接入点，请关闭 `require-peer-certificate`，直到新接入点获得证书。

如果路由器丢失了 CAPsMAN 的证书颁发机构（例如在重置之后），CAPsMAN 会创建一个新的证书颁发机构，并以 `ssl: unknown CA certificate` 拒绝接入点。请备份路由器的配置和证书。要重新连接接入点，请关闭 `require-peer-certificate`，然后在该接入点上删除证书并申请新证书：

```ros
/certificate
remove [find]
/interface/wifi/cap
set certificate=request
```

相同的步骤可连接丢失证书的接入点，例如在重置之后。如果路由器仍保有名称与该接入点相同的证书，则不会签发新证书，并记录 `certificate issue failed - a valid certificate with the same common name already exists`；请删除路由器上的该证书，此处以 `CAP-488F5AA465EF` 为例：

```ros
/certificate/remove [find common-name=CAP-488F5AA465EF]
```

## 相关页面 {#related-pages}

- [WiFi CAPsMAN](/docs/wireless/wifi/capsman/docs/wireless/wifi/capsman)：详述 CAPsMAN 的工作原理、配置下发和流量处理。
- [在接入点之间引导客户端切换](/docs/wireless/wifi/configuring-steering)、[在同一个 SSID 上使用按设备口令和 VLAN](/docs/wireless/wifi/configuring-ppsk)、[使用 User Manager 实现企业级 Wi-Fi 和 MAC 认证](/docs/wireless/wifi/configuring-enterprise-and-mac-authentication)：同一网络的其他设置。
- CLI 参考：[`/interface/wifi/capsman`](/docs/wireless/wifi/capsman/docs/cli-reference/interface/wifi/capsman)、[`/interface/wifi/capsman/remote-cap`](/docs/cli-reference/interface/wifi/capsman/remote-cap)、[`/interface/wifi/provisioning`](/docs/cli-reference/interface/wifi/provisioning)、[`/interface/wifi/cap`](/docs/cli-reference/interface/wifi/cap)、[`/interface/wifi/datapath`](/docs/cli-reference/interface/wifi/datapath)。
