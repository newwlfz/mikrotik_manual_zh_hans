---
sidebar_key: "wireless/abgn/wireless-interface"
sidebar_position: 7
title: "wireless-interface"
description: "RouterOS 无线软件包的工作方式：接入点和站点模式、带 WPA2 和 EAP 的安全配置文件、访问列表和连接列表、虚拟接入点、WDS、扫描、WPS、中继器设置、VLAN 标记及相关工具，并附有一个快速接入点示例以及每个设置的 CLI 参考链接。"
tags:
  - 'wireless'
  - 'arp'
  - 'channel-width'
source: https://manual.mikrotik.com/docs/wireless/abgn/wireless-interface
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:39:50.382Z"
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

若干接口设置可接受信道名称或列表名称。接口会接受其不支持的信道。此时接口不会进入运行状态。仅配置硬件支持的信道。

### frequency

要在无线接口上使用高级信道（适用于使用接口 `frequency` 设置的模式），请在接口 `frequency` 设置中指定信道名称。例如，要以中心频率 5500 MHz 和信道宽度 14 MHz 运行：

```ros
/interface/wireless/channels
add name=MYCHAN frequency=5500 width=14 band=5ghz-onlyn list=MYLIST
/interface/wireless
set wlan1 frequency=MYCHAN
```

### scan-list

接口的 `scan-list` 用于以下模式：收集信道列表信息（如交互式 `scan` 命令），或选择工作信道（如任意 station 模式，或执行 DFS 的 AP 模式）。`scan-list` 是以逗号分隔的以下项目列表：

- `default` - 适用于国家、接口频段和信道宽度的默认 802.11 信道列表。
- 以 MHz 为单位的数字频率范围，例如 `5200-5245`，可选带步长：`5500-5600:20` 会给出 5500、5520、5540、5560、5580 和 5600。
- 按名称引用的高级信道。
- 按列表名称引用的高级信道列表。

例如，先以 20 MHz 信道宽度扫描 5180 MHz、5200 MHz 和 5220 MHz，再以 10 MHz 信道宽度扫描：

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

`/interface/wireless/info/scan-list wlan1` 显示接口扫描的信道。

## Nstreme

**Sub-menu:** `/interface/wireless/nstreme`

此菜单将无线接口切换为 Nstreme 协议（`enable-nstreme=yes`），并设置其轮询和成帧。处于 Nstreme 模式的接口仅与 Nstreme 客户端配合工作。相关设置位于 [`nstreme` CLI 参考](/docs/cli-reference/interface/wireless/nstreme)。`wireless-protocol` 接口设置也可选择 Nstreme（`nstreme`、`nv2-nstreme`、`nv2-nstreme-802.11`）。

:::note
除启用 Nstreme 外，此处设置仅与接入点相关，在客户端设备上会被忽略。客户端会适应 AP 的设置。
Nstreme 协议的 WDS 要求其中一个对等端使用 `station-wds` 模式。在 AP 模式（`bridge` 和 `ap-bridge`）之间使用 WDS 的配置无法工作。
:::

## Nstreme dual

**Sub-menu:** `/interface/wireless/nstreme-dual`

两个处于 `nstreme-dual-slave` 模式的 radio 可组合成一个 Nstreme dual（nstreme2）点对点连接：一个 radio 负责发送，另一个负责接收。要将无线接口加入 Nstreme dual 组，请将其模式设置为 `nstreme-dual-slave`，然后使用 `tx-radio`、`rx-radio`、它们的频率以及对端接收 radio 的 `remote-mac` 创建 Nstreme dual 接口。在 Nstreme dual 中，`/interface/wireless` 菜单的许多设置会被忽略，以下设置除外：

- frequency-mode
- country
- antenna-gain
- tx-power
- tx-power-mode
- antenna-mode

相关设置位于 [`nstreme-dual` CLI 参考](/docs/cli-reference/interface/wireless/nstreme-dual)。

:::warning
Nstreme dual 链路不能使用 WDS。
:::

:::note
由于可能存在干扰，TX 和 RX 频率之间的差值应约为 200 MHz 或更大。
:::

:::note
可以为 RX 和 TX 链路使用不同的频段。例如，在 2ghz-g 频段发送，在 2ghz-b 频段接收。
:::

## 注册表 {#registration-table}

**Sub-menu:** `/interface/wireless/registration-table`

注册表显示已连接的对等节点：在接入点上显示其客户端和 WDS 对等节点；在站点上显示其连接的接入点。`print` 显示摘要，`print stats` 显示每个对等节点的计数器、信号电平、速率和安全信息。各字段在 [`registration-table` CLI 参考](/docs/cli-reference/interface/wireless/registration-table) 中说明。条目的 `comment` 来自接受该客户端的访问列表规则。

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

`frames` 统计必须发送的帧数，`hw-frames` 统计驱动程序实际发送的帧数。两者之差为重传次数；详情请参阅[故障排查页面](/docs/wireless/abgn/wireless-troubleshooting)。

## 安全配置文件 {#security-profiles}

**Sub-menu:** `/interface/wireless/security-profiles`

安全配置文件在 `/interface/wireless/security-profiles` 菜单中配置，或在 WinBox 中“Wireless”窗口的“Security Profiles”选项卡中配置。无线接口通过其 `security-profile` 设置引用配置文件，连接列表规则通过其自身的 `security-profile` 设置引用配置文件。名为 `default` 的配置文件存在于每台路由器上，且不使用加密。

安全配置文件用于设置：

- 加密模式（`mode`）：none、使用静态密钥的 WEP（`static-keys-required`、`static-keys-optional`），或 WPA/WPA2（`dynamic-keys`）。
- 对于 WPA 和 WPA2：认证类型（`wpa-psk`、`wpa2-psk`、`wpa-eap`、`wpa2-eap`）、单播和组播加密算法，以及预共享密钥。
- 对于 EAP：EAP 方法、TLS 模式和证书，以及站点使用的凭据。
- RADIUS MAC 认证和计费，以及发送到 RADIUS 服务器的 MAC 地址格式。
- 管理帧保护。

每项设置及其默认值请参阅 [`security-profiles` CLI 参考](/docs/cli-reference/interface/wireless/security-profiles)。认证类型不包含 WPA3 或快速漫游（802.11r）；如需使用这些功能，请在支持相应功能的设备上使用 `wifi` 软件包。

:::note
RouterOS 还允许为特定客户端覆盖预共享密钥，可通过访问列表规则的 `private-pre-shared-key` 属性，或 RADIUS MAC 认证响应中的 `Mikrotik-Wireless-Psk` 属性实现。这是 RouterOS 的扩展功能。
:::

### EAP methods

接入点的 `eap-methods` 设置列出了允许的 EAP 方法：

- `eap-tls` - 使用内置的 EAP-TLS 认证。支持客户端证书和服务器证书；请参阅 `tls-mode` 和 `tls-certificate`。
- `eap-ttls-mschapv2` - 使用带 MS-CHAPv2 认证的 EAP-TTLS。
- `passthrough` - 接入点将认证中继到 RADIUS 服务器。
- `peap` - 使用受保护 EAP 认证。

:::note
`eap-methods` 中方法的顺序很重要：接入点按相同顺序向站点提供这些方法。示例：接入点的安全配置文件设置为 `eap-methods=eap-tls,passthrough`。1) 接入点向客户端提供 EAP-TLS 方法。2) 客户端拒绝。3) 接入点开始将 EAP 通信中继到 RADIUS 服务器。
:::
:::note
接入点使用 `passthrough` 时自身不需要证书。它会在 RADIUS 服务器和客户端之间中继 EAP-TLS 交换。
:::
:::note
当 `tls-mode` 为 `verify-certificate` 或 `dont-verify-certificate` 时，远程设备必须支持 *RC4-MD5*、*RC4-SHA* 或 *DES-CBC3-SHA* TLS 密码套件之一。使用 `no-certificates` 时，远程设备必须支持“ADH-DES-CBC3-SHA”密码套件。
:::

### 管理帧保护 {#management-frame-protection}

***用于**：防范去认证攻击、MAC 地址克隆问题。*

RouterOS 实现基于共享密钥的专有管理帧保护算法。管理帧保护意味着 RouterOS 无线设备能够验证管理帧的来源，并确认特定帧不是恶意帧。这使 RouterOS 无线设备能够抵御解除认证和解除关联攻击。

安全配置文件的 `management-protection` 设置用于指定模式：

- `disabled` - 禁用管理帧保护（默认）。
- `allowed` - 如果对端支持管理帧保护，则使用该功能。AP 接受启用和未启用管理帧保护的客户端，客户端可连接到启用和未启用该功能的 AP。
- `required` - 仅与支持管理帧保护的远程设备建立关联。AP 仅接受支持该功能的客户端，客户端仅连接到支持该功能的 AP。

共享密钥通过安全配置文件的 `management-protection-key` 设置进行配置。

当接口处于 AP 模式时，在访问列表（`management-protection-key`）或 RADIUS 属性中设置的密钥会覆盖安全配置文件中的密钥。

![Security Profile default with the Management Protection field highlighted](/img/b5298b7432544ff5.webp)

### 运行详情 {#operation-details}

#### RADIUS MAC authentication

:::note
对于访问列表中未找到的客户端，接入点使用 RADIUS MAC 身份验证，方式与无线接口的 `default-authentication` 属性相同。它控制客户端是否可以继续身份验证，还是立即被拒绝。
:::
当 `radius-mac-authentication=yes` 时，接入点会使用包含以下属性的 Access-Request 查询 RADIUS 服务器：

- User-Name - 客户端 MAC 地址，按 `radius-mac-format` 中的设置编码。默认编码为“XX:XX:XX:XX:XX:XX”。
- Nas-Port-Id - 无线接口的 `name`。
- User-Password - 当 `radius-mac-mode=as-username-and-password` 时，其值与 User-Name 相同。否则该属性为空。
- Calling-Station-Id - 客户端 MAC 地址，编码为“XX-XX-XX-XX-XX-XX”。
- Called-Station-Id - 接入点的 MAC 地址和 SSID，编码为“XX-XX-XX-XX-XX-XX:SSID”（MAC 地址的数字对用减号分隔，然后是冒号，然后是 SSID）。
- Acct-Session-Id - 当 `radius-mac-accounting=yes` 时添加。

当接入点收到 RADIUS 服务器返回的 Access-Accept 或 Access-Reject 响应时，会存储该响应并允许或拒绝客户端。接入点使用 Access-Accept 响应中的以下属性：

- Ascend-Data-Rate.
- Ascend-Xmit-Rate.
- Mikrotik-Wireless-Forward - 与访问列表 `forwarding` 相同。
- Mikrotik-Wireless-Enc-Algo - 与访问列表 `private-algo` 相同。
- Mikrotik-Wireless-Enc-Key - 与访问列表 `private-key` 相同。
- Mikrotik-Wireless-Psk - 与访问列表 `private-pre-shared-key` 相同。
- Mikrotik-Wireless-Mpkey - 与访问列表 `management-protection-key` 相同。
- Session-Timeout - 达到该时间后，客户端断开连接。
- Acct-Interim-Interval - 覆盖 `interim-update` 的值。
- Class - 如果存在，则保存该属性值，并将其包含在 Accounting-Request 消息中。

**Caching**:

RADIUS MAC 认证缓存可为需要接入点对其关联请求作出极快响应的客户端提供支持。此类客户端会在 RADIUS 服务器的响应到达之前超时。将 `radius-mac-caching` 设置为一个时间值后，接入点会在该时间内缓存认证响应，并能够立即回复同一客户端的重复关联请求。

#### RADIUS EAP pass-through authentication

采用 WPA EAP 认证类型时，已通过 MAC 认证的客户端还必须通过 EAP 认证，之后才能在无线网络上发送数据。使用透传 EAP 方法时，接入点将认证中继到 RADIUS 服务器，并在 Access-Request 消息中使用以下属性：

- User-Name - EAP 请求方身份。在 RouterOS 站点上，该值为该站点安全配置文件的 `supplicant-identity` 属性。
- Nas-Port-Id - 无线接口的 `name`。
- Calling-Station-Id - 客户端 MAC 地址，编码为“XX-XX-XX-XX-XX-XX”。
- Called-Station-Id - 接入点的 MAC 地址和 SSID，编码为“XX-XX-XX-XX-XX-XX:SSID”（MAC 地址的各数字对之间用减号分隔，后面是冒号，再后面是 SSID）。
- Acct-Session-Id - 当 `radius-eap-accounting=yes` 时添加。
- Acct-Multi-Session-Id - 接入点和客户端的 MAC 地址，以及一个由一次 EAP 认证的所有计费会话共享的唯一 8 字节值。当 `radius-eap-accounting=yes` 时添加。编码为 *AA-AA-AA-AA-AA-AA-CC-CC-CC-CC-CC-CC-XX-XX-XX-XX-XX-XX-XX-XX.*

接入点使用 Access-Accept 响应中的以下属性：

- Class - 如果存在，则保存该属性的值，并将其包含在 Accounting-Request 消息中。
- Session-Timeout - 在此时间之后客户端断开连接。接入点还会记住认证结果：如果客户端在此期间重新连接，则会立即获得授权，无需重复 EAP 认证。
- Acct-Interim-Interval - 覆盖 `interim-update` 的值。

关于以 User Manager 作为 RADIUS 服务器的分步设置，请参阅[使用 User Manager 的企业无线安全](/docs/wireless/user-guides/enterprise-wireless-security-user)。

#### 静态配置的 WEP 密钥 {#statically-configured-wep-keys}

`mode` 值 `static-keys-required` 和 `static-keys-optional` 使用静态密钥 `static-key-0` 到 `static-key-3`，每个密钥的算法在 `static-algo-0` 到 `static-algo-3` 中指定。不同算法要求不同的密钥长度：

- *40bit-wep* - 10 个十六进制数字（40 位）。如果密钥更长，仅使用前 40 位。
- *104bit-wep* - 26 个十六进制数字（104 位）。如果密钥更长，仅使用前 104 位。
- *tkip* - 至少 64 个十六进制数字（256 位）。
- *aes-ccm* - 至少 32 个十六进制数字（128 位）。

密钥必须包含偶数个十六进制数字。

#### WDS 安全配置 {#wds-security-configuration}

WDS 链路可以使用所有可用的安全功能。但是，需要仔细配置安全参数。

可以为所有客户端使用同一个安全配置文件，并为 WDS 链路使用不同的安全配置文件。WDS 链路的安全配置文件在 connect list 中设置。接入点在与其他接入点建立 WDS 链路之前，始终会检查 connect list，并使用匹配的 connect list 条目的安全设置。当每个接入点都有一个与另一设备匹配的 connect list 条目、设置 `connect=yes` 并指定兼容的 `security-profile` 时，WDS 链路才能正常工作。

**WDS and WPA/WPA2:**

如果接入点使用 `mode=dynamic-keys` 的安全配置文件，则所有 WDS 链路都会使用加密。由于 WPA 认证和密钥交换不是对称的，其中一个接入点会充当客户端以建立安全连接。这与 `static-mesh` 和 `dynamic-mesh` WDS 模式的工作方式类似。在启用 WPA 加密后，某些问题不会发生，例如非 mesh 模式下两个配置错误的接入点之间出现单边 WDS 链路。但是，启用 WPA 的非 mesh 模式仍存在其他问题（例如配置不匹配时不断尝试重新连接），而 mesh WDS 模式可以解决这些问题。

通常情况下，受 WPA 保护的 WDS 链路两端接入点上的 WPA 属性必须匹配。这些属性包括 `authentication-types`、`unicast-ciphers` 和 `group-ciphers`。在非 mesh WDS 模式下，两台设备上的这些属性需要具有相同的值。在 mesh WDS 模式下，每个接入点都必须支持将另一个接入点作为客户端。

RADIUS MAC 认证和其他 RADIUS 服务可用于 WDS 链路。但是，只有一个接入点与 RADIUS 服务器交互；另一个接入点作为客户端运行。

RouterOS 对 *eap-tls* EAP 方法的实现非常适合用于 WDS 链路加密。`tls-mode=no-certificates` 无需额外配置，即可提供强加密。

**WDS and WEP:**

在使用 WEP 加密的 WDS 链路中，该 WDS 链路安全配置文件中的 `mode`、`static-sta-private-key` 和 `static-sta-private-algo` 参数在两个接入点上必须取相同的值。

#### 连接列表中的安全配置文件与接入点匹配 {#security-profile-and-access-point-matching-in-the-connect-list}

客户端使用连接列表规则中的 `security-profile` 属性，仅匹配支持所需安全设置的接入点：

- `mode=static-keys-required` 和 `mode=static-keys-optional` 仅匹配接口安全配置文件中具有相同 `mode` 的接入点。
- 使用 `mode=dynamic-keys` 时，只要 `authentication-types`、`unicast-ciphers` 和 `group-ciphers` 中各自至少有一项是接入点所通告的值，该连接列表条目即匹配。

## 虚拟接口 {#virtual-interfaces}

### Virtual AP

虚拟接入点是 `/interface/wireless` 菜单中的一个 `add`，其 `master-interface` 设置为该虚拟接入点所使用的物理接口。它拥有自己的 SSID 和安全配置文件，默认模式为 `ap-bridge`。如果主接口处于 station 模式，则虚拟 AP 仅在主接口连接时工作。

仅当主接口处于 `ap-bridge`、`bridge`、`station` 或 `wds-slave` 模式时，虚拟 AP 才能工作。它仅适用于 802.11 协议；Nv2 不支持虚拟接口。

虚拟 AP 可将不同类型用户的接入隔离开。你可以分配不同的带宽限制和密码短语，并告知用户应连接到哪个网络。在无线客户端看来，虚拟 AP 显示为不同的 SSID 和不同的设备（它拥有自己的 MAC 地址）。例如，QuickSet 会将虚拟 AP 用于访客网络。

要创建虚拟 AP，请先创建其安全配置文件：

```ros
/interface/wireless/security-profiles
add name=guests mode=dynamic-keys authentication-types=wpa2-psk \
    wpa2-pre-shared-key=change-this-guest-passphrase
/interface/wireless
add master-interface=wlan1 name=wlan1-guests ssid=guests \
    security-profile=guests disabled=no
```

[无线网络上的 VLAN](/docs/wireless/abgn/vlans-on-wireless) 会将虚拟 AP 置于其自身的 VLAN 中。

:::note
每个物理接口最多可创建 127 个虚拟接口。不建议创建超过 30 个，因为性能会开始下降。
:::

### 虚拟客户端 {#virtual-clients}

也可以创建虚拟客户端，使同一物理接口上同时存在 AP 和客户端。这样仅使用一个射频即可搭建中继器。配置与上文相同，但模式设为 `station`，且安全配置文件必须与其连接的接入点匹配：

```ros
/interface/wireless
add mode=station master-interface=wlan1 name=wlan1-uplink \
    ssid=where-to-connect security-profile=your-profile
```

`setup-repeater`（请参阅“中继器”）可通过一条命令完成此类设置。

:::note
虚拟接口始终使用主接口的频率。如果主接口自动选择频率，则虚拟接口使用主接口所选定的频率。
:::

## Sniffer

**Sub-menu:** `/interface/wireless/sniffer`

无线嗅探器捕获帧，包括射频头、802.11 报头和其他无线相关信息。它可将这些帧保存在内存中、保存到文件中，或以流式方式发送到服务器。相关设置位于 [`sniffer` CLI 参考](/docs/cli-reference/interface/wireless/sniffer)。

:::note
启用 `multiple-channels=yes` 时，嗅探器使用接口 `scan-list` 中的信道。使用 `/interface/wireless/info/scan-list` 检查这些信道。
:::

### Packets

**Sub-menu:** `/interface/wireless/sniffer/packet`

此子菜单显示捕获的数据包。

## Scan

`scan` 命令显示接口扫描列表频率范围内的接入点。未设置 `background=yes` 的扫描会停止接口运行：扫描期间无线链路断开。后台扫描在接口运行时执行，不会断开链路。后台扫描仅适用于 802.11 无线协议。

扫描会持续进行，直到你将其停止。`rounds` 设置使扫描按指定次数遍历扫描列表，例如在脚本中。单轮扫描：

```ros
/interface/wireless/scan wlan1 rounds=1
```

`save-file` 选项将结果保存到文件中，以便后续分析，例如从脚本或调度器中运行。与 `rounds` 配合使用时，还可获取远程无线客户端的扫描结果：该命令会断开无线链路、扫描扫描列表、将结果保存到文件，随后结束扫描并重新连接链路。请在客户端的脚本或调度器中运行该命令，因为用于访问客户端的链路在扫描期间会中断：

```ros
/interface/wireless/scan wlan1 rounds=1 save-file=scan1
```

要在后台扫描，请添加 `background=yes`：

```ros
/interface/wireless/scan wlan1 background=yes
```

后台扫描在以下条件下可用：

- 无线接口已启用。
- 处于 AP 模式的接口使用 802.11 协议运行，且位于固定信道（信道选择和初始雷达检测已完成）。
- 处于 station 模式的接口已连接到使用 802.11 协议的接入点。

扫描同样适用于虚拟无线接口，但存在以下限制：

- 虚拟接口及其主接口必须固定在一个信道上（主 AP 正在运行，或主 station 已连接到某个 AP）。
- 扫描仅覆盖主接口所在的信道。
- `background=yes|no` 没有区别：在虚拟接口上，扫描不会断开客户端或 AP，因此始终是后台扫描。

## Snooper

snooper 用于监测扫描列表中的频率，并显示哪些设备正在使用各个频率。它可在控制台和 WinBox 中使用。

**Sub-menu:** `/interface/wireless/snooper`

![wlan1 interface window with the Wireless Snooper and Snooper buttons highlighted](/img/4f1988b92537fbed.webp)

![Wireless Snooper window listing frequencies, networks and stations with signal and traffic share](/img/fd8ec072bb88c200.webp)

### 设置 {#settings}

snooper 的设置项为 `multiple-channels`（默认 `yes`）、`channel-time`（默认 `200ms`）和 `receive-errors`（默认 `no`）。

![Wireless Snooper Settings with Multiple Channels selected and Channel Time 200 ms](/img/e9bdf175bc8c36cd.webp)

## 频谱扫描 {#spectral-scan}

请参阅单独的页面 [Spectral scan](/docs/wireless/abgn/spectral-scan)。

## WDS

**Sub-menu:** `/interface/wireless/wds`

WDS 接口是从一个接入点到另一个接入点（或到处于 `station-wds` 模式的站点）的点对点链路，其自身具有用于透明网桥的 MAC 地址处理机制。主接口的 `wds-mode` 设置决定链路的创建方式：仅通过此菜单中的静态条目创建（`static`、`static-mesh`），或在另一台设备连接时动态创建（`dynamic`、`dynamic-mesh`）。静态 WDS 接口用于设置 `master-interface` 和 `wds-address` 中的远端 MAC 地址。`wds-default-bridge` 会在 WDS 接口启用时将其添加到网桥（或 mesh）中。相关设置位于 [`wds` CLI 参考](/docs/cli-reference/interface/wireless/wds)，[HWMP+ mesh](/docs/wireless/abgn/hwmpplus-mesh) 中提供了一个示例。

## WPS

无线接口同时支持 WPS 服务器和 WPS 客户端。

### WPS server

WPS 服务器使支持 WPS 的无线客户端能够连接到受预共享密钥保护的接入点，而无需在客户端输入密钥。

无线接口的 `wps-mode` 设置启用 WPS 服务器：

```ros
/interface/wireless/set wlan1 wps-mode=push-button
```

`wps-mode` 具有以下选项：

- `disabled`。
- `push-button` - 通过按下板卡上的物理按钮激活 WPS（少数板卡在外壳或标签上标有此类按钮）。
- `push-button-5s` - 该设置的另一个值；请参阅 [`/interface/wireless` CLI 参考](/docs/wireless/abgn/docs/cli-reference/interface/wireless)。
- `push-button-virtual-only` - 通过 RouterOS 无线接口菜单中的“WPS Accept”按钮或 `/interface/wireless/wps-push-button` 命令激活 WPS。

物理按钮或虚拟按钮在 AP 上启用 WPS。如果客户端在 2 分钟内未启动 WPS 流程，AP 将停止接受 WPS。

WPS 服务器在少数带有物理 WPS 按钮（例如 hAP lite、hAP、hAP ac lite、hAP ac 和 mAP lite）的板卡上默认启用。

WPS 服务器仅在 AP 接口使用预共享密钥认证类型时工作。否则日志会显示 `pre-shared key authentication not enabled, disable WPS`。虚拟 AP 接口也可以使用 WPS。

### WPS client

WPS 客户端从已启用 WPS 的接入点获取预共享密钥配置。按下接入点上的 WPS 按钮，然后运行客户端：

```ros
/interface/wireless/wps-client wlan1
```

该命令显示其从接入点接收到的内容：

```text
          status: disconnected, success
            ssid: Home
     mac-address: 02:00:00:00:30:01
      passphrase: change-this-passphrase
  authentication: wpa2-psk
      encryption: aes-ccm
```

`wps-client` 命令的其他设置：

- `create-profile` - 根据接收到的安全信息，使用指定名称创建安全配置文件，并将无线接口设置为使用该配置文件。
- `ssid` - 仅从使用该 SSID 的接入点获取 WPS 信息。
- `mac-address` - 仅从使用该 MAC 地址的接入点获取 WPS 信息。

## Repeater

无线中继器从接入点接收信号，并在同一物理接口上为本地客户端转发该信号。这会扩展无线网络。`setup-repeater` 命令将接口配置为以站点身份连接到接入点，创建具有相同 SSID 的虚拟 AP，创建网桥并将两个接口都添加到该网桥中。

如果接入点**支持按键式 WPS**，请按下其 WPS 按钮并运行：

```ros
/interface/wireless/setup-repeater wlan1
```

`setup-repeater` 执行以下操作：

- 搜索已启用 WPS 的接入点。
- 从接入点获取 SSID、密钥和信道。
- 重置主接口的配置（与 `reset-configuration` 相同）。
- 移除为该主接口的虚拟接口添加的所有网桥端口，以免留下悬空的网桥端口。
- 移除该主接口的所有虚拟接口。
- 创建名为 `<interface>-<ssid>-repeater` 的安全配置文件。如果该配置文件已存在，则更新其设置。
- 配置主接口。如果接入点支持，模式为 `station-bridge`；否则，如果接入点支持 WDS，模式为 `station-wds`；否则，模式为 `station-pseudobridge`。
- 创建与主接口具有相同 SSID 和安全配置文件的虚拟 AP。
- 如果主接口不在网桥中，则创建新网桥并将主接口添加到其中。
- 将虚拟 AP 添加到主接口的网桥。

如果接入点**不支持 WPS**，请使用以下参数提供设置：

- `address` - 接入点的 MAC 地址（可选）。
- `ssid` - 接入点的 SSID（可选）。
- `passphrase` - 接入点的密钥。提供口令时，命令仅扫描接入点，并根据信标信息和该口令创建安全配置文件。不提供口令时，命令使用 WPS 获取口令。

例如，当接入点既不接受此软件包中的 `station-bridge` 也不接受 WDS 时（`wifi` 接入点即如此），`setup-repeater wlan2 ssid=Home passphrase=...` 会将 `wlan2` 设置为 `station-pseudobridge`，并创建虚拟 AP `wlan3`、安全配置文件 `wlan2-Home-repeater` 和网桥 `bridge1`。

## Roaming

### 站点漫游 {#station-roaming}

站点漫游仅适用于 802.11 无线协议，且仅在站点模式下可用，并需设置 `station-roaming=enabled`。当 RouterOS 无线客户端使用 802.11 协议连接到 AP 时，它会定期执行后台扫描。当后台扫描发现信号更好的 AP 时，客户端会尝试漫游到该 AP。信号变差时，后台扫描间隔会缩短；信号变好时，间隔会延长。

## VLAN tagging

**Sub-menu:** `/interface/wireless`

VLAN 标记用于在接入点的以太网侧分隔虚拟 AP 的流量；该接入点将其无线接口与以太网桥接，例如“management”和“guest”网络。

通过 `vlan-mode=use-tag` 和 `vlan-id` 将 VLAN 分配给无线接口。来自无线客户端的流量在网桥中获得此标签，并且只有带此标签的流量才会以未打标签的形式通过无线接口发送出去。虚拟 AP 需要 802.11 协议；Nv2 不支持虚拟 AP。`use-service-tag` 使用 802.1ad 标签而不是 802.1Q。[无线接口上的 VLAN](/docs/wireless/abgn/vlans-on-wireless) 提供了包含网桥 VLAN 过滤的完整示例。

RADIUS 服务器可在用户向网络进行身份验证时，使用 [RADIUS 属性](/docs/authentication-authorization-accounting/radius) 将用户或用户组分配到 VLAN。

### VLAN 标签覆盖 {#vlan-tag-override}

访问列表规则或 RADIUS 属性可针对单个客户端覆盖接口的 VLAN。使用此访问列表规则时，客户端 `02:00:00:00:30:01` 连接到 `wlan2` 的 SSID，但其流量使用 VLAN 222，而不是 `wlan2` 的 VLAN：

```ros
/interface/wireless/access-list
add mac-address=02:00:00:00:30:01 interface=wlan2 vlan-mode=use-tag \
    vlan-id=222
```

使用网桥 VLAN 过滤时，还应将 `wlan2` 添加为 VLAN 222 的标记端口。

这样即使在同一接口上，也能在无线客户端之间隔离流量，但请谨慎使用：只会发送接口 VLAN 的广播和多播流量。如果其他（被覆盖的）VLAN 也需要广播和多播，请使用 `multicast-helper=full`：它会将每个多播数据包转换为单播，然后仅发送给 VLAN ID 匹配的客户端。

## WinBox

[WinBox](/docs/management-tools/winbox) 在 Wireless 窗口中显示无线菜单。

:::note
Current Tx Power 显示特定数据速率下使用的发射功率。Atheros 802.11ac 芯片（例如 QCA98xx）不支持该功能。
:::

## Interworking 域 {#interworking-realms}

包括 `realms-raw` 设置在内的 Interworking 配置文件说明请参阅 [Interworking Profiles](/docs/wireless/abgn/interworking-profiles) 页面。

## 迁移说明 {#migration-notes}

以下术语和打包方式在较旧的 RouterOS 版本中发生了变化。此处仅作为参考，供迁移非常旧的配置时使用——在当前 RouterOS 中，这些都不需要采取任何操作。

- **Superchannel / `frequency-mode`。** `superchannel` 频率模式此前称为 *Custom Frequency Upgrade*，并需要特殊许可证密钥。现在所有安装均可使用，无需密钥。
- **无线驱动软件包。** 较旧的 RouterOS 版本将无线功能拆分到单独的 `wireless-rep`、`wireless-cm2` 和 `wireless-fp` 软件包中。现在这些功能已整合到单个 `wireless` 软件包中，因此曾需要上述某个软件包的功能——虚拟客户端、后台扫描、WPS 客户端、RADIUS VLAN 分配和 `scan-list` 步进选项——现已成为标准 `wireless` 软件包的一部分。
