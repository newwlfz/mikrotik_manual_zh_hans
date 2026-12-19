---
sidebar_key: "wireless/wifi/configuring-ppsk"
sidebar_position: 6
title: "单个 SSID 上的每设备密码短语和 VLAN"
description: "为一个 SSID 上的设备组分配各自的密码短语（PPSK，多密码短语）：员工笔记本电脑、IoT 设备和访客共享该 SSID，但使用不同的密码短语；将 IoT 设备和访客放入各自配有 DHCP 和 DNS 的 VLAN，路由器阻止其访问办公 LAN，访客在接入点上相互隔离，访客密码短语会过期，并且可在不更改其他密码短语的情况下撤销或替换某个密码短语。"
tags:
  - 'wifi'
  - 'capsman'
  - 'ppsk'
  - 'vlan'
source: https://manual.mikrotik.com/docs/wireless/wifi/configuring-ppsk
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T14:08:08.082Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "单个 SSID 上的每设备密码短语和 VLAN"
---

**Package:** `wifi-qcom`

整个 Wi-Fi 网络只用一个口令时，更改口令意味着要在每台笔记本电脑、打印机和传感器上输入新口令。借助每设备口令（PPSK，RouterOS 中的 `multi-passphrase`），一个 SSID 可以接受多个口令。一个口令可以属于单个设备，也可以属于一组设备；接入点会根据客户端所使用的口令来区别对待它：可以将其放入某个 VLAN、将其与其他客户端隔离，或在指定日期停止接受该口令。

本指南配置一个 SSID `Office`，其中包含三个口令：

- 员工笔记本电脑，位于办公 LAN；
- 打印机和传感器，位于 VLAN 30；
- 访客，位于 VLAN 40，相互隔离，有效期至指定日期。

路由器允许 IoT 设备和访客访问路由器本身，但不允许访问办公 LAN。

## 开始之前 {#before-you-begin}

- CAPsMAN 路由器有 LAN 网桥 `bridge`，其地址为 `192.168.99.1`，并且它是该 LAN 的路由器。
- 每个接入点的 LAN 端口都位于名为 `bridge` 的网桥中，并具有一个 LAN 地址。在本指南中，接入点成为 CAPsMAN 路由器的 CAP。关于 CAPsMAN 的通用信息，请参阅 [CAPsMAN](/docs/wireless/wifi/capsman)。
- 接入点使用 `wifi-qcom` 软件包。它们从 CAPsMAN 获取口令的 VLAN，无需自行配置 VLAN。使用 `wifi-qcom-ac` 软件包的接入点不接受带有 VLAN 的口令的客户端；请参阅 [multi-passphrase CLI 参考](/docs/cli-reference/interface/wifi/security/multi-passphrase)中的 `vlan-id`。
- 路由器与接入点的网桥上均关闭了 VLAN 过滤，它们之间的交换机透传带标签的帧。若开启 VLAN 过滤，请按 [使用 CAPsMAN 的办公室 Wi-Fi](/docs/wireless/wifi/capsman/office-network) 中的方法将 VLAN 添加到网桥 VLAN 表。

## 创建 SSID 和口令 {#create-the-ssid-and-the-passphrases}

在 CAPsMAN 路由器上，将口令添加到组中，创建使用该组的安全配置文件，并使用它创建 `Office` SSID。预配规则将该 SSID 下发到接入点的 5 GHz 和 2.4 GHz 射频：

```ros
/interface/wifi/security/multi-passphrase
add group=office-keys passphrase="change-this-staff-passphrase" \
    comment=staff
add group=office-keys passphrase="change-this-iot-passphrase" \
    comment=iot
add group=office-keys passphrase="change-this-guest-passphrase" \
    comment=guest expires="2026-12-31 18:00:00"
/interface/wifi/security
add name=sec-ppsk authentication-types=wpa2-psk \
    multi-passphrase-group=office-keys
/interface/wifi/configuration
add name=cfg-office ssid=Office country=Latvia security=sec-ppsk
/interface/wifi/provisioning
add action=create-dynamic-enabled supported-bands=5ghz-ax \
    master-configuration=cfg-office name-format=%I-5g
add action=create-dynamic-enabled supported-bands=2ghz-ax \
    master-configuration=cfg-office name-format=%I-2g
/interface/wifi/capsman
set enabled=yes interfaces=bridge
```

在每个接入点上，创建将 Wi-Fi 接口加入网桥的数据路径，开启 CAP 服务并将射频移交给 CAPsMAN：

```ros
/interface/wifi/datapath
add name=capdp bridge=bridge
/interface/wifi/cap
set enabled=yes caps-man-addresses=192.168.99.1 \
    discovery-interfaces=none
/interface/wifi
set [find] configuration.manager=capsman datapath=capdp
```

各项设置的作用：

- `office-keys` 组中的每个条目都是该 SSID 接受的口令。注释用于注明使用该口令的设备或设备组。
- `expires` 按 CAPsMAN 路由器的时钟设置日期和时间，超过该时间后，接入点会断开使用该口令的客户端，并不再接受该口令。请保持路由器时钟准确，例如通过 NTP 同步。
- `authentication-types=wpa2-psk`：组中的口令适用于 WPA2-PSK，不适用于 WPA3-PSK；详情请参阅 [multi-passphrase CLI 参考](/docs/cli-reference/interface/wifi/security/multi-passphrase)。仅允许 WPA3-PSK 的客户端无法连接。
- `country` 设置射频的监管规则。请将其设置为接入点所在的国家或地区。
- 当已有客户端的 SSID 更改为 PPSK 时，请将其原口令用作员工条目，以便员工笔记本电脑继续正常工作。

## 检查客户端使用哪个口令 {#check-which-passphrase-a-client-uses}

注册表会在每个客户端上方显示对应口令条目的注释：

```ros
/interface/wifi/registration-table/print detail
```

```text
Flags: A - AUTHORIZED
0  A ;;; guest
     interface=ap-meeting-5g ssid="Office" mac-address=02:00:00:00:40:01
     uptime=3s signal=-35 auth-type=wpa2-psk mfp=yes band=5ghz-ac
 
1  A ;;; iot
     interface=ap-meeting-5g ssid="Office" mac-address=02:00:00:00:30:01
     uptime=1s signal=-23 auth-type=wpa2-psk mfp=yes band=5ghz-ax
```

## 将 IoT 设备和访客置于各自的 VLAN 中 {#put-iot-devices-and-guests-in-their-own-vlans}

在 CAPsMAN 路由器上，为每个 VLAN 在 LAN 网桥上创建 VLAN 接口，为其配置地址和 DHCP Server，并将路由器用作 DNS 服务器。然后为 IoT 密码短语和访客密码短语分别分配其 VLAN，并隔离访客：

```ros
/interface/vlan
add name=vlan30-iot vlan-id=30 interface=bridge
add name=vlan40-guest vlan-id=40 interface=bridge
/ip/address
add address=192.168.30.1/24 interface=vlan30-iot
add address=192.168.40.1/24 interface=vlan40-guest
/ip/pool
add name=pool-iot ranges=192.168.30.100-192.168.30.200
add name=pool-guest ranges=192.168.40.100-192.168.40.200
/ip/dhcp-server
add name=dhcp-iot interface=vlan30-iot address-pool=pool-iot
add name=dhcp-guest interface=vlan40-guest address-pool=pool-guest
/ip/dhcp-server/network
add address=192.168.30.0/24 gateway=192.168.30.1 dns-server=192.168.30.1
add address=192.168.40.0/24 gateway=192.168.40.1 dns-server=192.168.40.1
/ip/dns
set allow-remote-requests=yes
/interface/wifi/security/multi-passphrase
set [find comment=iot] vlan-id=30
set [find comment=guest] vlan-id=40 isolation=yes
```

这些设置的作用：

- `vlan-id` 将使用该密码短语的客户端放入该 VLAN。接入点将其流量加上标签发送到路由器，路由器再从该 VLAN 的 DHCP Server 为其分配地址。
- `isolation=yes` 阻止访客通过接入点相互访问。该隔离在同一个接入点的客户端之间生效；不同接入点上的访客会在路由器的 VLAN 40 中互通。
- 未分配 VLAN 的客户端（此处为员工笔记本电脑）仍留在办公 LAN 中。
- 更改条目会断开使用该条目的客户端；它们会使用新设置重新连接。

## 阻止 VLAN 访问办公 LAN {#keep-the-vlans-out-of-the-office-lan}

路由器会在其各个网络之间进行路由，因此 IoT 设备和访客可通过它访问办公 LAN。
在 forward 链中丢弃该流量，并使访客无法访问 IoT 设备：

```ros
/ip/firewall/filter
add chain=forward in-interface=vlan30-iot out-interface=bridge \
    action=drop comment="IoT to office LAN"
add chain=forward in-interface=vlan40-guest out-interface=bridge \
    action=drop comment="guests to office LAN"
add chain=forward in-interface=vlan40-guest out-interface=vlan30-iot \
    action=drop comment="guests to IoT"
```

将这些规则放在 forward 链中任何接受该流量的规则之前。
这些规则不会阻止发往路由器本身的流量，因此客户端仍可从路由器获取地址和 DNS。

## 检查 VLAN {#check-the-vlans}

DHCP 租约显示每个客户端的 VLAN（由其 DHCP Server 确定）：

```ros
/ip/dhcp-server/lease/print \
    proplist=address,mac-address,host-name,server
```

```text
Flags: D - DYNAMIC
Columns: ADDRESS, MAC-ADDRESS, HOST-NAME, SERVER
#   ADDRESS         MAC-ADDRESS        HOST-NAME     SERVER    
0 D 192.168.40.197  02:00:00:00:40:01  guest-tablet  dhcp-guest
1 D 192.168.30.101  02:00:00:00:30:01  iot-sensor    dhcp-iot
```

防火墙规则的计数器显示被丢弃的连接尝试：

```ros
/ip/firewall/filter/print stats where chain=forward
```

```text
Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN    ACTION  BYTES  PACKETS
;;; IoT to office LAN
0 forward  drop      168        3
;;; guests to office LAN
1 forward  drop      168        3
;;; guests to IoT
2 forward  drop      168        3
```

## 撤销或替换密码短语 {#revoke-or-replace-a-passphrase}

当密码短语泄露或一组设备停用时，禁用其条目。接入点会立即断开使用该密码短语的客户端，并且不允许它们再次使用该密码短语连接。其他密码短语继续有效：

```ros
/interface/wifi/security/multi-passphrase
disable [find comment=guest]
```

CAPsMAN 路由器的日志显示已断开连接的客户端：

```ros
/log/print where message~"multi-passphrase changed"
```

```text
 2026-11-27 06:38:48 wireless,info 02:00:00:00:40:01@ap-meeting-5g(Office) disconnected, multi-passphrase changed, signal strength -34, channel 5700/ax/eeCe/D
```

要为访客设置新密码短语，请在同一项上设置该密码短语并重新启用该项：

```ros
/interface/wifi/security/multi-passphrase
set [find comment=guest] passphrase="change-this-new-guest-passphrase" \
    expires="2027-01-31 18:00:00" disabled=no
```

密码短语、10000 个密码短语的限制以及访问列表中密码短语组的使用，详见 [multi-passphrase CLI 参考](/docs/cli-reference/interface/wifi/security/multi-passphrase)。
