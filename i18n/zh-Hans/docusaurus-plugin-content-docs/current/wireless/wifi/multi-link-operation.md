---
sidebar_key: "wireless/wifi/multi-link-operation"
sidebar_position: 12
title: "多链路操作（MLO）"
description: "RouterOS 中的多链路操作（MLO）：Wi-Fi 7 客户端如何通过一个 MLD 接口同时使用接入点的 2.4、5 和 6 GHz 射频，哪些射频支持该功能，如何使用 /interface/wifi/network 在单个接口和 CAPsMAN 上进行设置，为什么需要 WPA3，以及如何检查客户端的链路。"
tags:
  - 'wifi'
  - 'wifi7'
  - 'mlo'
source: https://manual.mikrotik.com/docs/wireless/wifi/multi-link-operation
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "多链路操作（MLO）"
---

**Package:** `wifi-qcom-be`

借助多链路操作（MLO），Wi-Fi 7 客户端只需连接接入点一次，即可在其多个射频上保持链路，例如 2.4 GHz、5 GHz 和 6 GHz。客户端是逐条使用链路还是同时使用多条链路，取决于客户端。

在 RouterOS 中，一个接入点的各个射频会合并到一个 MLD（多链路设备）接口中。各射频的接口就是该 MLD 接口的链路。Wi-Fi 7 客户端连接到 MLD 接口；不支持 MLO 的客户端则像往常一样连接到其中一个射频。对于桥接、防火墙和注册表而言，MLD 接口就是客户端的接口。

## 哪些射频支持 MLO {#which-radios-support-mlo}

当射频的 `hw-caps` 包含 `mlo` 时，该射频支持 MLO。具有相同 `ml-group` 的射频可以合并到一个 MLD 接口中。在 hAP be³ Media 上，三个射频均支持 MLO，并且位于同一个组中：

```ros
/interface/wifi/radio/print proplist=radio-mac,ml-group,interface \
    where hw-caps~"mlo"
```

```text
Flags: L - LOCAL
Columns: RADIO-MAC, ML-GROUP, INTERFACE
#   RADIO-MAC          ML-GROUP           INTERFACE
0 L D0:EA:11:AE:18:A6  D0:EA:11:AE:18:A6  wifi1    
1 L D0:EA:11:AE:18:A7  D0:EA:11:AE:18:A6  wifi2    
2 L D0:EA:11:AE:18:A8  D0:EA:11:AE:18:A6  wifi3    
```

## 使用网络菜单设置 MLO {#set-up-mlo-with-the-network-menu}

`/interface/wifi/network` 中的网络默认使用 MLO（`mlo=yes`）：RouterOS 会将一个 `ml-group` 中所有匹配射频上的网络接口合并到一个 MLD 接口中。该网络来自 [hAP be³ Media 入门](/docs/wireless/wifi/first-steps-hap-be3-media)：

```ros
/interface/wifi/network
add ssid=Home security.authentication-types=wpa2-psk,wpa3-psk \
    security.passphrase="change-this-wifi-passphrase" \
    datapath.bridge=bridge
/interface/wifi/network/radio
add configuration.country=Latvia channel.skip-dfs-channels=10min-cac
/interface/wifi/radio
provision [find]
```

Wi-Fi 7 客户端连接到 MLD 接口，并使用全部三个频段。注册表会显示频段、链路接口以及客户端在各链路上的 MAC 地址：

```ros
/interface/wifi/registration-table/print detail
```

```text
Flags: A - AUTHORIZED
0  A interface=mld1 ssid="Home" mac-address=12:B9:D2:57:71:58
     dhcp-address=192.168.88.254 dhcp-hostname="iPhone" uptime=9s
     last-activity=0ms signal=-64 auth-type=wpa3-psk-gd mfp=yes
     band=6ghz-be,2ghz-be,5ghz-be mld-interfaces=wifi3,wifi1,wifi2
     mld-link-addresses=BE:52:0E:A6:61:BD,7E:42:DC:9C:B8:9F,AE:01:1F:B7:20:32
```

客户端使用 `wpa3-psk-gd`（Wi-Fi 7 的 WPA3 方法）连接，尽管该网络仅列出 `wpa2-psk` 和 `wpa3-psk`。多链路操作需要 WPA3：在仅使用 `wpa2-psk` 的网络上，RouterOS 仍会创建 MLD 接口，但客户端只会连接到一个射频，而不使用 MLO。

当 `mlo=no` 时，射频接口会将网络作为独立接口运行，Wi-Fi 7 客户端连接到其中一个接口。更改 `mlo` 会断开该网络的客户端连接。此输出中的路由器还具有 first-steps 指南中的 IoT 网络：

```ros
/interface/wifi/network/set [find ssid=Home] mlo=no
/interface/wifi/print
/interface/wifi/registration-table/print detail
```

```text
Flags: M - MASTER; D - DYNAMIC, N - NETWORK; B - BOUND
Columns: NAME, MASTER-INTERFACE, CONFIGURATION.SSID
#     NAME            MASTER-INTERFACE  CONFIGURATION.SSID
0 MDB wifi1                             Home              
1  DB wifi1-virtual1  wifi1             Home-IoT          
2 MDB wifi2                             Home              
3 MDB wifi3                             Home              

Flags: A - AUTHORIZED
0  A interface=wifi3 ssid="Home" mac-address=12:B9:D2:57:71:58
     dhcp-address=192.168.88.254 dhcp-hostname="iPhone" uptime=12s
     last-activity=0ms signal=-47 auth-type=wpa3-psk-gd mfp=yes band=6ghz-be
```

要再次开启 MLO，请在该网络上设置 `mlo=yes`。对于不支持 WPA3 的设备，请在相应网络上保持 MLO 关闭，例如 first-steps 指南中的 IoT 网络（`mlo=no`、`wpa2-psk`）。

## 不使用网络菜单时的 MLD {#mld-without-the-network-menu}

不使用网络菜单时，MLD 接口是带有 `mld-name`（MLD 的唯一名称）的接口，每个射频接口通过 `mld-interface` 加入该接口。hAP be³ Media 的默认配置即采用这种方式：`mld1` 使用 `mld-name=mld-<MAC>`，`wifi1`、`wifi2` 和 `wifi3` 使用 `mld-interface=mld1`，并具有相同的 SSID 和安全设置。客户端的网桥端口是 MLD 接口，而不是射频接口。

## 使用 CAPsMAN 的 MLO {#mlo-with-capsman}

使用 CAPsMAN 时，配置规则中的 `multi-link-mode` 决定 Wi-Fi 7 CAP 的哪些接口成为 MLD 链路：

- `auto` 或 `all`：主接口和从接口。CAPsMAN 为每个配置创建一个 MLD 接口，例如为主 SSID 创建 `mld-cap-wifi1`，为从 SSID 创建 `mld-cap-wifi1-virtual1`。
- `master`：仅主接口。
- `disabled`（默认）：不创建 MLD 接口。

在 CAP 上，`/interface/wifi/cap` 中的 `mld-datapath` 用于将 MLD 接口添加到网桥；CAP 模式将其设置为 `capdp`。MLD 接口保留在 CAP 上：即使配置将 `traffic-processing` 设置为 CAPsMAN，其流量仍在 CAP 上处理。有关示例，请参阅 [WiFi CAPsMAN](/docs/wireless/wifi/capsman)。

## 检查客户端 {#check-a-client}

`/interface/wifi/registration-table/print detail` 为每个客户端显示以下信息：

- `interface`：对于 MLO 客户端，显示 MLD 接口；否则显示射频接口；
- `band`：每条链路一个频段，例如 `6ghz-be,2ghz-be,5ghz-be`；
- `mld-interfaces`：各链路的射频接口；
- `mld-link-addresses`：客户端在各链路上的 MAC 地址；`mac-address` 是客户端在 MLD 上的地址。

`/interface/wifi/registration-table/print stats` 会增加每条链路的计数器（`signal-per-link`、`tx-rate-per-link`、`rx-rate-per-link`、`tx-bytes-per-link` 等），用于显示客户端是否使用某条链路。

## 相关页面 {#related-pages}

- [hAP be³ Media 入门](/docs/wireless/wifi/first-steps-hap-be3-media)
- [WiFi](/docs/wireless/wifi/docs/wireless/wifi)：`/interface/wifi` 的 Network 部分和 MLD 属性。
- [WiFi CAPsMAN](/docs/wireless/wifi/capsman)
