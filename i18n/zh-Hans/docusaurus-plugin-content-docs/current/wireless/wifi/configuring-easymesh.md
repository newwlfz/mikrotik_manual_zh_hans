---
sidebar_key: "wireless/wifi/configuring-easymesh"
sidebar_position: 2
title: "配置 EasyMesh"
description: "在 RouterOS 中配置 Wi-Fi EasyMesh 网络：设置控制器和代理，创建前传和回传配置，通过 WPS 添加代理，并监控 Mesh。"
tags:
  - 'wifi'
  - 'easymesh'
  - 'mesh'
  - 'controller'
  - 'agent'
source: https://manual.mikrotik.com/docs/wireless/wifi/configuring-easymesh
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "配置 EasyMesh"
---

**Package:** `wifi-qcom`, `wifi-qcom-ac`

:::warning

- EasyMesh 可通过 CLI 使用（尚不支持 GUI）。
- 目前仅支持 `wifi-qcom` 和 `wifi-qcom-ac`。
- 通过 Wi-Fi 为代理入网时，请将前传配置为 `wpa2-psk` 或 `wpa2-psk,wpa3-psk`。WPS 入网使用前传配置，而代理的回传凭据通过回传链路传递。WPS 不支持 WPA3-only（SAE）。
- 尚未实现 DPP（Wi-Fi Easy Connect）入网。要使代理入网，请使用 WPS 按钮，或通过以太网连接代理。
:::

EasyMesh 是 Wi-Fi 联盟的一项标准，用于将来自不同厂商的 Wi-Fi AP 和无线扩展器作为单一协调网络进行管理。控制器将前传（客户端 SSID）和回传（代理 SSID）设置分发给受管 AP（代理），这些 AP 通过二层将其前传接口桥接到无线或以太网回传接口，并在转发客户端流量期间保留客户端 MAC 地址。最终结果是在单一控制器下形成一个二层网络。有关所有设置，请参阅 [EasyMesh CLI 参考](/docs/cli-reference/interface/wifi/easymesh)。

[CAPsMAN](/docs/wireless/wifi/capsman) 为 MikroTik 设备提供类似的集中管理，但主要面向通过以太网连接到网络的接入点。它不提供标准化的无线回传和 WPS 入网。EasyMesh 认证允许控制器管理来自不同厂商的经认证代理。互操作性仍取决于设备，因此请在部署前测试控制器和代理的组合。

## 拓扑 {#topology}

EasyMesh 网络包含一个 controller 和一个或多个 agent。controller 和 agent 必须位于同一个二层网络中。agent 通过有线以太网连接或无线回传链路连接到 controller。回传链路（有线和无线）承载 EasyMesh 管理流量以及每个 agent 的客户端流量。

设备承担以下三种 EasyMesh 角色之一：

- `controller` - 管理 EasyMesh 网络。提供前传和回传配置，并协调各 agent。适用于仅承担 controller 职责的设备。
- `agent` - 加入 EasyMesh 网络并从 controller 接收配置。广播已配置的前传网络，并通过无线回传链路或有线以太网连接连接到 controller。适用于其他接入点。
- `controller-and-agent` - 在同一设备上同时承担两种角色。单台 Wi-Fi 设备既可管理 EasyMesh 网络，也可作为 agent 为客户端提供服务。适用于带 Wi-Fi 射频的主路由器或接入点。

只有 controller 管理网络。agent 接收并应用配置（它不管理其他 agent，但可通过回传链路中继 controller 流量）。

在大多数部署中，主路由器使用 `controller-and-agent`，其他接入点使用 `agent`。

这些设备上的射频模块可承担以下角色：

- 前传 AP：广播客户端网络。客户端设备连接到这些 BSS。
- 回传 AP：广播回传网络。代理设备使用该网络连接到控制器。客户端设备不使用该网络。
- 回传站：将代理设备连接到控制器的回传 AP。该站点仅用于无线回传。

同一射频模块可同时提供前传和回传 BSS。前传接口保持专用于客户端，并桥接到回传网络。

控制器和代理使用 IEEE 1905.1 标准（EtherType `0x893A`）交换 EasyMesh 控制消息。该标准通过二层回传承载 Wi-Fi 联盟的 Multi-AP Control Message Data Units（CMDU）和 TLV。WPS 入网使用 802.11/EAP-WSC。

## 控制器配置 {#controller-configuration}

### 设置无线管理器 {#set-the-radio-manager}

在 EasyMesh 应控制的每个无线接口上设置 EasyMesh 管理器：

```ros
/interface/wifi
set [find default-name=wifi1] configuration.manager=easymesh
set [find default-name=wifi2] configuration.manager=easymesh
```

根据您的设备调整接口名称。

### 创建 Wi-Fi 配置 {#create-the-wi-fi-configurations}

为客户端创建前传配置，并为无线代理创建回传配置：

```ros
/interface/wifi/configuration
add name=em_fh ssid=em_fh security.authentication-types=wpa2-psk security.passphrase=fronthaul-password
add name=em_bh ssid=em_bh security.authentication-types=wpa2-psk security.passphrase=backhaul-password
```

- `em_fh` 是客户端网络，由代理为客户端设备广播。
- `em_bh` 是回传网络，由代理广播，供其他代理连接。使用与客户端网络不同的 SSID 和密码。

### Enable the controller

```ros
/interface/wifi/easymesh
set enabled=yes role=controller-and-agent bridge=bridge bhaul-configuration=em_bh fhaul-configurations=em_fh dpp-onboarding=no
```

`role=controller-and-agent` 使设备管理网络并提供 Wi-Fi。如果设备仅管理网络，请使用 `role=controller`。
`bridge=bridge` 是连接控制器与代理的网桥。使用现有 LAN 网桥。
`bhaul-configuration=em_bh` 选择回传配置。
`fhaul-configurations=em_fh` 选择客户端网络。添加更多配置名称以广播更多网络。

回传 SSID 和安全设置来自 `em_bh` 配置。无线代理在接入过程中接收这些凭据。

## 代理配置 {#agent-configuration}

### 准备接入点 {#prepare-the-access-point}

将代理配置为桥接接入点。在每个射频上设置 EasyMesh 管理器：

```ros
/interface/wifi
set [find default-name=wifi1] configuration.manager=easymesh
set [find default-name=wifi2] configuration.manager=easymesh
```

按照[配置独立接入点](/docs/wireless/wifi/configuring-standalone-access-point)中所述，配置网桥和管理 IP 地址。网桥必须包含用于有线回传的以太网端口。

### Enable the agent

```ros
/interface/wifi/easymesh
set enabled=yes role=agent bridge=bridge dpp-onboarding=no
```

EasyMesh 会将其 Wi-Fi 接口添加到 `bridge` 设置指定的网桥中。不要在代理上设置 `bhaul-configuration` 或 `fhaul-configurations`。控制器会在入网过程中提供这些配置。

## Onboarding

### 有线回传 {#wired-backhaul}

将 agent 的以太网端口连接到控制器的 LAN。无需使用 WPS。当 agent 位于同一 Layer 2 网络时，控制器会自动发现它并应用配置。

### 无线回传 {#wireless-backhaul}

当 agent 没有到控制器的以太网连接时，使用无线回传。控制器通过其 `bhaul-configuration` 提供回传网络。回传 AP 会广播该网络，agent 的回传 station 使用入网过程中收到的凭据连接到它。

按下 WPS 按钮将 agent 入网：

```ros
/interface/wifi/easymesh/wps-push-button
```

先在控制器上运行该命令，再在代理上运行。代理会连接到控制器的回传网络，并接收回传和 fronthaul 配置。

完成入网后，`agent-state` 会变为 `wifi-backhaul-connected`：

```ros
[admin@hAP] > /interface/wifi/easymesh/print
                     enabled: yes
                        role: agent
                      bridge: bridge
                  bhaul-ssid: em_bh
            bhaul-passphrase: backhaul-password
  bhaul-authentication-types: wpa2-psk
            bhaul-encryption: ccmp
                              gcmp
              dpp-onboarding: no
                 agent-state: wifi-backhaul-connected
```

:::tip
入网期间，请将代理放置在控制器附近。回传链路建立后，再将其移到最终位置。
:::

## 验证设置 {#verify-the-setup}

运行以下命令查看 EasyMesh 状态：

```ros
/interface/wifi/easymesh/print
/interface/wifi/easymesh/topology/print
/interface/wifi/easymesh/bss/print
/interface/wifi/easymesh/sta/print
```

- `print` 显示全局 EasyMesh 设置、代理状态，以及包含控制器、代理、射频和 BSS 的拓扑树。
- `topology/print` 按 AL MAC 地址列出已连接的代理。
- `bss/print` 列出所有 BSS 及其前传/回传角色、信道、利用率和客户端数量。
- `sta/print` 列出已连接的客户端和回传站点。

:::info
AL MAC 是 IEEE 1905.1 抽象层 MAC 地址。EasyMesh 将其用作控制消息和拓扑中的设备标识，与承载流量的接口无关。
:::

`print` 的输出显示全局设置、代理状态和拓扑树：

```ros
[admin@cAP] > /interface/wifi/easymesh/print
               enabled: yes
                  role: controller-and-agent
                bridge: bridge
   bhaul-configuration: em_bh
  fhaul-configurations: em_fh
        dpp-onboarding: no
           agent-state: wired-backhaul-connected
               network: CONTROLLER: AL-MAC: 48:XX:XX:XX:XX:74
                            ETHERNET: mac: 48:XX:XX:XX:XX:74
                                AGENT: AL-MAC: D0:XX:XX:XX:XX:D3 via mac: D0:XX:XX:XX:XX:D3
                                    ETHERNET: mac: D0:XX:XX:XX:XX:D3
                                    ETHERNET: mac: D0:XX:XX:XX:XX:D4
                                    ETHERNET: mac: D0:XX:XX:XX:XX:D5
                                    ETHERNET: mac: D0:XX:XX:XX:XX:D6
                                    ETHERNET: mac: D0:XX:XX:XX:XX:D7
                                    RADIO: mac: D0:XX:XX:XX:XX:D9
                                        bVAP[0]: bssid: D0:XX:XX:XX:XX:D9, ssid: em_bh, bw: 160 MHz, ccfi1: 50
                                        fVAP[1]: bssid: D2:XX:XX:XX:XX:DA, ssid: em_fh, bw: 160 MHz, ccfi1: 50
                                    RADIO: mac: D0:XX:XX:XX:XX:D8
                                        bVAP[0]: bssid: D2:XX:XX:XX:XX:D8, ssid: em_bh, bw: 40 MHz, ccfi1: 11
                                        fVAP[1]: bssid: D2:XX:XX:XX:XX:D9, ssid: em_fh, bw: 40 MHz, ccfi1: 11
                            ETHERNET: mac: 48:XX:XX:XX:XX:75
                            RADIO: mac: 48:XX:XX:XX:XX:77
                                bVAP[0]: bssid: 48:XX:XX:XX:XX:77, ssid: em_bh, bw: 40 MHz, ccfi1: 5
                                fVAP[1]: bssid: 4A:XX:XX:XX:XX:77, ssid: em_fh, bw: 40 MHz, ccfi1: 5
                            RADIO: mac: 48:XX:XX:XX:XX:76
                                bVAP[0]: bssid: 48:XX:XX:XX:XX:76, ssid: em_bh, bw: 80 MHz, ccfi1: 58
                                fVAP[1]: bssid: 4A:XX:XX:XX:XX:76, ssid: em_fh, bw: 80 MHz, ccfi1: 58
```

拓扑表列出已连接的代理：

```ros
[admin@cAP] > /interface/wifi/easymesh/topology/print
Columns: ALMAC
#  ALMAC
0  D0:XX:XX:XX:XX:D3
```

BSS 表列出控制器和代理上的前传与回传 BSS：

```ros
[admin@cAP] > /interface/wifi/easymesh/bss/print
Flags: A - ACTIVE
Columns: ALMAC, RADIO-MAC, BSSID, SSID, FRONTHAUL, BACKHAUL, UTILIZATION, BRANCH-UTILIZATION, STA-COUNT, OPCLASS, PRIMARY-CHAN, IEEE-CHAN
#   ALMAC              RADIO-MAC          BSSID              SSID   FRONTHAUL  BACKHAUL  UTI  BRA  S  OPCLASS  PRI  IEEE-CHAN
0 A 48:XX:XX:XX:XX:74  48:XX:XX:XX:XX:76  48:XX:XX:XX:XX:76  em_bh  no         yes       0%   0%   0  128      136  138
1 A 48:XX:XX:XX:XX:74  48:XX:XX:XX:XX:77  48:XX:XX:XX:XX:77  em_bh  no         yes       33%  33%  1  84       5    5
2 A 48:XX:XX:XX:XX:74  48:XX:XX:XX:XX:76  4A:XX:XX:XX:XX:76  em_fh  yes        no        0%   0%   1  128      136  138
3 A 48:XX:XX:XX:XX:74  48:XX:XX:XX:XX:77  4A:XX:XX:XX:XX:77  em_fh  yes        no        33%  33%  0  84       5    5
4 A D0:XX:XX:XX:XX:D3  D0:XX:XX:XX:XX:D9  D0:XX:XX:XX:XX:D9  em_bh  no         yes       0%   33%  0  129      64   50
5 A D0:XX:XX:XX:XX:D3  D0:XX:XX:XX:XX:D8  D2:XX:XX:XX:XX:D8  em_bh  no         yes       0%   33%  0  84       5    5
6 A D0:XX:XX:XX:XX:D3  D0:XX:XX:XX:XX:D8  D2:XX:XX:XX:XX:D9  em_fh  yes        no        0%   33%  0  84       5    5
7 A D0:XX:XX:XX:XX:D3  D0:XX:XX:XX:XX:D9  D2:XX:XX:XX:XX:DA  em_fh  yes        no        0%   33%  0  129      64   50
```

STA 表列出已连接的客户端和回传站点：

```ros
[admin@cAP] > /interface/wifi/easymesh/sta/print
Columns: BSSID, SSID, ALMAC, MAC-ADDRESS, UPTIME, LAST-ACTIVITY, SIGNAL, BACKHAUL
#  BSSID              SSID   ALMAC              MAC-ADDRESS        UPTIME  LAST-ACTIVITY  SIGNAL  BACKHAUL
0  4A:XX:XX:XX:XX:76  em_fh  48:XX:XX:XX:XX:74  3C:XX:XX:XX:XX:AD  6s      1s510ms        -32     no
1  48:XX:XX:XX:XX:77  em_bh  48:XX:XX:XX:XX:74  D0:XX:XX:XX:XX:D8  16s     1s820ms        -22     yes
```

## 故障排除 {#troubleshooting}

- 如果代理未出现在 `topology` 中，请检查两台设备是否位于同一 Layer 2 网络、代理的网桥是否包含正确的端口，以及是否已设置 `enabled=yes`、`role=agent` 和 `configuration.manager=easymesh`。
- 如果无线回传未能建立，请在两台设备上再次运行 WPS 按钮命令。先从控制器开始。
- 如果客户端无法发现网络，请检查控制器是否具有正确的 `fhaul-configurations` 值，以及代理是否已完成入网。
- 一个射频只能使用一个管理器。请勿在同一接口上同时使用 EasyMesh 和 CAPsMAN。

## 备注 {#notes}

:::note

- 每个 EasyMesh 网络使用一个控制器。
- 所有控制器和代理必须位于同一个二层网络中。
- 跨厂商互操作需要经过认证的 EasyMesh 设备。部署前请测试具体的控制器与代理组合。
:::
