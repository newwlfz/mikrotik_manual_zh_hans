---
sidebar_key: "wireless/abgn/wireless-interface"
sidebar_position: 7
title: "wireless-interface"
description: 'How the RouterOS wireless package works: access point and station modes, security profiles with WPA2 and EAP, access and connect lists, virtual access points, WDS, scan, WPS, repeater setup, VLAN tagging and the related tools, with a quick access point example and links to the CLI reference for every setting.'
tags:
  - 'wireless'
  - 'arp'
  - 'channel-width'
source: https://manual.mikrotik.com/docs/wireless/abgn/wireless-interface
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:11:40.428Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

# 无线接口 {#wireless-interface}

---

## 概述 {#overview}

**软件包：** `wireless`

`/interface/wireless` 菜单用于配置运行 `wireless` 软件包设备的射频模块：802.11a/b/g/n 设备，以及使用此软件包而非 `wifi-qcom-ac` 的 802.11ac 设备。除 802.11 接入点和站点外，它还提供使用预共享密钥或 EAP 的 WPA 和 WPA2、WEP、无线分布式系统（WDS）、动态频率选择（DFS）、虚拟接入点，以及 MikroTik 协议 Nstreme 和 [Nv2](/docs/wireless/abgn/nv2)。

无线接口可用作接入点（模式 `ap-bridge`、`bridge` 和 `wds-slave`）或站点。各站点模式在链路上承载第 2 层地址的方式有所不同。[无线站点模式](/docs/wireless/user-guides/wireless-station-modes) 说明了桥接链路应使用哪种模式。

本页中这些菜单的每项设置均在 CLI 参考中说明：[`/interface/wireless`](/docs/wireless/abgn/docs/cli-reference/interface/wireless)、[`security-profiles`](/docs/cli-reference/interface/wireless/security-profiles)、[`access-list`](/docs/cli-reference/interface/wireless/access-list)、[`connect-list`](/docs/cli-reference/interface/wireless/connect-list) 和 [`registration-table`](/docs/cli-reference/interface/wireless/registration-table)。本页说明它们如何协同工作。

### 设置接入点 {#set-up-an-access-point}

安全配置文件包含加密和认证设置，接口通过名称引用该配置文件。此示例将双频路由器的 5 GHz 射频设为 WPA2 接入点。更改口令，并将 `country` 设置为设备使用所在的国家：

```ros
/interface/wireless/security-profiles
add name=home mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=change-this-passphrase
/interface/wireless
set wlan2 mode=ap-bridge ssid=Home band=5ghz-a/n/ac \
    channel-width=20/40/80mhz-XXXX frequency=auto \
    skip-dfs-channels=all country=latvia security-profile=home \
    disabled=no
```

`default` 安全配置文件不使用加密，因此请始终在接入点上设置 `security-profile`。在某些板卡上，WPS 服务器默认启用（`wps-mode=push-button`）；如果不使用 WPS，请设置 `wps-mode=disabled`。

为使客户端能够访问 LAN，`wlan2` 必须是 LAN 网桥的端口（`/interface/bridge/port`）。检查接入点是否正在运行，以及客户端是否已连接：

```ros
/interface/wireless/monitor wlan2 once
```

```text
                 status: running-ap
                channel: 5180/20-Ceee/ac/P(17dBm)
      wireless-protocol: 802.11
            noise-floor: -107dBm
         overall-tx-ccq: 39%
     registered-clients: 1
  authenticated-clients: 1
       current-distance: 1
            wmm-enabled: yes
    notify-external-fdb: no
```

```ros
/interface/wireless/registration-table/print
```

```text
Columns: INTERFACE, MAC-ADDRESS, AP, SIGNAL-STRENGTH, TX-RATE, UPTIME
#  INTERFACE  MAC-ADDRESS        AP  SIGNAL-STRENGTH  TX-RATE  UPTIME
0  wlan2      02:00:00:00:30:01  no  -53dBm@6Mbps     6Mbps    26s
```

## 通用接口属性 {#general-interface-properties}

**Sub-menu:** `/interface/wireless`

接口设置及其默认值和取值范围，请参阅 [`/interface/wireless` CLI 参考](/docs/wireless/abgn/docs/cli-reference/interface/wireless)。`/interface/wireless/print advanced` 会显示某个接口的全部设置。下文各节介绍需配合使用的设置。

`reset-configuration` 会将接口的所有无线设置恢复为默认值，并禁用该接口。不要在用于访问路由器的无线接口上运行该命令：

```ros
/interface/wireless/reset-configuration wlan1
```

### 重置物理接口 MAC 地址 {#reset-physical-interface-mac-address}

`reset-mac-address` 命令将物理接口的 MAC 地址恢复为默认值：

```ros
/interface/wireless/reset-mac-address wlan1
```

### 发射功率的表示 {#transmit-power-representation}

802.11n 无线芯片组表示每链的功率。802.11ac 无线芯片组表示总功率。`tx-power` 设置遵循相同的规则。

| 无线芯片组 | 启用的链数 | 每条链的功率 | 总功率 |
| :-- | --: | :-- | :-- |
| 802.11n | 1 | 等于所选的 Tx Power | 等于所选的 Tx Power |
| 802.11n | 2 | 等于所选的 Tx Power | +3dBm |
| 802.11n | 3 | 等于所选的 Tx Power | +5dBm |
| 802.11ac | 1 | 等于所选的 Tx Power | 等于所选的 Tx Power |
| 802.11ac | 2 | -3dBm | 等于所选的 Tx Power |
| 802.11ac | 3 | -5dBm | 等于所选的 Tx Power |
| 802.11ac | 4 | -6dBm | 等于所选的 Tx Power |

### 基本速率和 MCS 速率表 {#basic-and-mcs-rate-table}

默认基本速率和支持速率，具体取决于所选频段：

| band | basic rates | basic-HT-mcs | basic-VHT-mcs | VHT-mcs | HT-mcs | supported rates |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| 2.4ghz-b | 1 | - | - | - | - | 1-11 |
| 2.4ghz-onlyg | 6 | - | - | - | - | 1-11,6-54 |
| 2.4ghz-onlyn | 6 | 0-7 | - | - | 0-23 | 1-11,6-54 |
| 2.4ghz-b/g | 1-11 | - | - | - | - | 1-11,6-54 |
| 2.4ghz-b/g/n | 1-11 | none | - | - | 0-23 | 1-11,6-54 |
| 2.4ghz-g/n | 6 | none | - | - | 0-23 | 6-54 |
| 2.4ghz-g-turbo | 6 | - | - | - | - | 6-54 |
| 5ghz-a | 6 | - | - | - | - | 6-54 |
| 5ghz-a/n | 6 | none | - | - | 0-23 | 6-54 |
| 5ghz-onlyn | 6 | 0-7 | - | - | 0-23 | 6-54 |
| 5ghz-a/n/ac | 6 | none | none | 0-9 | 0-23 | 6-54 |
| 5ghz-onlyac | 6 | none | 0-7 | 0-9 | 0-23 | 6-54 |

当 `rate-set=configured` 时使用的设置：

| band | used settings |
| :-- | :-- |
| 2.4ghz-b | basic-b, supported-b |
| 2.4ghz-b/g, 2.4ghz-onlyg | basic-b, supported-b, basic-a/g, supported-a/g |
| 2.4ghz-onlyn, 2.4ghz-b/g/n | basic-b, supported-b, basic-a/g, supported-a/g, ht-basic-mcs, ht-supported-mcs |
| 2.4ghz-g/n | basic-a/g,supported-a/g,ht-basic-mcs,ht-supported-mcs |
| 5ghz-a | basic-a/g,supported-a/g |
| 5ghz-a/n, 5ghz-onlyn | basic-a/g,supported-a/g,ht-basic-mcs,ht-supported-mcs |
| 5ghz-a/n/ac, 5ghz-onlyac | basic-a/g,supported-a/g,ht-basic-mcs,ht-supported-mcs,vht-basic-mcs,vht-supported-mcs |

与 `rate-set` 无关的设置：

1. 允许的 MCS 取决于链数：
   - 1 条链：0-7
   - 2 条链：0-15
   - 3 条链：0-23
2. 如果未使用标准信道宽度（20 MHz），则 2.4 GHz 频段（2.4ghz-b 除外）不使用 b 速率（1-11）。

### 帧保护支持（RTS/CTS） {#frame-protection-support-rtscts}

802.11 标准提供了通过 RTS/CTS 协议保护传输免受其他设备传输干扰的手段。帧保护有助于解决“隐藏节点”问题。保护类型有以下几种：

- 基于 RTS/CTS 的保护 - 想要发送帧的设备首先发送 RequestToSend 帧，并等待预期目的地返回 ClearToSend 帧。通过“看到” RTS 或 CTS 帧，符合 802.11 标准的设备会知道有设备即将传输，因此不会自行开始传输。
- 基于“CTS to self”的保护 - 想要发送帧的设备会向“自身”发送 CTS 帧。与 RTS/CTS 协议一样，每台收到该帧且符合 802.11 标准的设备都知道不要传输。“CTS to self”保护的开销更小，但仅对收到该 CTS 帧的设备提供保护。如果存在两个“隐藏”站点，“CTS to self”无法帮助它们，因为它们不会收到另一站点发送的 CTS。在这种情况下，站点必须使用 RTS/CTS，这样另一站点在看到 AP 发送的 CTS 时就知道不要传输。

无线接口的 `hw-protection-mode` 设置用于控制保护模式：`none` 表示不启用保护（默认），`rts-cts` 表示基于 RTS/CTS 的保护，`cts-to-self` 表示基于“CTS to self”的保护。

`hw-protection-threshold` 设置用于控制启用保护时的帧大小。

例如，要在 AP 上对所有帧（无论大小）启用基于“CTS to self”的帧保护：

```ros
/interface/wireless/set wlan1 hw-protection-mode=cts-to-self \
    hw-protection-threshold=0
```

在客户端上启用基于 RTS/CTS 的保护：

```ros
/interface/wireless/set wlan1 hw-protection-mode=rts-cts \
    hw-protection-threshold=0
```

### Nv2

Nv2 是一种基于 TDMA（时分多址）的 MikroTik 无线协议。其说明位于 [Nv2](/docs/wireless/abgn/nv2) 页面。

TDMA 是共享介质网络的一种信道接入方法。它通过将信号划分为不同的时隙，使多个用户能够共享同一频率信道。各用户依次快速连续发送，每个用户使用自己的时隙。这使多个站点能够共享同一传输介质（例如射频信道），而每个站点仅使用其容量的一部分。

Nv2 的主要优势如下：

- 速度提升。
- 点对多点网络中支持更多客户端连接。
- 延迟更低。
- 无距离限制。
- 远距离无性能损耗。

Nv2 协议的限制为 511 个客户端。

:::warning
Nv2 不支持虚拟接入点。主接口上设置 `wireless-protocol=nv2` 时，其虚拟接口会保持禁用状态，并带有注释 `virtual interfaces not supported in nv2`。
:::

#### Nv2 troubleshooting

使用 `tdma-period-size` 提高远距离链路的吞吐量。在每个“周期”中，接入点会预留一部分时间不用于数据传输（等于*往返时间*，即帧发送到客户端并收到返回帧所需的时间）。这可确保客户端在发送自己的帧之前收到接入点的最后一帧。距离越长，周期中未使用的时间部分越长。

例如，接入点与客户端之间的距离为 30 km。帧单向传输需要 100 µs，因此往返时间约为 200 µs。默认的 `tdma-period-size` 为 2 ms，这意味着有 10% 的时间未被使用。使用 `tdma-period-size=4` 时，只有 5% 的时间未被使用。对于 60 km 的链路，往返时间为 400 µs：使用默认的 2 ms 周期时有 20% 的时间未被使用，使用 4 ms 时为 10%。增大 `tdma-period-size` 会增加链路上的延迟。

## 访问列表 {#access-list}

**Sub-menu:** `/interface/wireless/access-list`

接入列表由接入点使用，用于限制其他设备发起的允许连接，并控制连接参数。

访问列表规则会逐条处理，直到找到匹配的规则。然后执行匹配规则中的操作。如果操作指定应接受该客户端，则接受该客户端，并可能使用访问列表规则中指定的参数覆盖其默认连接参数。

规则根据以下条件匹配客户端：

- 客户端的 MAC 地址。
- 客户端连接的接口。
- 一天中的时间和星期几。
- 客户端信号必须处于的范围，以及信号可超出该范围的时长。

规则设置连接参数：

- `authentication=no` 拒绝客户端。
- 发往客户端的速率限制（`ap-tx-limit`）和来自客户端的速率限制（`client-tx-limit`，仅适用于 RouterOS 客户端）。
- 当安全配置文件使用 PSK 认证类型时，此客户端的私有预共享密钥。
- 客户端流量的 VLAN（`vlan-mode`、`vlan-id`）。

Operation:

- 访问列表规则会按顺序依次检查。
- 已禁用的规则始终会被忽略。
- 仅应用第一条匹配的规则。
- 如果远程连接没有匹配的规则，则使用无线接口配置中的默认值。
- 如果某个远程设备被规则匹配，并且该规则包含 `authentication=no`，则来自该远程设备的连接会被拒绝。
- 访问列表发生变更时，接入点会断开其已连接的客户端，并记录日志消息 `disconnected, access-list changed`。客户端再次连接时应用新规则。

:::warning
如果连接到 AP 的客户端在访问列表中没有条目（调试日志显示 `not in local ACL, by default accept`），则在该客户端的整个连接期间都会忽略访问列表，直到访问列表发生变更。
:::

例如，如果客户端连接时的信号为 -41 且存在以下规则：

```ros
/interface/wireless/access-list
add authentication=yes forwarding=yes interface=wlan2 \
    signal-range=-55..0
```

此时，该连接会匹配到该规则，但如果信号降至 -55 以下，客户端不会被断开。

如果在无线接口上设置了 `default-authentication=yes`，即使没有匹配的访问列表条目，客户端也可以加入。要根据信号级别进行处理，请确保客户端匹配其中一条规则，例如：

```ros
/interface/wireless/access-list
add interface=wlan2 signal-range=-55..0
add authentication=no forwarding=no interface=wlan2 \
    signal-range=-120..-56
```

此后，如果信号降至 -56，客户端将断开连接。

### 仅允许列表中的设备 {#allow-only-listed-devices}

未匹配任何访问列表规则的客户端将使用接口的 `default-authentication` 设置进行连接，该设置默认为 `yes`。要仅允许列表中的设备连接，请为每台设备添加一条规则，并在列表末尾添加一条 `authentication=no` 规则。除非规则设置了 `authentication=no`，否则该规则会接受客户端。

在添加 reject 规则之前，请在设备连接期间从注册表中获取每台设备的 MAC 地址。请通过有线连接进行更改，或先将用于操作的设备加入列表。

```ros
/interface/wireless/access-list
add mac-address=02:00:00:00:30:01 comment=laptop
add authentication=no forwarding=no comment="reject other clients"
```

列表发生变化时，已连接的客户端会断开并重新连接，因此新规则会立即应用于它们。

`add` 会将新规则放在列表末尾，即 reject 规则之后。要让另一台设备稍后连接，请将其规则放在 reject 规则之前：

```ros
/interface/wireless/access-list
add mac-address=02:00:00:00:20:01 comment=phone \
    place-before=[find comment="reject other clients"]
```

这些规则没有 `interface` 设置，因此会应用于路由器的所有无线接口，包括虚拟 AP。`forwarding=no` 还会阻止同一接口客户端之间的流量。手机通常会为每个网络使用随机 MAC 地址：请在手机上针对此网络关闭此功能，否则该规则将无法匹配。MAC 地址列表不能替代加密。

查看哪些设备已连接。每个客户端会显示接受它的规则的注释；列表中的设备如果当前未连接，则不会显示：

```ros
/interface/wireless/registration-table/print
```

```text
Columns: INTERFACE, MAC-ADDRESS, AP, SIGNAL-STRENGTH, TX-RATE, UPTIME
#  INTERFACE  MAC-ADDRESS        AP  SIGNAL-STRENGTH  TX-RATE  UPTIME
;;; laptop
0  wlan2      02:00:00:00:30:01  no  -52dBm@6Mbps     6Mbps    14s
```

规则设置及其默认值请参阅 [`access-list` CLI 参考](/docs/cli-reference/interface/wireless/access-list)。

## Align

**Sub-menu:** `/interface/wireless/align`

align 工具用于对准两台都运行该工具的设备的天线。一台设备发送帧，另一台上的 `monitor` 命令显示接收信号；`test-audio` 测试蜂鸣器。设置位于 [`align` CLI 参考](/docs/cli-reference/interface/wireless/align) 中。

## 连接列表 {#connect-list}

**Sub-menu:** `/interface/wireless/connect-list`

连接列表为与远程接入点的连接分配优先级和安全设置，并限制允许的连接。它是一个有序的规则列表。每条规则应用于一个无线接口，该接口在其 `interface` 属性中设置，这一点与可应用于所有接口的访问列表规则不同。规则可以匹配远程接入点的 MAC 地址、SSID、信号强度和其他参数。规则设置位于 [`connect-list` CLI 参考](/docs/cli-reference/interface/wireless/connect-list) 中。

Operation:

- 连接列表规则始终按顺序检查，从第一条开始。
- 禁用的规则始终被忽略。
- 仅应用第一条匹配的规则。
- 如果无线接口配置中设置了 SSID 或确切的无线协议，则接口配置未涵盖的连接列表 SSID 或无线协议将被忽略。
- 如果连接列表中没有与远程接入点匹配的规则，则使用无线接口配置中的默认值。
- 如果接入点与 `connect=no` 的规则匹配，则 station 不尝试连接此接入点。调试日志显示 `not allowed by connect-list`。
- 如果接入点与 `connect=yes` 的规则匹配，则 station 尝试连接此接入点。
  - 在 station 模式下，如果多个远程接入点与 `connect=yes` 的规则匹配，则 station 尝试连接列表中更靠前的规则所匹配的接入点。
  - 如果没有远程接入点与 `connect=yes` 的规则匹配，则由接口的 `default-authentication` 属性决定 station 是否连接到任何接入点。当 `default-authentication=yes` 时，station 选择信号最佳且安全设置兼容的接入点。当 `default-authentication=no` 时，它不连接，调试日志显示 `no network that satisfies connect-list, by default do not connect`。
- 在接入点模式下，在建立与远程设备的 WDS 链路之前检查连接列表。如果接入点与任何规则都不匹配，则由 `default-authentication` 决定是否建立 WDS 链路。

### 用法 {#usage}

示例使用名为 `station-wlan` 的 station 接口。

#### 仅将 station 连接限制到特定接入点 {#restrict-station-connections-only-to-specific-access-points}

- 将接口的 `default-authentication` 属性设置为 `no`：

```ros
/interface/wireless/set station-wlan default-authentication=no
```

- 创建与允许的接入点匹配的规则。这些规则具有 `connect=yes`，且 `interface` 为站接口：

```ros
/interface/wireless/connect-list
add interface=station-wlan connect=yes mac-address=02:00:00:00:30:01
add interface=station-wlan connect=yes mac-address=02:00:00:00:30:02
```

#### 禁止连接到特定访问点 {#disallow-connections-to-specific-access-points}

- 将接口的 `default-authentication` 属性设置为 `yes`：

```ros
/interface/wireless/set station-wlan default-authentication=yes
```

- 创建 `connect=no` 的规则，匹配站点不得连接的接入点，并将 `interface` 设置为站点接口：

```ros
/interface/wireless/connect-list
add interface=station-wlan connect=no mac-address=02:00:00:00:30:03
```

#### 选择首选接入点 {#select-preferred-access-points}

- 创建匹配首选接入点的规则。这些规则具有 `connect=yes`，且 `interface` 为 station 接口。
- 按优先级顺序，将匹配首选接入点的规则放在连接列表中的较高位置。

#### 限制 WDS 链路建立 {#restrict-wds-link-establishment}

- 将匹配允许接入点的规则放在顶部。
- 在连接列表末尾添加一条使用 `connect=no` 且匹配所有接入点的规则。

## Info

**Sub-menu:** `/interface/wireless/info`

此菜单中的命令显示射频和监管设置所允许的内容：

- `hw-info` - 射频支持的频率范围、频段和链。
- `allowed-channels` - 接口在当前频段、国家/地区和 `frequency-mode` 下可使用的信道，以及每个信道的最大发射功率。
- `scan-list` - 接口扫描列表中的信道。
- `country-info` - 对于国家名称：各频段、频率范围以及每个范围的最大发射功率。

```ros
/interface/wireless/info/hw-info wlan2
```

```text
      ranges: 4920-5925/5/a,an20,an40,ac20,ac40,ac80
   tx-chains: 0
              1
   rx-chains: 0
              1
  extra-info: pciinfo:0x0, cid:1, gain:6
```

有关这些命令，请参阅 [`info` CLI 参考](/docs/cli-reference/interface/wireless/info)。

## 手动发射功率表 {#manual-tx-power-table}

**Sub-menu:** `/interface/wireless/manual-tx-power-table`

该表为每个无线接口保存一个条目，并为每个数据速率保存一个发射功率。接口通过 `tx-power-mode=manual-table` 使用该表。请参阅 [`manual-tx-power-table` CLI 参考](/docs/cli-reference/interface/wireless/manual-tx-power-table)。

## 无线硬件表 {#wireless-hardware-table}

:::danger
必须遵守所在国家/地区的监管域要求。如果允许使用其他频率，天线增益和发射功率可能会因主板和频率而异。设备仅针对监管频率进行校准。使用非标准频率风险自负。该列表仅列出无线芯片接受的频率。由于产品内置天线、设备设计、滤波器和其他因素，这些频率可能并不总是能正常工作。
:::
产品页面会间接显示支持的信道宽度。检查**链数量**和**最大数据速率**，然后在调制与编码方案（MCS）表中查找，例如 [https://mcsindex.com/](https://mcsindex.com/)。

例如，hAP ac 有 3 条链，最大数据速率为 1300。在 MCS 表中，该数据速率下 3 个空间流（链）的条目显示支持的最大信道宽度为 80 MHz。

`/interface/wireless/info/hw-info` 显示射频模块接受的频率范围和频段。

**集成无线接口频率表：**

| Board name | Wireless interfaces | Frequency range [MHz] | Supported channel widths [MHz] |
| :-- | --: | :-- | :-- |
| 2011UAS-2HnD | 1 | 2312-2732 | 20,40 |
| 751G-2HnD | 1 | 2200-2700 | 20,40 and advanced channel support |
| 751U-2HnD | 1 | 2200-2700 | 20,40 and advanced channel support |
| 911-2Hn | 1 | 2312-2732 | 20,40 |
| 911-5HacD | 1 | 4920-6100 | 20,40,80 |
| 911-5Hn | 1 | 4920-6100 | 5,10,20,40 |
| 911-5HnD | 1 | 4920-6100 | 20,40 |
| 911G-2HPnD | 1 | 2312-2732 | 20,40 |
| 911G-5HPacDr2 /-NB /-QRT | 1 | 4920-6100 | 5,10,20,40,80 |
| 911G-5HPnD /-QRT | 1 | 4920-6100 | 5,10,20,40 |
| 912UAG-2HPnD /-OUT | 1 | 2312-2732 | 20,40 |
| 912UAG-5HPnD /-OUT | 1 | 4920-6100 | 5,10,20,40 |
| 912UAG-6HPnD /-OUT | 1 | 5500-6500 | 20,40 |
| 921GS-5HPacD-15S /-19S | 1 | 4920-6100 | 5<sup>1</sup>,10<sup>1</sup>,20,40,80 |
| 22UGS-5HPacD2HnD | 2 | 4920-5925,2412-2482 | 20,40,80 and 20,40 |
| 921UAGS-5SHPacD-NM | 1 | 4920-6100 | 20,40,80 |
| 921UAGS-5SHPacT-NM | 1 | 4920-6100 | 20,40,80 |
| 922UAGS-5HPacD /-NM | 1 | 4920-6100 | 20,40,80 |
| 922UAGS-5HPacT /-NM | 1 | 4920-6100 | 20,40,80 |
| 941-2nD /-TC | 1 | 2312-2732 | 20,40 |
| 951G-2HnD | 1 | 2312-2732 | 20,40 |
| 951Ui-2HnD | 1 | 2312-2732 | 20,40 |
| 951Ui-2nD | 1 | 2312-2732 | 20,40 |
| 952Ui-5ac2nD /-TC | 2 | 2312-2732,4920-6100 | 20,40 and 20,40,80 |
| 953GS-5HnT /-RP | 1 | 4920-6100 | 5,10,20,40 |
| 962UiGS-5HacT2HnT | 2 | 2312-2732,4920-6100 | 20,40 and 20,40,80 |
| cAP2n | 1 | 2312-2732 | 20,40 |
| cAP2nD | 1 | 2312-2732 | 20,40 |
| cAPL-2nD | 1 | 2312-2732 | 20,40 |
| CRS109-8G-1S-2HnD-IN | 1 | 2312-2732 | 20,40 |
| CRS125-24G-1S-2HnD-IN | 1 | 2312-2732 | 20,40 |
| Disc-5nD | 1 | 4920-6100 | 20,40 |
| DynaDishG-5HacD | 1 | 4920-6100 | 5<sup>1</sup>,10<sup>1</sup>,20,40,80 |
| DynaDishG-6HnD | 1 | 5500-6500 | 20,40 |
| Groove52HPn | 1 | 4920-6100,2312-2732 | 5,10,20,40 and 5,10,20,40 |
| GrooveA-52HPn | 1 | 4920-6100,2312-2732 | 5,10,20,40 and 5,10,20,40 |
| GrooveG-52HPacn | 1 | 4920-6100,2312-2732 | 20,40,80 and 20,40 |
| GrooveGA-52HPacn | 1 | 4920-6100,2312-2732 | 20,40,80 and 20,40 |
| LDF-5nD | 1 | 4920-6100 | 20,40 |
| LHG-5nD | 1 | 4920-6100 | 20,40 |
| mAP2n | 1 | 2312-2732 | 20,40 |
| mAP2nD | 1 | 2312-2732 | 20,40 |
| mAPL-2nD | 1 | 2312-2732 | 20,40 |
| Metal2SHPn | 1 | 2200-2700 | 20,40 and advanced channel support |
| Metal5SHPn | 1 | 4800-6100 | 5,10,20,40 and advanced channel support |
| Metal9HPn | 1 | 902-928 | 5,10,20 |
| MetalG-52SHPacn | 1 | 4920-6100,2312-2732 | 20,40,80 and 20,40 |
| OmniTikG-5HacD | 1 | 4920-6100 | 20,40,80 |
| OmniTikPG-5HacD | 1 | 4920-6100 | 20,40,80 |
| OmniTIKU-5HnD | 1 | 4800-6100 | 5,10,20,40 |
| OmniTIKUPA-5HnD | 1 | 4800-6100 | 5,10,20,40 |
| QRTG-2SHPnD | 1 | 2312-2732 | 20,40 |
| SEXTANTG-5HPnD | 1 | 4920-6100 | 20,40 |
| SXT2nDr2 | 1 | 2312-2732 | 20,40 |
| SXT5HacD2n | 2 | 2312-2732,4920-6100 | 5<sup>1</sup>,10<sup>1</sup>,20,40 and 5<sup>1</sup>,10<sup>1</sup>,20,40,80 |
| SXT5HPnDr2 | 1 | 4920-6100 | 20,40 |
| SXT5nDr2 | 1 | 4920-6100 | 20,40 |
| SXTG-2HnD | 1 | 2200-2700 | 20,40 |
| SXTG-2HnDr2 | 1 | 2300-2700 | 20,40 |
| SXTG-5HPacD | 1 | 4920-6100 | 5<sup>1</sup>,10<sup>1</sup>,20,40,80 |
| SXTG-5HPacD-HG /-SA | 1 | 4920-6100 | 5<sup>1</sup>,10<sup>1</sup>,20,40,80 |
| SXTG-5HPnD-HGr2 /-SAr2 | 1 | 4920-6100 | 20,40 |
| SXTG-6HPnD | 1 | 5500-6500 | 20,40 |
| SXTsq2nD | 1 | 2312-2484 | 20,40 |
| wAP2nD /-BE | 1 | 2312-2732 | 20,40 |
| wAPG-5HacT2HnD /-BE | 2 | 2312-2732,4920-6100 | 20,40 and 20,40,80 |
| R11e-2HnD | 1 | 2312-2732 | 20,40 |
| R11e-2HPnD | 1 | 2312-2732 | 20,40 |
| R11e-5HacD | 1 | 4920-6100 | 20,40,80 |
| R11e-5HacT | 1 | 4920-6100 | 20,40,80 |
| R11e-5HnD | 1 | 4920-6100 | 20,40 |
| R2SHPn | 1 | 2200-2700 | 20,40 and advanced channel support |
| R52H | 1 | 4920-6100,2192-2507 | 20 and 20 |
| R52HnD | 1 | 4800-6100,2200-2700 | 20,40 and 20,40 |
| R52nM | 1 | 4800-6100,2200-2700 | 20,40 and 20,40 and advanced channel support |
| R5SHPn | 1 | 4800-6100 | 20,40 and advanced channel support |

**Notes:**

1. 仅适用于 802.11a/n 标准。

## 高级信道 {#advanced-channels}

“高级信道”功能扩展了无线接口配置：

- 覆盖多个频段和信道宽度的扫描列表。
- 在支持相应功能的硬件上使用非标准信道中心频率（以 kHz 为粒度指定）。
- 在支持相应功能的硬件上使用非标准信道宽度（以 kHz 为粒度指定）。

### 硬件支持 {#hardware-support}

非标准中心频率和宽度信道只能用于支持这些参数的接口。

只有基于 **Atheros AR92xx** 的芯片支持非标准中心频率和信道宽度，范围如下：

- 中心频率范围：2200 MHz-2500 MHz，步长 0.5 MHz（500 kHz）；宽度范围：2.5 MHz-30 MHz，步长 0.5 MHz（500 kHz）。
- 中心频率范围：4800 MHz-6100 MHz，步长 0.5 MHz（500 kHz）；宽度范围：2.5 MHz-30 MHz，步长 0.5 MHz（500 kHz）。

AR93xx 不支持此功能。

## 配置高级信道 {#configure-advanced-channels}

高级信道在 `/interface/wireless/channels` 菜单中配置。该菜单包含一个由用户定义的信道组成的有序列表，这些信道可通过 `list` 属性分组。信道具有以下属性：

- `name` - 用于引用此信道的名称。如果添加信道时未指定 `name`，则根据信道频率、宽度、频段和功率生成该名称，例如 `5180/20/a(0dBm)`。
- `list` - 此信道所属列表的名称。列表用于对信道分组。
- `frequency` - 信道中心频率，单位为 MHz，可包含小数 MHz 部分，例如 `5181.5`。
- `width` - 信道宽度，单位为 MHz，可包含小数 MHz 部分，例如 `14.5`。
- `band` - 定义使用此信道时的默认数据速率集合。
- `extension-channel` - 指定 11n 扩展信道的位置。

## 使用高级信道 {#use-advanced-channels}

Several interface settings accept channel names or list names. An interface accepts a channel that it does not support. In this case the interface does not become operational. Configure only channels that the hardware supports.

### frequency

To use an Advanced Channel for a wireless interface (in the modes that use the interface `frequency` setting), set the channel name in the interface `frequency` setting. For example, to operate with center frequency 5500 MHz and channel width 14 MHz:

```ros
/interface/wireless/channels
add name=MYCHAN frequency=5500 width=14 band=5ghz-onlyn list=MYLIST
/interface/wireless
set wlan1 frequency=MYCHAN
```

### scan-list

The interface `scan-list` is used in the modes that either gather information for a list of channels (like the interactive `scan` command) or select a channel to work on (like any station mode, or AP modes performing DFS). The `scan-list` is a comma-separated list of the following items:

- `default` - the default 802.11 channel list for the country, interface band and channel width.
- Numeric frequency ranges in MHz, for example `5200-5245`, optionally with a step: `5500-5600:20` gives 5500, 5520, 5540, 5560, 5580 and 5600.
- An Advanced Channel, referred to by name.
- An Advanced Channel list, referred to by list name.

For example, to scan 5180 MHz, 5200 MHz and 5220 MHz first with channel width 20 MHz and then with channel width 10 MHz:

```ros
/interface/wireless/channels
add frequency=5180 width=20 band=5ghz-a list=20MHz-list
add frequency=5200 width=20 band=5ghz-a list=20MHz-list
add frequency=5220 width=20 band=5ghz-a list=20MHz-list
add frequency=5180 width=10 band=5ghz-a list=10MHz-list
add frequency=5200 width=10 band=5ghz-a list=10MHz-list
add frequency=5220 width=10 band=5ghz-a list=10MHz-list
/interface/wireless
set wlan1 scan-list=20MHz-list,10MHz-list
```

`/interface/wireless/info/scan-list wlan1` shows the channels the interface scans.

## Nstreme

**Sub-menu:** `/interface/wireless/nstreme`

This menu switches a wireless interface to the Nstreme protocol (`enable-nstreme=yes`) and sets its polling and framing. An interface in Nstreme mode works only with Nstreme clients. The settings are in the [`nstreme` CLI reference](/docs/cli-reference/interface/wireless/nstreme). The `wireless-protocol` interface setting also selects Nstreme (`nstreme`, `nv2-nstreme`, `nv2-nstreme-802.11`).

:::note
The settings here, except for enabling Nstreme, are relevant only on the access point and are ignored on client devices. The client adapts to the AP settings.
WDS for the Nstreme protocol requires `station-wds` mode on one of the peers. Configurations with WDS between AP modes (`bridge` and `ap-bridge`) do not work.
:::

## Nstreme dual

**Sub-menu:** `/interface/wireless/nstreme-dual`

Two radios in `nstreme-dual-slave` mode can be grouped together to make an Nstreme dual (nstreme2) point-to-point connection: one radio transmits and the other receives. To put wireless interfaces into an Nstreme dual group, set their mode to `nstreme-dual-slave`, then create an Nstreme dual interface with `tx-radio`, `rx-radio`, their frequencies and the `remote-mac` of the receiving radio on the other side. Many settings of the `/interface/wireless` menu are ignored in Nstreme dual, except:

- frequency-mode
- country
- antenna-gain
- tx-power
- tx-power-mode
- antenna-mode

The settings are in the [`nstreme-dual` CLI reference](/docs/cli-reference/interface/wireless/nstreme-dual).

:::warning
WDS cannot be used on Nstreme dual links.
:::

:::note
The difference between the TX and RX frequencies should be about 200 MHz or more because of possible interference.
:::

:::note
You can use different bands for RX and TX links. For example, transmit in 2ghz-g and receive in the 2ghz-b band.
:::

## Registration table

**Sub-menu:** `/interface/wireless/registration-table`

The registration table shows the connected peers: on an access point, its clients and WDS peers; on a station, the access point it is connected to. `print` shows a summary, and `print stats` shows the counters, signal levels, rates and security of each peer. The fields are described in the [`registration-table` CLI reference](/docs/cli-reference/interface/wireless/registration-table). The `comment` of an entry comes from the access list rule that accepted the client.

```ros
/interface/wireless/registration-table/print stats
```

```text
0  interface=wlan2 mac-address=02:00:00:00:30:01 ap=no wds=no bridge=no
   rx-rate="6Mbps" tx-rate="6Mbps" packets=6,28 bytes=544,5821 frames=6,23
   frame-bytes=552,6065 hw-frames=6,23 hw-frame-bytes=696,6953
   tx-frames-timed-out=0 uptime=23s last-activity=1s850ms
   signal-strength=-52dBm@6Mbps signal-to-noise=55dB signal-strength-ch0=-56dBm
   signal-strength-ch1=-54dBm strength-at-rates=-52dBm@6Mbps 1s850ms tx-ccq=42%
   p-throughput=5535 distance=1 802.1x-port-enabled=yes
   authentication-type=wpa2-psk encryption=aes-ccm group-encryption=aes-ccm
   management-protection=no wmm-enabled=yes
   tx-rate-set="OFDM:6-54 BW:1x-2x SGI:1x-2x HT:0-15 VHTMCS:SS1=0-9,SS2=0-9"
```

`frames` counts the frames that had to be sent, and `hw-frames` the frames the driver actually sent. The difference is the number of retransmissions; see the [troubleshooting page](/docs/wireless/abgn/wireless-troubleshooting).

## Security profiles

**Sub-menu:** `/interface/wireless/security-profiles`

Security profiles are configured in the `/interface/wireless/security-profiles` menu, or in the "Security Profiles" tab of the "Wireless" window in WinBox. A wireless interface refers to a profile with its `security-profile` setting, and a connect list rule with its own `security-profile` setting. The profile named `default` exists on every router and uses no encryption.

A profile sets:

- The encryption mode (`mode`): none, WEP with static keys (`static-keys-required`, `static-keys-optional`), or WPA/WPA2 (`dynamic-keys`).
- For WPA and WPA2: the authentication types (`wpa-psk`, `wpa2-psk`, `wpa-eap`, `wpa2-eap`), the unicast and group ciphers, and the pre-shared keys.
- For EAP: the EAP methods, the TLS mode and certificate, and the credentials a station uses.
- RADIUS MAC authentication and accounting, and the format of the MAC address sent to the RADIUS server.
- Management frame protection.

Every setting and its default is in the [`security-profiles` CLI reference](/docs/cli-reference/interface/wireless/security-profiles). The authentication types do not include WPA3 or fast roaming (802.11r); for those, use the `wifi` package on devices that support it.

:::note
RouterOS also allows overriding the pre-shared key for specific clients, with either the `private-pre-shared-key` property of an access list rule, or the `Mikrotik-Wireless-Psk` attribute in the RADIUS MAC authentication response. This is a RouterOS extension.
:::

### EAP methods

The `eap-methods` setting of the access point lists the allowed EAP methods:

- `eap-tls` - use the built-in EAP-TLS authentication. Both client and server certificates are supported; see `tls-mode` and `tls-certificate`.
- `eap-ttls-mschapv2` - use EAP-TTLS with MS-CHAPv2 authentication.
- `passthrough` - the access point relays the authentication to the RADIUS server.
- `peap` - use Protected EAP authentication.

:::note
The order of the methods in `eap-methods` is important: the access point offers the methods to the station in the same order. Example: the security profile of the access point has `eap-methods=eap-tls,passthrough`. 1) The access point offers the EAP-TLS method to the client. 2) The client refuses. 3) The access point starts relaying the EAP communication to the RADIUS server.
:::
:::note
When the access point uses `passthrough`, it needs no certificate itself. It relays the EAP-TLS exchange between the RADIUS server and the client.
:::
:::note
When `tls-mode` is `verify-certificate` or `dont-verify-certificate`, the remote device has to support one of the *RC4-MD5*, *RC4-SHA* or *DES-CBC3-SHA* TLS cipher suites. With `no-certificates`, the remote device must support the "ADH-DES-CBC3-SHA" cipher suite.
:::

### Management frame protection

***Used for**: Deauthentication attack prevention, MAC address cloning issue.*

RouterOS implements a proprietary management frame protection algorithm based on a shared secret. Management frame protection means that a RouterOS wireless device is able to verify the source of a management frame and confirm that a particular frame is not malicious. This allows RouterOS wireless devices to withstand deauthentication and disassociation attacks.

The `management-protection` setting of the security profile sets the mode:

- `disabled` - management protection is disabled (the default).
- `allowed` - use management protection if the remote party supports it. An AP accepts clients with and without management protection, and a client connects to APs with and without it.
- `required` - establish association only with remote devices that support management protection. An AP accepts only clients that support it, and a client connects only to APs that support it.

The shared secret is the `management-protection-key` setting of the security profile.

When an interface is in AP mode, a key set in the access list (`management-protection-key`) or in a RADIUS attribute overrides the key of the security profile.

![Security Profile default with the Management Protection field highlighted](/img/b5298b7432544ff5.webp)

### Operation details

#### RADIUS MAC authentication

:::note
The access point uses RADIUS MAC authentication for clients that are not found in the access list, in the same way as the `default-authentication` property of the wireless interface. It controls whether a client may continue with authentication, or is rejected at once.
:::
When `radius-mac-authentication=yes`, the access point queries the RADIUS server with an Access-Request that has the following attributes:

- User-Name - client MAC address, encoded as set in `radius-mac-format`. The default encoding is "XX:XX:XX:XX:XX:XX".
- Nas-Port-Id - `name` of the wireless interface.
- User-Password - with `radius-mac-mode=as-username-and-password`, the same value as User-Name. Otherwise this attribute is empty.
- Calling-Station-Id - client MAC address, encoded as "XX-XX-XX-XX-XX-XX".
- Called-Station-Id - MAC address and SSID of the access point, encoded as "XX-XX-XX-XX-XX-XX:SSID" (MAC address digit pairs separated by minus signs, then a colon, then the SSID).
- Acct-Session-Id - added when `radius-mac-accounting=yes`.

When the access point receives an Access-Accept or Access-Reject response from the RADIUS server, it stores the response and either allows or rejects the client. The access point uses the following attributes from the Access-Accept response:

- Ascend-Data-Rate.
- Ascend-Xmit-Rate.
- Mikrotik-Wireless-Forward - same as the access list `forwarding`.
- Mikrotik-Wireless-Enc-Algo - same as the access list `private-algo`.
- Mikrotik-Wireless-Enc-Key - same as the access list `private-key`.
- Mikrotik-Wireless-Psk - same as the access list `private-pre-shared-key`.
- Mikrotik-Wireless-Mpkey - same as the access list `management-protection-key`.
- Session-Timeout - time after which the client is disconnected.
- Acct-Interim-Interval - overrides the value of `interim-update`.
- Class - if present, the value of this attribute is saved and included in Accounting-Request messages.

**Caching**:

Caching of RADIUS MAC authentication supports clients that need a very quick response from the access point to their association request. Such clients time out before the response from the RADIUS server arrives. With `radius-mac-caching` set to a time, the access point caches the authentication response for that time and can reply at once to a repeated association request from the same client.

#### RADIUS EAP pass-through authentication

With a WPA EAP authentication type, clients that have passed MAC authentication must also pass EAP authentication before they may send data on the wireless network. With the pass-through EAP method, the access point relays the authentication to the RADIUS server, and uses the following attributes in the Access-Request message:

- User-Name - EAP supplicant identity. On a RouterOS station, this is the `supplicant-identity` property of the station's security profile.
- Nas-Port-Id - `name` of the wireless interface.
- Calling-Station-Id - client MAC address, encoded as "XX-XX-XX-XX-XX-XX".
- Called-Station-Id - MAC address and SSID of the access point, encoded as "XX-XX-XX-XX-XX-XX:SSID" (MAC address digit pairs separated by minus signs, then a colon, then the SSID).
- Acct-Session-Id - added when `radius-eap-accounting=yes`.
- Acct-Multi-Session-Id - MAC address of the access point and the client, and a unique 8-byte value that is shared by all accounting sessions of one EAP authentication. Encoded as *AA-AA-AA-AA-AA-AA-CC-CC-CC-CC-CC-CC-XX-XX-XX-XX-XX-XX-XX-XX.* Added when `radius-eap-accounting=yes`.

The access point uses the following attributes from the Access-Accept response:

- Class - if present, the value of this attribute is saved and included in Accounting-Request messages.
- Session-Timeout - time after which the client is disconnected. The access point also remembers the authentication result: if the client reconnects during this time, it is authorized at once, without repeating the EAP authentication.
- Acct-Interim-Interval - overrides the value of `interim-update`.

A step-by-step setup with User Manager as the RADIUS server is in [Enterprise wireless security with User Manager](/docs/wireless/user-guides/enterprise-wireless-security-user).

#### Statically configured WEP keys

The `mode` values `static-keys-required` and `static-keys-optional` use the static keys `static-key-0` to `static-key-3`, each with its algorithm in `static-algo-0` to `static-algo-3`. Different algorithms require different key lengths:

- *40bit-wep* - 10 hexadecimal digits (40 bits). If the key is longer, only the first 40 bits are used.
- *104bit-wep* - 26 hexadecimal digits (104 bits). If the key is longer, only the first 104 bits are used.
- *tkip* - At least 64 hexadecimal digits (256 bits).
- *aes-ccm* - At least 32 hexadecimal digits (128 bits).

The key must contain an even number of hexadecimal digits.

#### WDS security configuration

WDS links can use all available security features. However, they require careful configuration of security parameters.

You can use one security profile for all clients, and different security profiles for WDS links. The security profile for a WDS link is set in the connect list. The access point always checks the connect list before establishing a WDS link with another access point, and uses the security settings of the matching connect list entry. The WDS link works when each access point has a connect list entry that matches the other device, has `connect=yes` and sets a compatible `security-profile`.

**WDS and WPA/WPA2:**

If an access point uses a security profile with `mode=dynamic-keys`, encryption is used for all WDS links. Since WPA authentication and key exchange is not symmetrical, one of the access points acts as a client for the purpose of establishing a secure connection. This is similar to how the `static-mesh` and `dynamic-mesh` WDS modes work. Some problems, like a single-sided WDS link between two incorrectly configured access points in a non-mesh mode, are not possible when WPA encryption is enabled. However, the non-mesh modes with WPA still have other issues (like constant reconnection attempts in case of a configuration mismatch) that the mesh WDS modes solve.

In general, the WPA properties on both access points of a WPA-protected WDS link have to match. These properties are `authentication-types`, `unicast-ciphers` and `group-ciphers`. In a non-mesh WDS mode, these properties need the same values on both devices. In a mesh WDS mode, each access point has to support the other one as a client.

RADIUS MAC authentication and other RADIUS services can be used with WDS links. However, only one access point interacts with the RADIUS server; the other access point behaves as a client.

The RouterOS implementation of the *eap-tls* EAP method is well suited for WDS link encryption. `tls-mode=no-certificates` requires no additional configuration and provides strong encryption.

**WDS and WEP:**

The `mode`, `static-sta-private-key` and `static-sta-private-algo` parameters in the security profile of the WDS link need the same values on both access points of a WDS link with WEP encryption.

#### Security profile and access point matching in the connect list

A client uses the `security-profile` property of a connect list rule to match only the access points that support the necessary security:

- `mode=static-keys-required` and `mode=static-keys-optional` match only access points with the same `mode` in the interface security profile.
- With `mode=dynamic-keys`, the connect list entry matches if each of `authentication-types`, `unicast-ciphers` and `group-ciphers` contains at least one value that the access point advertises.

## Virtual interfaces

### Virtual AP

A virtual access point is an `add` in the `/interface/wireless` menu with `master-interface` set to the physical interface it uses. It has its own SSID and security profile, and the default mode `ap-bridge`. If the master interface is in a station mode, the virtual AP works only while the master interface is connected.

The virtual AP works only if the master interface is in `ap-bridge`, `bridge`, `station` or `wds-slave` mode. It works only with the 802.11 protocol; Nv2 does not support virtual interfaces.

Virtual APs separate access for different types of users. You can assign different bandwidth limits and passphrases, and tell users which network to connect to. A virtual AP appears to wireless clients as a different SSID and a different device (it has its own MAC address). For example, QuickSet uses a virtual AP for the guest network.

To create a virtual AP, first create its security profile:

```ros
/interface/wireless/security-profiles
add name=guests mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=change-this-guest-passphrase
/interface/wireless
add master-interface=wlan1 name=wlan1-guests ssid=guests \
    security-profile=guests disabled=no
```

[VLANs on wireless](/docs/wireless/abgn/vlans-on-wireless) puts a virtual AP in its own VLAN.

:::note
You can create up to 127 virtual interfaces per physical interface. It is not recommended to create more than 30, since the performance starts to degrade.
:::

### Virtual clients

It is also possible to create virtual clients and have both an AP and a client on the same physical interface. This makes a repeater setup with only one radio. The configuration is the same as above, but with mode `station`, and the security profile must match the access point it connects to:

```ros
/interface/wireless
add mode=station master-interface=wlan1 name=wlan1-uplink \
    ssid=where-to-connect security-profile=your-profile
```

`setup-repeater` (see Repeater) makes such a setup in one command.

:::note
Virtual interfaces always use the frequency of the master interface. If the master interface selects the frequency automatically, they use the frequency that the master interface selected.
:::

## Sniffer

**Sub-menu:** `/interface/wireless/sniffer`

The wireless sniffer captures frames including the radio header, the 802.11 header and other wireless-related information. It saves them in memory, in a file, or streams them to a server. The settings are in the [`sniffer` CLI reference](/docs/cli-reference/interface/wireless/sniffer).

:::note
With `multiple-channels=yes`, the sniffer uses the channels of the interface's `scan-list`. Use `/interface/wireless/info/scan-list` to check them.
:::

### Packets

**Sub-menu:** `/interface/wireless/sniffer/packet`

This sub-menu shows the captured packets.

## Scan

The `scan` command shows the access points in the frequency range of the interface's scan list. A scan without `background=yes` stops the interface operation: the wireless link is disconnected during the scan. A background scan runs while the interface operates and does not disconnect the link. The background scan works only with the 802.11 wireless protocol.

The scan continues until you stop it. The `rounds` setting makes it go through the scan list the given number of times, for example in scripts. A scan of one round:

```ros
/interface/wireless/scan wlan1 rounds=1
```

The `save-file` option saves the results to a file for later analysis, for example from a script or the scheduler. Together with `rounds`, this also gets scan results from a remote wireless client: the command disconnects the wireless link, scans the scan list, saves the results to the file, ends the scan and connects the link again. Run it from a script or the scheduler on that client, because the link you use to reach it goes down during the scan:

```ros
/interface/wireless/scan wlan1 rounds=1 save-file=scan1
```

To scan in the background, add `background=yes`:

```ros
/interface/wireless/scan wlan1 background=yes
```

The background scan works in these conditions:

- The wireless interface is enabled.
- An interface in AP mode operates with the 802.11 protocol and is on a fixed channel (channel selection and the initial radar check are over).
- An interface in station mode is connected to an access point with the 802.11 protocol.

The scan also works on virtual wireless interfaces, with these limitations:

- The virtual interface and its master must be on a fixed channel (the master AP is running, or the master station is connected to an AP).
- The scan covers only the channel of the master interface.
- `background=yes|no` makes no difference: on a virtual interface, the scan does not disconnect clients or the AP, so it is always a background scan.

## Snooper

The snooper monitors the frequencies of the scan list and shows which devices use each frequency. It is available in the console and in WinBox.

**Sub-menu:** `/interface/wireless/snooper`

![wlan1 interface window with the Wireless Snooper and Snooper buttons highlighted](/img/4f1988b92537fbed.webp)

![Wireless Snooper window listing frequencies, networks and stations with signal and traffic share](/img/fd8ec072bb88c200.webp)

### Settings

The snooper settings are `multiple-channels` (default `yes`), `channel-time` (default `200ms`) and `receive-errors` (default `no`).

![Wireless Snooper Settings with Multiple Channels selected and Channel Time 200 ms](/img/e9bdf175bc8c36cd.webp)

## Spectral scan

See the separate page [Spectral scan](/docs/wireless/abgn/spectral-scan).

## WDS

**Sub-menu:** `/interface/wireless/wds`

A WDS interface is a point-to-point link from an access point to another access point (or to a station in `station-wds` mode), with its own MAC address handling for transparent bridging. The `wds-mode` setting of the master interface decides how the links are created: only from static entries in this menu (`static`, `static-mesh`), or also dynamically (`dynamic`, `dynamic-mesh`), when the other device connects. A static WDS interface sets `master-interface` and the remote MAC address in `wds-address`. `wds-default-bridge` adds the WDS interfaces to a bridge (or a mesh) when they come up. The settings are in the [`wds` CLI reference](/docs/cli-reference/interface/wireless/wds), and [HWMP+ mesh](/docs/wireless/abgn/hwmpplus-mesh) has an example.

## WPS

The wireless interface supports both a WPS server and a WPS client.

### WPS server

The WPS server lets wireless clients that support WPS connect to an access point protected with a pre-shared key without entering the key on the client.

The `wps-mode` setting of the wireless interface enables the WPS server:

```ros
/interface/wireless/set wlan1 wps-mode=push-button
```

`wps-mode` has these options:

- `disabled`.
- `push-button` - WPS is activated by pushing a physical button on the board (a few boards have such a button marked on the case or label).
- `push-button-5s` - a further value of the setting; see the [`/interface/wireless` CLI reference](/docs/wireless/abgn/docs/cli-reference/interface/wireless).
- `push-button-virtual-only` - WPS is activated by the "WPS Accept" button in the RouterOS wireless interface menu, or the `/interface/wireless/wps-push-button` command.

The physical or virtual button enables WPS on the AP. If no client starts the WPS process within 2 minutes, the AP stops accepting WPS.

The WPS server is enabled by default on a few boards that have a physical WPS button marked, for example hAP lite, hAP, hAP ac lite, hAP ac and mAP lite.

The WPS server works only when the AP interface has a pre-shared key authentication type. Otherwise the log shows `pre-shared key authentication not enabled, disable WPS`. Virtual AP interfaces can use WPS as well.

### WPS client

The WPS client gets the pre-shared key configuration from an access point that has WPS enabled. Push the WPS button on the access point, then run the client:

```ros
/interface/wireless/wps-client wlan1
```

The command shows what it received from the access point:

```text
          status: disconnected, success
            ssid: Home
     mac-address: 02:00:00:00:30:01
      passphrase: change-this-passphrase
  authentication: wpa2-psk
      encryption: aes-ccm
```

Additional settings of the `wps-client` command:

- `create-profile` - creates a security profile with the given name from the received security details, and sets the wireless interface to use it.
- `ssid` - gets WPS information only from an access point with this SSID.
- `mac-address` - gets WPS information only from an access point with this MAC address.

## Repeater

A wireless repeater receives the signal from an access point and repeats it on the same physical interface for local clients. This extends the wireless network. The `setup-repeater` command configures the interface to connect to the access point as a station, creates a virtual AP with the same SSID, creates a bridge and adds both interfaces to it.

If your access point **supports push-button WPS**, push its WPS button and run:

```ros
/interface/wireless/setup-repeater wlan1
```

`setup-repeater` does the following:

- Searches for an access point with WPS active.
- Takes the SSID, the key and the channel from the access point.
- Resets the configuration of the master interface (same as `reset-configuration`).
- Removes all bridge ports that were added for virtual interfaces of this master, so that no dangling bridge ports remain.
- Removes all virtual interfaces of this master.
- Creates a security profile named `<interface>-<ssid>-repeater`. If such a profile already exists, it updates its settings.
- Configures the master interface. The mode is `station-bridge` if the access point supports it, else `station-wds` if the access point supports WDS, else `station-pseudobridge`.
- Creates a virtual AP with the same SSID and security profile as the master.
- If the master interface is not in a bridge, creates a new bridge and adds the master interface to it.
- Adds the virtual AP to the bridge of the master interface.

If your access point **does not support WPS**, give the settings with these parameters:

- `address` - MAC address of the access point (optional).
- `ssid` - SSID of the access point (optional).
- `passphrase` - the key of the access point. With a passphrase, the command only scans for the access point and creates the security profile from the beacon information and this passphrase. Without it, the command uses WPS to get the passphrase.

For example, when the access point accepts neither `station-bridge` nor WDS from this package, as a `wifi` access point does, `setup-repeater wlan2 ssid=Home passphrase=...` sets `wlan2` to `station-pseudobridge`, creates the virtual AP `wlan3`, the security profile `wlan2-Home-repeater` and the bridge `bridge1`.

## Roaming

### Station roaming

Station roaming is available only for the 802.11 wireless protocol and only in station modes, with `station-roaming=enabled`. When a RouterOS wireless client is connected to the AP with the 802.11 protocol, it performs a background scan at intervals. When the background scan finds an AP with a better signal, the client tries to roam to that AP. The intervals between the background scans become shorter when the signal becomes worse, and longer when the signal gets better.

## VLAN tagging

**Sub-menu:** `/interface/wireless`

VLAN tagging separates the traffic of virtual APs on the Ethernet side of an access point that bridges its wireless interfaces with Ethernet, for example the "management" and "guest" networks.

A VLAN is assigned to a wireless interface with `vlan-mode=use-tag` and `vlan-id`. The traffic that comes from the wireless clients gets this tag in the bridge, and only traffic with this tag is sent out over the wireless interface, untagged. Virtual APs need the 802.11 protocol; Nv2 has no virtual APs. `use-service-tag` uses an 802.1ad tag instead of 802.1Q. [VLANs on wireless](/docs/wireless/abgn/vlans-on-wireless) has a complete example with bridge VLAN filtering.

A RADIUS server can assign users or groups of users to a VLAN when they authenticate to the network, with [RADIUS attributes](/docs/authentication-authorization-accounting/radius).

### VLAN tag override

An access list rule or a RADIUS attribute can override the VLAN of the interface for one client. With this access list rule, the client `02:00:00:00:30:01` connects to the SSID of `wlan2`, but its traffic is in VLAN 222 instead of the VLAN of `wlan2`:

```ros
/interface/wireless/access-list
add mac-address=02:00:00:00:30:01 interface=wlan2 vlan-mode=use-tag \
    vlan-id=222
```

With bridge VLAN filtering, add `wlan2` as a tagged port of VLAN 222 as well.

This way traffic can be separated between wireless clients even on the same interface, but use it with care: only the broadcast and multicast traffic of the interface VLAN is sent out. If broadcast and multicast are necessary for the other (overridden) VLANs as well, use `multicast-helper=full`: it changes every multicast packet to unicast, and then it is sent only to the clients with a matching VLAN ID.

## WinBox

[WinBox](/docs/management-tools/winbox) shows the wireless menus in the Wireless window.

:::note
Current Tx Power shows the transmit power used at a specific data rate. It is not supported for Atheros 802.11ac chips (for example QCA98xx).
:::

## Interworking realms

The interworking profiles, including the `realms-raw` setting, are described on the [Interworking Profiles](/docs/wireless/abgn/interworking-profiles) page.

## Migration notes

The following terminology and packaging changed in older RouterOS releases. This is kept only as a reference for anyone migrating a very old configuration — on current RouterOS none of it requires any action.

- **Superchannel / `frequency-mode`.** The `superchannel` frequency mode was previously called *Custom Frequency Upgrade* and required a special license key. It is now available on all installations without a key.
- **Wireless driver packages.** Older RouterOS versions split wireless features across separate `wireless-rep`, `wireless-cm2`, and `wireless-fp` packages. They are now consolidated into the single `wireless` package, so features that once required one of those packages — virtual clients, background scan, WPS client, RADIUS VLAN assignment, and the `scan-list` step option — are part of the standard `wireless` package.
