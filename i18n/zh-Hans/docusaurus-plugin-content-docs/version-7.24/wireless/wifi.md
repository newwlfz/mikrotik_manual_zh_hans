---
title: "Wi-Fi 6 / 7 (802.11ax/be)"
description: 'This page introduces the WiFi configuration menu in RouterOS, covering basic setup for password-protected and OWE transition mode access points. It explains configuration profiles, security settings, and includes examples for resetting configurations.'
tags:
  - 'wifi'
  - 'configuration-profiles'
  - 'access-lists'
source: https://manual.mikrotik.com/docs/7.24/wireless/wifi
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T08:08:18.642Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍 MikroTik **Wi-Fi 6 / 6E / 7 (802.11ax/be)** 设备，这些设备均通过共享的 **`/interface/wifi`** 菜单进行配置。设备需要哪个驱动包取决于其无线芯片组和标准。同一菜单也涵盖运行 **`wifi-qcom-ac`** 包的 **Wi-Fi 5 (802.11ac)** 设备。

:::tip[这一节适合我的设备吗？]
凡是运行以下任一驱动包的设备，都会使用此菜单（以及本手册）：

| 驱动包 | 设备 | 示例 |
| :-- | :-- | :-- |
| `wifi-qcom` | Wi-Fi 6 / 6E (Qualcomm) | wAP ax, cAP ax, hAP ax³ |
| `wifi-qcom-be` | Wi-Fi 7 (Qualcomm) | hAP be3 media |
| `wifi-mediatek` | Wi-Fi 6 / 7 (MediaTek) | hAP ax S, hAP be lite |
| `wifi-qcom-ac` | Wi-Fi 5 / 802.11ac (Qualcomm) | 请参阅 [Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac) |

标准通常体现在型号名称中：Wi-Fi 6 为 **ax**，Wi-Fi 7 为 **be**。对于 `wifi-qcom-ac` 设备，请参阅 [Wi-Fi 5 (802.11ac)](/docs/wireless/wifi-ac)，以确认你的设备应使用此菜单还是旧版 `/interface/wireless` 菜单。

如果你的设备使用的是旧版 `/interface/wireless` 菜单，请参阅 [802.11 a/b/g/n](/docs/wireless/abgn)。
:::

:::note
在 7.13 之前的 RouterOS 版本中，此菜单属于名为 `wifiwave2` 的独立包。
:::

## 入门 {#getting-started}

初次使用这类设备？请先阅读面向任务的指南，然后使用本页下方的属性参考进行各项设置：

- [Configuring a standalone access point](/docs/wireless/wifi/configuring-standalone-access-point)
- [Configuring a repeater](/docs/wireless/wifi/configuring-repeater)
- [Configuring outdoor CPE-to-AP links](/docs/wireless/wifi/configuring-outdoor-cpe-to-ap-links)
- [Interworking (802.11u / Hotspot 2.0) for WiFi6](/docs/wireless/wifi/interworking-for-wifi6)
- [Centralized management with WiFi CAPsMAN](/docs/wireless/capsman)

## WiFi 术语 {#wifi-terminology}

继续之前，先熟悉一下理解该菜单运行方式所需的重要术语。这些术语将在全文使用。

- **Profile**：指在以下某个 WiFi 子菜单下创建的配置预设：**aaa**、**channel**、**security**、**datapath** 或 **interworking**。
- **Configuration profile**：在 `/interface/wifi/configuration` 下定义的配置预设，可引用多个 profile。
- **Station**：无线客户端。

## 基础配置 {#basic-configuration}

### 受密码保护的基础 AP {#basic-password-protected-ap}

```ros
/interface/wifi
set wifi1 disabled=no configuration.country=Latvia configuration.ssid=MikroTik security.authentication-types=wpa2-psk,wpa3-psk security.passphrase=8-63_characters
```

### 使用 OWE 过渡模式的开放 AP {#open-ap-with-owe-transition-mode}

机会性无线加密（OWE）允许创建无需知晓密码即可连接的无线网络，同时仍可提供流量加密和管理帧保护。它是对普通开放接入点的改进。

但是，由于网络无法同时处于加密和未加密状态，因此需要两个独立的接口配置，才能为不支持 OWE 的旧设备提供连接，并让支持 OWE 的设备享受 OWE 带来的优势。

这种配置称为 OWE 过渡模式。

```ros
/interface/wifi
add master-interface=wifi1 name=wifi1_owe configuration.ssid=MikroTik_OWE security.authentication-types=owe security.owe-transition-interface=wifi1 configuration.hide-ssid=yes
set wifi1 configuration.country=Latvia configuration.ssid=MikroTik security.authentication-types="" security.owe-transition-interface=wifi1_owe
enable wifi1,wifi1_owe
```

使用这种设置时，AP 将广播两个 SSID → 可见的 `MikroTik` SSID 应具有“未加密”访问权限（适用于不支持 OWE 的旧设备），而隐藏的 SSID `MikroTik_OWE` 应具有“OWE”安全性（无密码保护，但已加密）。客户端设备不会（在客户端的 WiFi 列表中）看到隐藏的 `MikroTik_OWE` SSID，不过，可见的 `MikroTik` SSID 的信标数据包会使用（信标数据包中的）“OWE Transition mode”参数，改为通告指向隐藏 `MikroTik_OWE` 网络的链路。因此，客户端设备应优先通过 `owe-transition-interface` 设置连接到“OWE”网络。

支持 OWE 的客户端设备会优先选择 OWE 接口。如果在注册表中看不到任何与常规开放 AP 关联的设备，则建议从运行过渡模式配置转为使用单个 OWE 加密接口：

```ros
/interface/wifi
set wifi1 configuration.country=Latvia configuration.ssid=MikroTik_OWE security.authentication-types=owe
```

:::info
802.11r（快速漫游）在 OWE 网络上无法正常工作。
:::

### 重置配置 {#resetting-configuration}

使用 'reset' 命令可以重置 WiFi 接口配置。

```ros
/interface/wifi/reset wifi1
```

使用 'reset-mac-address' 命令可将物理接口的 MAC 地址重置为默认值。

```ros
/interface/wifi/reset-mac-address wifi1
```

## 配置方案 {#configuration-profiles}

WiFi 的新增功能之一是配置方案。你可以根据需要创建各种预设，并将其分配给接口。WiFi 的配置设置会按照本页末尾列出的参数节（**aaa**、**channel**、**configuration**、**datapath**、**interworking** 和 **security**）分组到 **profiles** 中，随后可分配给接口。**Configuration** **profiles** 可以包含其他配置方案，也可以包含来自其他类别的单独参数。

这种可选的灵活性旨在让每位用户以最适合自己的方式安排配置，但这也意味着同一参数在配置的不同部分中可能被赋予不同的值。

以下优先级决定使用哪个值：

1. 接口设置中的值。
2. 分配给接口的配置文件中的值。
3. 分配给接口的配置方案中的值。
4. 分配给配置方案的配置文件中的值（该配置方案又分配给接口）。

如果任何时候无法确定接口将使用哪个参数值，可以执行“/interface/wifi/print detail”。该 print 命令将显示接口将具有的所有值，包括继承的值。

要仅查看直接在接口上配置的值，而不显示继承的值，请使用“/interface/wifi/print config”。

有关配置方案用法的示例，请参阅以下内容（双频家用 AP 示例）：

```ros
# Creating a security profile, which will be common for both interfaces
/interface/wifi/security
add name=common-auth authentication-types=wpa2-psk,wpa3-psk passphrase="diceware makes good passwords" wps=disable
# Creating a common configuration profile and linking the security profile to it
/interface/wifi/configuration
add name=common-conf ssid=MikroTik country=Latvia security=common-auth
# Creating separate channel configurations for each band
/interface/wifi/channel
add name=ch-2ghz frequency=2412,2432,2472 width=20mhz
add name=ch-5ghz frequency=5180,5260,5500 width=20/40/80mhz
# Assigning to each interface the common profile as well as band-specific channel profile, in case of "no supported channels" message on interfaces, make sure that correct (channel) configuration is applied to each.
set wifi1 channel=ch-5ghz configuration=common-conf disabled=no
set wifi2 channel=ch-2ghz configuration=common-conf disabled=no

#"print detail" will show all values that the interface will use, including inherited ones
[admin@c52i] > /interface/wifi/print detail 
Flags: M - master; D - dynamic; B - bound; X - disabled, I - inactive, R - running 
 0 M B  default-name="wifi1" name="wifi1" l2mtu=1560 mac-address=18:FD:74:AF:F4:28 arp-timeout=auto radio-mac=18:FD:74:AF:F4:28 configuration=common-conf 
        configuration.mode=ap .ssid="MikroTik" .country=Latvia 
        security.authentication-types=wpa2-psk,wpa3-psk .passphrase="diceware makes good passwords" .wps=disable 
        channel=ch-5ghz 
        channel.frequency=5180,5260,5500 .width=20/40/80mhz 

 1 M B  default-name="wifi2" name="wifi2" l2mtu=1560 mac-address=18:FD:74:AF:F4:29 arp-timeout=auto radio-mac=18:FD:74:AF:F4:29 configuration=common-conf 
        configuration.mode=ap .ssid="MikroTik" .country=Latvia 
        security.authentication-types=wpa2-psk,wpa3-psk .passphrase="diceware makes good passwords" .wps=disable 
        channel=ch-2ghz 
        channel.frequency=2412,2432,2472 .width=20mhz 
#using "print detail config" will show only the values that were directly configured on the interface
[admin@c52i] > /interface/wifi/print detail config  
Flags: M - master; D - dynamic; B - bound; X - disabled, I - inactive, R - running 
 0 M B  default-name="wifi1" name="wifi1" l2mtu=1560 mac-address=18:FD:74:AF:F4:28 arp-timeout=auto radio-mac=18:FD:74:AF:F4:28 configuration=common-conf 
        configuration.mode=ap 
        channel=ch-5ghz 

 1 M B  default-name="wifi2" name="wifi2" l2mtu=1560 mac-address=18:FD:74:AF:F4:29 arp-timeout=auto radio-mac=18:FD:74:AF:F4:29 configuration=common-conf 
        configuration.mode=ap 
        channel=ch-2ghz 
```

:::info
`print detail` 和 `print detail config` 也可用于 `/interface/wifi/configuration`，其工作方式与在 `/interface/wifi/` 菜单中相同。
:::

## Network

`/interface/wifi/network` 菜单将 SSID、安全、datapath 和无线设置整合到一个配置实体中。网络会应用于与其 `labels` 匹配的 WiFi 接口。如果未指定 `labels`，则网络配置将应用于所有接口。

有关网络配置用法的示例，请参阅以下内容：

```ros
# Creating a network preset with SSID, security and datapath settings, which gets applied to all available interfaces
/interface/wifi/network
add ssid=MikroTik mode=ap security.authentication-types=wpa2-psk,wpa3-psk security.passphrase="strong_password" datapath.bridge=bridge1 disabled=no

# Create a network radio preset, which gets applied to the whole radio.
/interface/wifi/network/radio
add configuration.country=Latvia
```

启用 Multi-Link Operation (MLO) 的示例：

```ros
/interface/wifi/network
add datapath.bridge=bridge1 disabled=no mlo=yes mode=ap security.authentication-types=wpa3-psk ssid="MikroTik" security.passphrase="strong_password"
```

| 属性 | 描述 |
| :-- | :-- |
| **mlo**（*no* \| *yes*；默认：**yes**） | 为 Wi-Fi 7 启用多链路操作。 |
| **labels**（*逗号分隔的字符串*） | 在匹配任一指定标签的射频上启用该网络配置。 |
| **ssid**（*字符串*） | 无线网络名称（ESSID）。 |
| **mode**（*ap* \| *station* \| *station-bridge* \| *station-pseudobridge*；默认：**ap**） | 接口工作模式。 |
| **disabled**（*no* \| *yes*；默认：**no**） | 该网络是否已禁用。 |

所有安全、身份验证和加密参数（passphrase、WPA3/SAE、EAP 等）共用[安全属性](#security-properties)中描述的相同属性。数据路径参数（bridge、VLAN、客户端隔离、流量处理）遵循[数据路径属性](#datapath-properties)。

### 网络射频属性 {#network-radio-properties}

`/interface/wifi/network/radio` 下的各射频设置：

| 属性 | 描述 |
| :-- | :-- |
| **labels** (*object*) | 按指定的标签将无线电配置与物理无线电匹配。 |
| **extra-labels** (*multi string*) | 用于匹配的附加标签，是对主 `labels` 字段的扩展。 |
| **disabled** (*no* \| *yes; default: **no***) | 该无线电条目是否被禁用。 |

无线电参数（country、band、frequency、width、chains、power 等）使用 [Channel Properties](#channel-properties) 和 [Configuration Properties](#configuration-properties) 中所述的相同属性。

## 访问列表 {#access-list}

访问列表提供多种过滤和管理无线连接的方式。

RouterOS 会检查每个新连接，判断其参数是否与任一访问列表规则中指定的参数匹配。

规则按其在列表中的顺序依次检查。每个连接仅应用第一条匹配规则中指定的管理操作。

已被某条访问列表规则接受的连接会被定期检查，确认其是否仍处于允许的 **time、days** 和 **signal-range** 范围内。若不符合，连接将被终止。

:::warning
编写拒绝客户端的访问列表规则时请务必小心。客户端设备在被 AP 反复拒绝后，可能会开始避开该 AP。对于 wifi-qcom-ac 接口的客户端，如果未先为该接口配置 pvid 值，则无法通过访问列表设置 VLAN ID。
:::

访问列表有两类参数：[过滤](#access-list-1)和[动作](#access-list-1)。过滤属性仅用于匹配客户端，即该访问列表规则应应用于哪些客户端。动作参数可以更改该特定客户端的连接参数，并可能用访问列表规则中指定的参数覆盖其默认连接参数。

### MAC 地址认证 {#mac-address-authentication}

通过 **query-radius** 动作实现，MAC 地址认证是一种使用 RADIUS 服务器实现客户端 MAC 地址集中式白名单的方式。

当客户端设备尝试关联到 AP 时，如果该 AP 配置为执行 MAC 地址认证，AP 会将设备的 MAC 地址作为用户名、空密码，向 RADIUS 服务器发送 access-request 消息。如果 RADIUS 服务器对此类请求返回 access-accept，则 AP 继续执行该接口所配置的常规认证流程（passphrase 或 EAP 认证）。

### 访问规则示例 {#access-rule-examples}

仅在营业时间接受附近设备连接到访客网络：

```ros
/interface/wifi/access-list/print detail
Flags: X - disabled 
 0   signal-range=-60..0 allow-signal-out-of-range=5m ssid-regexp="MikroTik Guest" time=7h-19h days=mon,tue,wed,thu,fri action=accept

 1   ssid-regexp="MikroTik Guest" action=reject 
```

拒绝来自 locally-administered（'anonymous'/'randomized'）MAC 地址的连接：

```ros
/interface/wifi/access-list/print detail
Flags: X - disabled
 0   mac-address=02:00:00:00:00:00 mac-address-mask=02:00:00:00:00:00 action=reject
```

为特定客户端分配不同的 passphrase 会很有用：如果需要为客户端提供无线接入，但不想共享无线密码，或者不想创建单独的 SSID。当匹配的客户端连接到该网络时，访问列表会让该客户端使用不同的密码，而不是使用接口配置中定义的密码。只需确保该特定客户端不会被更通用的访问列表规则优先匹配。

或者拒绝所有未知 MAC 地址，可以作为最终规则添加到访问列表末尾。 - 如果只想允许特定客户端接入网络，请务必在 access-list 末尾也添加一条 reject 规则，因为默认情况下不存在隐式 reject 规则。

```ros
/interface/wifi/access-list
add action=accept disabled=no mac-address=22:F9:70:E5:D2:8E interface=wifi1 passphrase=StrongPassword
```

## 频率扫描 {#frequency-scan}

`/interface/wifi/frequency-scan wifi1` 命令可提供有关可用信道上 RF 条件的信息，这些信息可通过运行 frequency-scan 命令获得。该命令用于估算频谱使用情况，有助于找到较不拥挤的频率。

![](/img/b57fb1af479c697c.png)

:::info
运行频率扫描将断开所有已连接的客户端；如果接口处于 station 模式，则会断开与 AP 的连接。
:::

## 扫描命令 {#scan-command}

`/interface/wifi/scan` 命令会扫描接入点，并输出检测到的所有 AP 的信息。它不会显示每个信道的频率占用情况，但会列出所有正在发送信号的接入点。可以使用“connect”按钮连接到指定的 AP。

The scan command takes all the same parameters as the frequency-scan command.
![](/img/296804ab8faca3df.png)

## Sniffer

sniffer 命令会在无线接口上启用监控模式。这会将接口变为所有 WiFi 传输的被动接收器。
该命令会持续输出接收到的数据包信息，并可将其本地保存为 pcap 文件，或使用 TZSP 协议进行流式传输。

sniffer 将在所选接口配置的信道上运行。

![](/img/0ecc1c29a0286bab.png)

## 频谱扫描 {#spectral-scan}

频谱扫描可扫描 WiFi 接口支持的频率，并直接在控制台中绘制这些频率。

:::info
Spectral scan 仅受 wifi-qcom 驱动支持；wifi-qcom-ac 驱动不支持。
:::

```ros
/interface/wifi/spectral-scan <wifiinterface name> range=
```

![](/img/cb53652d1a12ce6b.png)

该命令持续监控频谱数据。此命令使用与 `spectral-history` 相同的数据源，并共享许多参数。

要使用 spectral scan，必须使用 `range=` 属性。

每一行显示一个频谱图区块 -- 频率、幅度（dBm）、峰值和字符图形条。条形图用 ':' 字符显示功率值，用 '.' 字符显示平均峰值保持。

`data` - min/max/avg，默认情况下使用平均值。大多数场景下应使用平均值，但在某些情况下，“min” 可用于检查是否存在持续输出恒定信号的频率。Max 表示扫描区间内检测到的最强信号，类似于峰值。  
`duration` - 在指定时间后终止命令。默认值为无限期；  
`freeze-frame-interval` - 更新命令输出的时间间隔  
`interval` - 更新主数据值（而非峰值）的间隔  
`peak-mode` - avg/max/disabled - 峰值反映 peak-hold-duration 期间的最强信号。默认使用 “avg”。它是在 “peak-hold-duration” 期间内 max 值的平均值。如果使用 “max”，则显示最高值，直到下一次 “peak-hold-duration” 更新。  
`peak-hold-duration` - 更改 peak-mode 使用的峰值保持时长，默认 5 秒。  
`range` - 扫描特定范围，必填；  
`resolution` - 频谱扫描的频率步进  
`show-interference` - yes/no

已分类干扰的可能类型：

- 微波炉（`MWO`）。
- 连续波（`CW`）。
- WLAN（宽带）（`WIFI`）。
- 无绳电话 2.4（`CORDLESS24`）。
- 无绳电话 5（`CORDLESS5`）。
- 蓝牙（`BLUETOOTH`）。
- 跳频扩频（`FHSS`）。

## 频谱历史 {#spectral-history}

```ros
/interface/wifi/spectral-history <wifi interface name> range=
```

![](/img/407c01ab7a981996.png)

绘制频谱图。落在不同范围内的功率值会以不同颜色的字符打印，且字符的前景色和背景色相同，因此可以复制并粘贴该命令的终端输出。

`data` - min/max/avg，默认情况下对数据使用 average。多数场景应使用 average，但在某些情况下，“min”可用于检查是否存在其上具有恒定信号输出的频率。Max 将显示检测到的最强信号，而不是平均信号。  
`interv` - 更新数据值的间隔；  
`interval` - 打印频谱图行的间隔；  
`duration` - 在指定时间后终止命令。默认值为无限期；  
`range` - 扫描特定范围，必填；  
`resolution` - 频率步长；  
`show-interference` - yes/no

已分类干扰的可能类型：

- 微波炉（`O`）。
- 连续波（`C`）。
- WLAN（宽带）（`W`）。
- 无绳电话 2.4（`T`）。
- 无绳电话 5（`T`）。
- Bluetooth（`BB`）。
- 跳频扩频（`F`）。

## WPS

### WPS 客户端 {#wps-client}

The wps-client command enables obtaining authentication information from a WPS-enabled AP.

```ros
/interface/wifi/wps-client/wifi1
```

### WPS 服务器 {#wps-server}

执行以下命令，可使 AP 在 2 分钟内接受客户端设备的 WPS 认证。

```ros
/interface/wifi/wps-push-button wifi1
```

## Radios

运行 `/interface/wifi/radio/print detail` 命令可获取每个 radio 的能力信息。查看接口支持哪些频段以及可选择哪些信道会很有用。应用于接口的国家/地区配置文件会影响结果。

```ros
/interface/wifi/radio/print detail 
Flags: L - local 
 0 L radio-mac=48:A9:8A:0B:F7:4A phy-id=0 tx-chains=0,1 rx-chains=0,1 
     bands=5ghz-a:20mhz,5ghz-n:20mhz,20/40mhz,5ghz-ac:20mhz,20/40mhz,20/40/80mhz,5ghz-ax:20mhz,
      20/40mhz,20/40/80mhz 
     ciphers=tkip,ccmp,gcmp,ccmp-256,gcmp-256,cmac,gmac,cmac-256,gmac-256 countries=all 
     5g-channels=5180,5200,5220,5240,5260,5280,5300,5320,5500,5520,5540,5560,5580,5600,5620,5640,5660,
            5680,5700,5720,5745,5765,5785,5805,5825 
     max-vlans=128 max-interfaces=16 max-station-interfaces=3 max-peers=120 hw-type="QCA6018" 
     hw-caps=sniffer interface=wifi1 current-country=Latvia 
     current-channels=5180/a,5180/n,5180/n/Ce,5180/ac,5180/ac/Ce,5180/ac/Ceee,5180/ax,5180/ax/Ce,
                 5180/ax/Ceee,5200/a,5200/n,5200/n/eC,5200/ac,5200/ac/eC,5200/ac/eCee,5200/ax...
                 ...5680/n/eC,5680/ac,5680/ac/eC,5680/ax,5680/ax/eC,5700/a,5700/n,5700/ac,5700/ax 
     current-gopclasses=115,116,128,117,118,119,120,121,122,123 current-max-reg-power=30 
```

虽然 Radio 信息提供了有关所支持信道宽度的信息，但也可以从产品页面推断出该信息。为此，需要检查以下参数：**链数**、**最大数据速率**。了解这些参数后，需要查看调制与编码策略（MCS）表，例如：[https://mcsindex.com/](https://mcsindex.com/)。

以 hAP ax <sup>2</sup> 为例，可以看到链数为 2，而在 MCS 表中的最大数据速率为 1200 - 1201。在 MCS 表中，需要找到 2 个空间流（链）对应的条目以及相应的数据速率，在本例中这表明 80MHz 是所支持的最大信道宽度。

## 注册表 {#registration-table}

`/interface/wifi/registration-table/` 显示已连接的无线客户端列表及其详细信息。

![](/img/0a33a5fa049e4b23.png)

### De-authentication

可通过从注册表中移除无线对端来手动取消其认证（强制重新关联）。

```ros
/interface/wifi/registration-table/remove [find where mac-address=02:01:02:03:04:05]
```

## WiFi CAPsMAN

新版 WiFi 菜单的 CAPsMAN（Controlled Access Point system Manager，受控接入点系统管理器）可从中央控制器向多台 MikroTik WiFi AP 应用无线设置。详情请参阅专门页面：[WiFi CAPsMAN](/docs/wireless/capsman)。

## 高级示例 {#advanced-examples}

[Enterprise wireless security with User Manager v5](/docs/wireless/user-guides/enterprise-wireless-security-user)

## 替换 'wireless' 软件包 {#replacing-wireless-package}

部分 MikroTik Wi-Fi 5 AP 的接口由 'wireless' 菜单管理，这类设备可将 'wireless' 软件包替换为 'wifi-qcom-ac' 软件包，使接口改由 'wifi' 菜单管理。

操作方法：先卸载 'wireless' 软件包，再安装 'wifi-qcom-**ac**'。

:::info
请注意，"wifi-qcom-ac" 驱动占用的资源要多得多。使用新软件包时可用 RAM 会减少，这一点需留意。
:::

### Compatibility

wifi-qcom-**ac** 软件包包含适用于 IPQ4018/4019 和 QCA9984 无线电的替代驱动程序，使其兼容 WiFi 配置菜单。有关可能的 wifi-qcom-ac/wifi-qcom/wireless 软件包组合，请参阅[此处](/docs)的软件包类型部分。

一般来说，该软件包兼容配备 ARM CPU 的 802.11ac 产品。它不兼容我们任何配备 MIPS CPU 的 802.11ac 产品。

| 兼容性 | 设备 |
| :-- | :-- |
| 兼容 | Audience、Audience LTE kit、Chateau（D53 的所有型号）、hAP ac<sup>2</sup>、hAP ac<sup>3</sup>、cAP ac、cAP XL ac、LDF 5 ac、LHG XL 5 ac、LHG XL 52 ac、NetMetal ac<sup>2</sup>、mANTBox 52 15s、wAP ac（RBwAPG-5HacD2HnD）、SXTsq 5 ac |
| 不兼容 | RB4011iGS+5HacQ2HnD-IN（不支持 2.4GHz 接口）、Cube 60Pro ac（不支持 60GHz 接口）、wAP ac（RBwAPG-5HacT2HnD）以及 **所有其他配备 MIPSBE CPU 的设备** |

### Benefits

- WPA3 认证和 OWE（机会性无线加密）。
- 802.11w 标准管理帧保护。
- 802.11r/k/v。
- MU-MIMO 和波束成形。
- IPQ4019 接口在 2.4GHz 频段的最大数据速率为 400Mb/s。

:::info
这些优势同时适用于 wifi-qcom 和 wifi-qcom-ac 软件包。
:::

### 失去的功能 {#lost-features}

使用与 'wifi' 管理接口兼容的驱动程序运行 802.11ac 产品时，将失去以下值得注意的功能：

- Nstreme 和 Nv2 无线协议。
- 无线设置中的 VLAN 配置（按接口的 VLAN 可在网桥设置中配置）。
- 与 'wireless' 软件包中实现的 station-bridging 的兼容性。Station-bridge 仅在同类型驱动程序之间工作。WiFi 与 WiFi 之间，以及 [Wireless](/docs) 与 Wireless 之间。

## 属性参考 {#property-reference}

### AAA 属性 {#aaa-properties}

此类别中的属性用于配置接入点与 AAA（RADIUS）服务器的交互。

下表中的某些参数以 *format-string* 作为其值。在 *format-string* 中，某些字符按以下方式解释：

| 字符 | 解释 |
| :-- | :-- |
| a | 构成客户端设备 MAC 地址的小写十六进制字符 |
| A | 构成客户端设备 MAC 地址的大写十六进制字符 |
| i | 构成 AP 接口 MAC 地址的小写十六进制字符 |
| I（大写“i”） | 构成 AP 接口 MAC 地址的大写十六进制字符 |
| N | AP 接口的完整名称（例如 'wifi1'） |
| S | 完整的 SSID |

所有其他字符均按原样使用，不作任何解释。示例请参阅默认值。

| 属性 | 说明 |
| :-- | :-- |
| **called-format**（*format-string*；默认：**II-II-II-II-II-II:S**） | AP 发往 RADIUS 服务器的消息中，Called-Station-Id RADIUS 属性值的格式。 |
| **calling-format**（*format-string*；默认：**AA:AA:AA:AA:AA:AA**） | AP 发往 RADIUS 服务器的消息中，Calling-Station-Id RADIUS 属性值的格式。 |
| **interim-update**（*time interval*；默认：**5m**） | 向 RADIUS 服务器发送流量计费中间更新的间隔。 |
| **mac-caching**（*time interval*；默认：**disabled**） | 启用 MAC 地址认证时，缓存 RADIUS 服务器应答的时长。由于 RADIUS 服务器应答延迟相对较高，客户端设备认证可能超时；此设置可解决该问题。 |
| **name**（*string*；默认：**no**） | AAA 配置文件的唯一名称。 |
| **nas-identifier**（*string*） | AP 发往 RADIUS 服务器的消息中，NAS-Identifier 属性的值。默认为设备的主机名（/system/identity）。 |
| **password-format**（*format-string*） | 执行 MAC 地址认证时，用于计算 AP 发往 RADIUS 服务器的消息中 User-Password 属性值的格式。 <br/> 默认值：""（空字符串）。 |
| **username-format**（*format-string*；默认：**AA:AA:AA:AA:AA:AA**） | 执行 MAC 地址认证时，AP 发往 RADIUS 服务器的消息中 User-Name 属性值的格式。 |

### 信道属性 {#channel-properties}

此类属性用于指定所需的无线信道。

| Property | Description |
| :-- | :-- |
| **band** (*2ghz-g* \| *2ghz-n* \| *2ghz-ax*\| *2ghz-be* \| *5ghz-a* \| *5ghz-ac* \| *5ghz-an* \| *5ghz-ax* \| *5ghz-be*\| *6ghz-ax* \| *6ghz-be*) | Frequency band and wireless standard that will be used by the AP. Defaults to newest supported standard. <strong>Note that band support is limited by radio capabilities.</strong><br/> |
| **deprioritize-unii-3-4** (*no* \| *yes*) | Whether to assign lower priority to channels with a control frequency of 5720 or 5825-5885 MHz. These channels are unsupported by some client devices, making their automatic selection undesirable. Defaults to 'yes' in ETSI regulatory domains, elsewhere to 'no'. <br/> |
| **frequency** (*list of numbers or number ranges*) | For an interface in AP mode, specifies frequencies (in MHz) to consider when picking control channel center frequency. <br/> For an interface in station mode, specifies frequencies on which to scan for APs. <br/> Leave unset (default) to consider all frequencies supported by the radio and permitted by the applicable regulatory profile. <br/> The parameter can contain 1 or more comma-separated values of decimal numbers or, optionally, ranges of numbers denoted using the syntax RangeBeginning-RangeEnd:RangeStep <br/> Examples of valid channel.frequency values: <br/><ul><li>2412</li><li>2412,2432,2472</li><li>5180-5240:20,5500-5580:20</li></ul> |
| **preamble-puncturing** (*no \| yes; Default: **no***) | <br/> Enables puncturing support on this interface for DFS/radar (802.11be only). <br/> When set, the access point may disable ("puncture") only the affected 20 MHz part of a wide 80/160 MHz channel when radar signal presence is detected, instead of switching the whole channel. <br/> For 80 MHz channels a single 20 MHz sub-channel may be punctured. For 160 MHz channels either one 20 MHz sub-channel or one 40 MHz block may be punctured. <br/><br/> The current puncturing state can be observed in <code>/interface/wifi/monitor</code> output for this interface, where punctured sub-channels are marked with the letter <code>o</code>. <br/> |
| **reselect-interval** (*time interval; Default: **disabled***) | Specifies the interval when the interface should run "rescan channel availability" and select the most appropriate one to use. Specifying the interval will allow the system to select this interval dynamically and randomly. This helps to avoid a situation when many APs at the same time scan the network, select the same channel, and prefer to use it at the same time. reselect-interval uses a background scan. <br/> The reselect process will choose the most suitable channel considering the number of networks in the channel, channel usage, and overlap with networks in adjacent channels. It can be used with a list of frequencies defined, or with <code>frequency</code> not set - using all supported frequencies. <br/> Example: <br/><ul><li>01:00..01:30 → Would set the rescan of channels to run every 1 hour + random time up to 30 minutes. The first time, it could run a rescan after "1 hour and 15 minutes", later, it could be "1 hour and 1 second", then, it could be "1 hour, 29 minutes and 59 seconds" ...at random, a rescan will happen between every 1 hour and 1 hour 30 minutes.</li></ul> |
| **reselect-time** (*time interval; Default: **disabled***) | Specifies the clock time when the interface should run "rescan channel availability" and select the most appropriate one to use. Specifying the clock time will allow the system to select this time dynamically and randomly. This helps to avoid a situation when many APs at the same time scan the network, select the same channel, and prefer to use it at the same time. reselect-time uses a background scan. <br/> The reselect process will choose the most suitable channel considering the number of networks in the channel, channel usage, and overlap with networks in adjacent channels. It can be used with a list of frequencies defined, or with <code>frequency</code> not set - using all supported frequencies. <br/> Example: <br/><ul><li>01:00..01:30 → Would set the rescan of channels to run every night, once, randomly, between 01:00 AM and 01:30 AM, system clock time.</li><li>14:00..14:30 → Would set the rescan of channels to run every day (after midday), once, randomly between 14:00:00 and 14:30:00 (or 2 PM to 2:30 PM), system clock time.</li></ul> |
| **secondary-frequency** (*list of integers* \| *Default: **disabled***) | For split 80+80MHz channels, specifies permitted center frequencies for the secondary 80MHz segment. <br/> For 320MHz channels, specifies permitted 320MHz channel centers. <br/> When unset (default), does not limit channel selection. <br/> E.g. <br/> 'width=20/40/80+80mhz frequency=5180' would allow combining channel 42 with any other supported 80MHz channel. 'width=20/40/80+80mhz frequency=5180 secondary-frequency=5530' would only allow combining channels 42 and 106. <br/> 'width=20/40/80/160/320mhz frequency=6115' would allow use of either channel 31 or 63. <br/> 'width=20/40/80/160/320mhz frequency=6115 secondary-frequency=6265' allows use of only channel 63. <br/> Refer here for lists of valid <a href="https://en.wikipedia.org/wiki/List_of_WLAN_channels#5_GHz_(802.11a/h/n/ac/ax/be)" target="_blank" rel="noopener noreferrer">5GHz</a> and <a href="https://en.wikipedia.org/wiki/List_of_WLAN_channels#6_GHz_(802.11ax_and_802.11be)" target="_blank" rel="noopener noreferrer">6GHz</a> channels. |
| **skip-dfs-channels**  (*10min-cac* \| *all* \| *disabled; Default: **disabled***) | Whether to avoid using channels, on which channel availability check (listening for presence of radar signals) is required. <br/><ul><li><em>10min-cac</em> - interface will avoid using channels, on which 10 minute long CAC is required</li><li><em>all </em>- interface will avoid using all channels, on which CAC is required</li><li><em>disabled</em> - interface may select any supported channel, regardless of CAC requirements</li></ul> |
| **width** ( *20mhz* \| *20/40mhz* \| *20/40mhz-Ce* \| *20/40mhz-eC* \| *20/40/80mhz* \| *20/40/80+80mhz* \| *20/40/80/160mhz*\| *20/40/80/160/320mhz*) | Width of radio channel. Defaults to widest channel supported by the radio hardware. |

### Configuration properties

This section includes properties relating to the operation of the interface and the associated radio.

| Property | Description |
| :-- | :-- |
| **antenna-gain** (*integer 0..30*) | Overrides the default antenna gain. The <em>master</em> interface of each radio sets the antenna gain for every interface which uses the same radio. <br/> This setting cannot override the antenna gain to be lower than the minimum antenna gain of a radio. No default value. <br/> |
| **beacon-interval** (*time interval 100ms..1s; default: **100ms***) | Interval between beacon frames of an AP. <br/><br/>🛈 <strong>Important:</strong> The 802.11 standard defines beacon interval in terms of <em>time units</em> (1 TU = 1.024 ms). The actual interval between beacons will be 1 TU for every 1 ms configured. <br/><br/>⚠️ <strong>Warning:</strong> Every AP running on the same radio (i.e. a master AP and all its 'virtual'/'slave' APs) must use the same beacon interval. <br/> |
| **chains** (*list of integer 0..7* ) | [Radio chains](https://en.wikipedia.org/wiki/RF_chain) to use for receiving signals. Defaults to all chains available to the corresponding radio hardware. |
| **country** (*name of a country; default: **Latvia***) | Determines which regulatory domain restrictions are applied to an interface. <br/><br/>⚠️ <strong>Warning:</strong> It is important to set this value correctly to comply with local regulations and ensure interoperability with other devices. <br/><br/>In a controlled environment or if you have a special permission to use it in your region, you can select <code>country=Superchannel</code> (with this country profile, router's Tx output power will not be restricted by the software, and the router will output as much power as its hardware chip allows, unless manual <code>tx-power</code> is configured to lower it). Does not work for <strong>wifi-qcom-ac</strong> drivers. |
| **distance** () | Maximum link distance in kilometers, needs to be set for long-range outdoor links. The value should reflect the distance to the AP or station that is furthest from the device. Unconfigured value allows usage of 2 km links. <br/><br/>⚠️ <strong>Warning:</strong><code>distance</code> is not used by the wifi-qcom-ac package. Setting <code>distance</code> above the actual needed value can have detrimental effects on throughput and latency. <br/> |
| **dtim-period** (*integer 1..255; default: **1***) | DTIM is a part of the beacon frame that informs power saving (sleeping) stations about incoming multicast and broadcast traffic. <br/> The setting configures a period at which to transmit multicast or broadcast traffic, when there are client devices in power save mode connected to the AP. Expressed as a multiple of the beacon interval (e.g. with default values <code>dtim-period=1</code> and <code>beacon-interval=100ms</code>, it is sent every 1 x 100 ms = 100 ms). <br/> Higher values enable client devices to save more energy, but increase network latency. Lower values enable clients to wake up more often, using more energy. |
| **hide-ssid** (*no \| yes; default: **no***) | <ul><li><em>yes</em> - AP does not include its SSID in beacon frames, and does not reply to probe requests that have broadcast SSID.</li><li><em>no</em> - AP includes its SSID in the beacon frames, and replies to probe requests that have broadcast SSID.</li></ul> |
| **hw-protection-mode** (*cts-to-self* \| none \| *rts-cts)* | To reduce frame collisions, you can use: <br/><ul><li><em>cts-to-self</em> - Interface sends CTS frame to own address before transmitting an MPDU (to notify nearby devices to hold off talking over each other);</li><li><em>none </em> - Interface does not use any hardware protection mechanism;</li><li><em>rts-cts -</em> Interface sends an RTS frame before each MPDU (RTS is followed by a CTS from a receiver and the communication happens after that - both RTS and CTS frames can hold off other devices);</li></ul> Default (unset): interface sends RTS frames before re-transmitted MPDUs. |
| **installation** (*indoor*\|*outdoor*; *default*: **indoor**) | Devices installed outdoors will avoid use of indoor-only radio channels. |
| **manager** (*capsman* \|*capsman-or-local* \| *local*; default: **local**) | capsman - the interface will act as CAP only; this option should <strong>not</strong> be passed via provisioning rules to the CAP <br/> capsman-or-local - the interface will get configuration via CAPsMAN or use its own, if <code>/interface/wifi/cap</code> is not enabled. <br/> local - interface won't contact CAPsMAN in order to get configuration. |
| **max-clients** (*integer 1..1000; default: **1000**)* | Maximum number of associated clients. |
| **mode** (*ap* \| *station*) | Interface operation mode <br/><ul><li><em>ap</em> (default) - interface operates as an access point</li><li><em>station</em> - interface acts as a client device, scanning for access points advertising the configured SSID</li><li>station-bridge - interface acts as a client device and enables support for a 4-address frame format, so that the interface can be used as a bridge port</li><li>station-pseudobridge - the interface keeps track of outgoing IP connections and performs MAC address translation similarly to how IP masquerading works</li></ul><br/>🛈 <strong>Important:</strong> The 'wifi' station-bridge mode is incompatible with APs running the older 'wireless' package and vice versa. <br/><br/> |
| **multicast-enhance** (*enabled*\| *disabled; default: **disabled***) | With the multicast-enhance feature enabled, an AP will convert every multicast-addressed IP or IPv6 packet into multiple unicast-addressed frames for each connected station. This may improve link throughput and reliability since, unlike multicast frames, unicasts are acknowledged by stations and transmitted using a higher data rate. |
| **qos-classifier** (*dscp-high-3-bits*\| *priority; default: **priority***) | Specify which WMM ruleset to follow. APs and clients classify packets based on the priority assigned to them (as per WMM specification) → 1,2 - background; 0,3 - best effort; 4,5 - video; 6,7 - voice. "Better" access category has a higher probability of getting access to medium (e.g. voice frames will have a shorter "back off" time after medium becomes "idle", ensuring that they are more likely to be sent out sooner than "worse" category frames). <br/><ul><li>dscp-high-3-bits - interface will transmit data packets using a WMM priority equal to the value of the 3 most significant bits of the IP DSCP field</li><li>priority - interface will transmit data packets using a WMM priority equal to that set by IP firewall or bridge filter<br/></li></ul><br/>🛈 <strong>Important:</strong> 802.11ac wireless chipsets do not support the dscp-high-3-bits classifier mode. For 802.11ac interfaces, please see <a href="/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority#set-vlan-or-wmm-priority-from-dscp">DSCP from priority</a>. <br/><br/> |
| **ssid** *(string; default: **no**)* | The name of the wireless network, aka the (E)SSID. |
| **station-roaming** *(no \| yes; Default: **no**)* | The Wifi interface running in station or station-bridge mode will periodically scan for AP candidates to roam to. The weaker the signal to the AP is, the more often the scan will be performed. If an AP with a better signal is found, the station will roam to it. FT is supported, and the station will respond to BSS Transition Request if `steering.wnm` is enabled. |
| **tx-chains** (*list of integer 0..7*) | [Radio chains](https://en.wikipedia.org/wiki/RF_chain) to use for transmitting signals. Defaults to all chains available to the corresponding radio hardware. |
| **tx-power** (*integer 0..40*) | A limit on the transmit power (in dBm) of the interface. Can not be used to set power above limits imposed by the regulatory profile. Unset by default. |

### Datapath properties

Parameters relating to forwarding packets to and from wireless client devices.

| Property | Description |
| :-- | :-- |
| **bridge** (*bridge interface*) | Bridge interface to add interface to, as a bridge port. Virtual ('slave') interfaces are by default added to the same bridge, if any, as the corresponding master interface. Master interfaces are not by default added to any bridge. |
| **bridge-cost** (*integer; default: **10***) | Bridge port cost to use when adding as bridge port. |
| **bridge-horizon** (*none* \| *integer; default: **none**)* | Bridge horizon to use when adding as bridge port. |
| **client-isolation** (*no* \| *yes; default: **no***) | Determines whether client devices connecting to this interface are (by default) isolated from others or not. This policy can be overridden on a per-client basis using access list rules, so an AP can have a mixture of isolated and non-isolated clients. Traffic from an isolated client will not be forwarded to other clients and unicast traffic from a non-isolated client will not be forwarded to an isolated one. |
| **interface-list** (*interface list; default: **no***) | List to which to add the interface as a member. |
| **traffic-processing** (*on-cap \| on-capsman \| on-capsman-secure*) | 🛈 <strong>Important:</strong> This setting is only available starting with <strong>7.21beta2</strong> version. <br/><ul><li><code>on-cap</code>, will make it so that the CAP itself is responsible for handling all WiFi traffic (same as any standalone AP would);</li><li><code>on-capsman</code>, will make it so that the CAP's WiFi traffic is forwarded to a pseudo-tunnel to the CAPSMAN and the CAPsMAN becomes responsible for CAP's traffic handling;</li><li><code>on-capsman-secure</code>, will make it so that the CAP's WiFi traffic is forwarded to an encrypted pseudo-tunnel to the CAPSMAN and the CAPsMAN becomes responsible for CAP's traffic handling.</li></ul><br/> 🛈 <strong>Important:</strong> When using <code>traffic-processing=on-capsman</code> setting, be aware that since all the CAP's WiFi traffic now gets handled by the CAPsMAN (gets pushed into the CAPsMAN), it will increase CAPSMAN's resource consumption (CPU and RAM usage). <br/><br/> |
| **vlan-id** (none \| integer 1..4095; default: **none**) | Default VLAN ID to assign to client devices connecting to this interface (only relevant to interfaces in AP mode). When a client is assigned a VLAN ID, traffic coming from the client is automatically tagged with the ID and only packets tagged with this ID are forwarded to the client. <br/><br/> ⚠️ <strong>Warning:</strong> 802.11ac chipsets do not support this type of VLAN tagging, but they can be <a href="/docs/bridging-and-switching#vlan-example-trunk-and-access-ports">configured</a> as VLAN access ports in bridge settings. <br/> |

### Security Properties

Parameters relating to authentication.

| Property | Description |
| :-- | :-- |
| **authentication-types** (*list of wpa-psk, wpa2-psk, wpa2-psk-sha2, wpa-eap, wpa2-eap, wpa3-psk, owe, wpa3-eap, wpa3-eap-192*) | Authentication types to enable on the interface. <br/> The default value is an empty list (no authentication, an open network). <br/> Configuring a passphrase adds to the default list the <em>wpa2-psk</em> authentication method (if the interface is an AP) or both <em>wpa-psk</em> and <em>wpa2-psk</em> (if the interface is a station). <br/> Configuring an <em>eap-username</em> and an <em>eap-password</em> adds to the default list the <em>wpa-eap and wpa2-eap</em> authentication methods. |
| **beacon-protection** (*disabled*\| *enabled*) | Whether to enable beacon integrity protection. Support depends on 'beacon-protection' radio capability. <br/> Enabled by default for 802.11be interfaces. |
| **connect-group** ( *string*) | APs within the same connect group do not allow more than 1 client device with the same MAC address. This is to prevent malicious authorized users from intercepting traffic intended for other users ('MacStealer' attack) or performing a denial of service attack by spoofing the MAC address of a victim. <br/> Handling of new connections with duplicate MAC addresses depends on the connect-priority of AP interfaces involved. <br/> By default, all APs are assigned the same connect-group. |
| **connect-priority** (accept-priority/hold-priority (*integers*)) | These parameters determine how a connection is handled if the MAC address of the client device is the same as that of another active connection to another AP. <br/>If (accept-priority of AP2) &lt; (hold-priority of AP1), a connection to AP2 will cause the client to be dropped from AP1.<br/> If (accept-priority of AP2) = (hold-priority of AP1), a connection to AP2 will be allowed only if the MAC address can no longer be reached via AP1.<br/> If (accept-priority of AP2) &gt; (hold-priority of AP1), a connection to AP2 will not be accepted. <br/><br/> If omitted, hold-priority is the same as accept-priority. By default, APs, which perform user authentication, have higher priority (lower integer value), than open APs. |
| **dh-groups** (*list of 19, 20, 21*) | Identifiers of [elliptic curve cryptography groups](http://www.iana.org/assignments/ipsec-registry/ipsec-registry.xhtml#ipsec-registry-10) to use in SAE (WPA3) authentication. |
| **disable-pmkid** (*no* \| *yes; default: **no***) | For interfaces in AP mode, disables inclusion of a PMKID in EAPOL frames. Disabling PMKID can cause compatibility issues with client devices that make use of it.<ul><li><em>yes</em> - Do not include PMKID in EAPOL frames.</li><li><em>no</em> - Include PMKID in EAPOL frames.</li></ul> |
| **eap-accounting** (*no* \| *yes; default: **no***) | Send accounting information to RADIUS server for EAP-authenticated peers. <br/><br/>⚠️ <strong>Warning:</strong> Properties related to EAP are only relevant to interfaces in station mode. APs delegate (passthrough) EAP authentication to the RADIUS server. <br/> |
| **eap-anonymous-identity** (*string; default: **none***) | Optional anonymous identity for EAP outer authentication. |
| **eap-certificate-mode** (*dont-verify-certificate* \| *no-certificates* \| *verify-certificate* \| *verify-certificate-with-crl; default: **dont-verify-certificate***) | Policy for handling the TLS certificate of the RADIUS server. <br/><ul><li>verify-certificate - require server to have a valid certificate. Check that it is signed by a trusted certificate authority.</li><li>dont-verify-certificate - Do not perform any checks on the certificate.</li><li>no-certificates - Attempt to establish the TLS tunnel by performing anonymous Diffie-Hellman key exchange. To be used if the RADIUS server has no certificate at all.</li><li>verify-certificate-with-crl - Same as <em>verify-certificate,</em> but also checks if the certificate is valid by checking the Certificate Revocation List.</li></ul> |
| **eap-methods** (*list of* *peap, tls, ttls*) | EAP methods to consider for authentication. Defaults to all supported methods. |
| **eap-password** (*string; default: **none***) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Password to use, when the chosen EAP method requires one. |
| **eap-tls-certificate** (*certificate; *default: **none***)* | Name or id of a certificate in the device's certificate store to use, when the chosen EAP authentication method requires one. |
| **eap-username** (*string; *default: **none***)* | Username to use when the chosen EAP method requires one. <br/><br/>⚠️ <strong>Caution:</strong> Take care when configuring encryption ciphers. <br/> All client devices MUST support the group encryption cipher used by the AP to connect, and some client devices (notably, Intel® 8260) will also fail to connect if the list of unicast ciphers includes any they don't support. <br/> |
| **encryption** (*list of  ccmp, ccmp-256, gcmp, gcmp-256, tkip; default: **ccmp***) | A list of ciphers to support for encrypting unicast traffic. <br/> Defaults to <em>ccmp</em>. <br/><br/>⚠️ <strong>Warning:</strong> For a client device to successfully roam between 2 APs, the APs need to be managed by the same instance of RouterOS. For information on how to centrally manage multiple APs, see <a href="/docs/wireless/wifi/capsman">CAPsMAN</a><br/> |
| **ft** (*no \| yes: default: **no***) | Whether to enable 802.11r fast BSS transitions (roaming). |
| **ft-mobility-domain** (*integer 0..65535; default: **44484 (0xADC4)***) | The fast BSS transition mobility domain ID. |
| **ft-nas-identifier** (string of *2..96 hex characters*) | Fast BSS transition PMK-R0 key holder identifier. Default: MAC address of the interface. |
| **ft-over-ds** (*no* \| *yes; *default: **no****) | Whether to enable fast BSS transitions over DS (distributed system). |
| **ft-preserve-vlanid** (*no* \| *yes* ) | <ul><li>no - when a client connects to this AP via 802.11r fast BSS transition, it is assigned a VLAN ID according to the access and/or interface settings</li><li>yes (default) - when a client connects to this AP via 802.11r fast BSS transition, it retains the VLAN ID, which it was assigned during initial authentication</li></ul> The default behavior is essential when relying on a RADIUS server to assign VLAN IDs to users, since a RADIUS server is only used for initial authentication. |
| **ft-r0-key-lifetime** (*time interval 1s..6w3d12h15m; Default: **600000s (~7 days)***) | Lifetime of the fast BSS transition PMK-R0 encryption key. |
| **ft-reassociation-deadline** (*time interval 0..70s; default: **20s***) | Fast BSS transition reassociation deadline. |
| **group-encryption** (*ccmp* \| *ccmp-256* \| *gcmp* \| *gcmp-256* \| *tkip; default: **ccmp***) | Cipher to use for encrypting multicast traffic. |
| **group-key-update** (*time interval; default: **24 hours***) | The interval at which the group temporal key (key for encrypting broadcast traffic) is renewed. |
| **management-encryption** (*cmac* \| *cmac-256* \| *gmac* \| *gmac-256; default: **cmac***) | Cipher to use for encrypting protected management frames. |
| **management-protection** (*allowed* \| *disabled* \| *required*) | Whether to use 802.11w management frame protection. <strong>Incompatible with management frame protection in standard wireless package</strong>. <br/> The default value depends on the value of the selected authentication type. WPA2 allows the use of management protection, WPA3 requires it. |
| **multi-passphrase-group** (*string*) | Name of `/interface/wifi/security/multi-passphrase/` group that will be used. Only a single group can be defined under the security profile. |
| **owe-transition-interface** (*interface* \| *auto*) | Name of an interface whose MAC address and SSID to advertise as the matching AP when running in OWE transition mode. <br/> Setting the value to 'auto' will make RouterOS try to automatically match open and OWE APs on the same radio. <br/> Required for setting up open APs that offer OWE, but also work with older devices that don't support the standard. See <a href="#basic-configuration">configuration example above</a>. |
| **passphrase** (*string of up to 63 characters*) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | The passphrase to use for PSK authentication types. Defaults to an empty string - "". <br/> WPA-PSK and WPA2-PSK authentication requires a minimum of 8 chars, while WPA3-PSK does not have a minimum passphrase length. |
| **sae-anti-clogging-threshold** (*disabled* \| *integer; default: **5***) | Due to SAE (WPA3) associations being CPU resource intensive, overwhelming an AP with bogus authentication requests makes for a feasible denial-of-service attack. <br/> This parameter provides a way to mitigate such attacks by specifying a threshold of in-progress SAE authentications, at which the AP will start requesting that client devices include a cookie bound to their MAC address in their authentication requests. It will then only process authentication requests that contain valid cookies. |
| **sae-max-failure-rate** (*disabled* \| *integer; default: **40***) | Rate of failed SAE (WPA3) associations per minute, at which the AP will stop processing new association requests. |
| **sae-pwe** (*both* \| *hash-to-element* \| *hunting-and-pecking; default: **both***) | Methods to support for deriving SAE password element. |
| **wps** (*disabled* \| *push-button; default: **push-button***) | <ul><li><em>push-button</em> - AP will accept WPS authentication for 2 minutes after the 'wps-push-button' command is called. Physical WPS button functionality is not yet implemented.</li><li><em>disabled </em>- AP will not accept WPS authentication</li></ul> |

### Security multi-passphrase properties

`/interface/wifi/security/multi-passphrase`

`multi-passphrase` allows the use of PPSK - private pre-shared keys.
It can be used by creating an access list entry and setting `multi-passphrase-group` name, or by assigning the group to a security profile that the interface uses.

The total limit of supported passphrases is 10000. The limit is shared between all interfaces. When the interface has an associated multi-passphrase group, upon being enabled it will start caching all passphrases from the specified group. While caching is taking place, the authentication will be slower. Once caching is completed, there will be no perceptible added delay due to the use of a multi-passphrase group.

If an access-list is used to apply `multi-passphrase-group`, the caching will start upon the first match for the group, and will continue until a match for the passphrase is found.

If there are thousands of entries for possible passphrases under a single group - it might take a few minutes for caching to complete, depending on device configuration and model.

:::info
multi-passphrase is not supported for the WPA3-PSK authentication type.
:::

| Property | Description |
| :-- | :-- |
| **group** (*string*) | assigning the group to a security profile or an access list will enable use of all passphrases defined under it |
| **passphrase** (*string of up to 63 characters*) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | The passphrase to use for PSK authentication types. Multiple users can use the same passphrase. <br/> Not compatible with WPA3-PSK. |
| **vlan-id** (*integer 0..4095; Default: **none***) | vlan-id that will be assigned to clients using this passphrase <br/><br/> ⚠️ <strong>Caution:</strong> Only supported on wifi-qcom interfaces. If wifi-qcom-ac AP has a client that uses a passphrase with an associated vlan-id, the client will not be able to join. |
| **expires** (*date and time*; "YYYY-MM-DD HH:SS") | The expiration date and time for the passphrase specified in this entry doesn't affect the whole group. Once the date is reached, existing clients using this passphrase will be disconnected, and new clients will not be able to connect using it. If not set, the passphrase can be used indefinitely. |
| **isolation** (*yes* \| *no*; Default: **no**) | Determines whether the client device using this passphrase is isolated from other clients on the AP. Traffic from an isolated client will not be forwarded to other clients and unicast traffic from a non-isolated client will not be forwarded to an isolated one. |
| **disabled** (*yes* \| *no*; Default: **no**) |  |

### Steering properties

:::info
Unsolicited 802.11v BSS transition management request functionality is supported starting with 7.21.
:::

Properties in this category govern mechanisms for advertising potential roaming candidates to client devices.

| Property | Description |
| :-- | :-- |
| **2g-probe-delay**(*no* \| *yes*; Default: *no*) | If <br/><ol><li>This property is set to <em>yes </em>on a 2.4GHz AP and</li><li>said AP is in a steering neighbor group with at least one 5GHz AP then</li></ol> the 2.4GHz AP will forego responding to the first 3 probe requests from each client in a 60 second interval which have a signal-to-noise ratio of &gt; 35 dB. <br/> |
| **neighbor-group** (*string*) | When sending neighbor reports and BSS transition management requests, an AP will list all other APs within its neighbor group as potential roaming candidates. <br/> By default, a dynamic neighbor group is created for each set of APs with the same SSID and authentication settings. APs operating in the 5GHz band are indicated to be preferable to ones operating in the 2.4GHz band. <br/> A dynamic neighbor group will not be created if EAP is used; it needs to be defined manually. <br/><br/> |
| **rrm** (*no* \| *yes; Default: **yes***) | Enables sending of 802.11k neighbor reports. <br/> The client may request the "neighbor report" from the AP, when the device wants to "explore/map" its surroundings (the client device can store the report, and it can use it to roam at once or later). |
| **transition-threshold** (*integer; Default: **-80***) | Sets an RSSI threshold for sending unsolicited 802.11v BSS transition management requests. If the client device sits "below" the configured threshold for the duration of `transition-threshold-time`, it gets marked as a "transition candidate". |
| **transition-threshold-time** (*time interval; Default: **10***) | Defines a time, in seconds, for how long the client device can sit "below" the configured `transition-threshold` value, to be marked as "transition candidate". |
| **transition-request-period** (*time interval; Default: **30***) | Defines an interval in seconds, using which, the AP will send unsolicited 802.11v BSS transition management requests to the client device, if it is a "transition candidate". <br/> E.g., using the default value (30s), a request will be sent to the client every 30 seconds for <code>transition-request-count</code> number of total requests. |
| **transition-request-count** (*count, unlimited; Default: **3***) | Defines how many unsolicited 802.11v BSS transition management requests should be sent out to the client marked as a "transition candidate". One request is sent out immediately after the client gets "transition candidate" status ("-1" count), and the remaining "count" will be sent every <code>transition-request-period</code>. <br/> E.g., using the default value (3), the 1st request gets sent when a client gets "transition candidate" status; the second request gets sent after <code>transition-request-period</code> seconds and the third (last one), after another <code>transition-request-period</code>. <br/> Set to <code>unlimited</code> if you want to send requests without a count limit. |
| **transition-time** (*time interval, immediate \| unlimited; Default: **unlimited***) | Defines the time, for how long the client device can be a "transition candidate" before it gets forcefully deauthenticated. It can be a <code>time interval</code> in seconds (to deauthenticate the client after the time, which starts running/counting as soon as the device becomes a "transition candidate", expires), it can be <code>immediate</code> (to instantly deauthenticate the client after it becomes a "transition candidate") or <code>unlimited</code> (to never force the client and to continue sending transition requests for the <code>transition-request-count</code> amount, every <code>transition-request-period</code> seconds). <br/><br/>🛈 <strong>Important:</strong> Note that with <code>transition-time=immediate</code>, <code>transition-request-period</code> and <code>transition-request-count</code> become useless, as the client will get deauthenticated instantly after <code>transition-threshold-time</code>. <br/><br/> |
| **wnm** (*no* \| *yes; Default: **yes***) | Enables sending of solicited 802.11v BSS transition management requests. <br/> A client may request a "roaming suggestion" packet that contains "neighbor list", to help the device switch APs. The client device may accept the suggestion and roam at once, or it can ignore the suggestion and keep its current connection. |

:::info
Please understand that **the client can ignore BSS transition management requests**. BSS transition request is a "suggestion" for the client to look for other-better signal APs. After receiving the transition request, it is 100% up to the client to decide whether it wants to switch APs or whether it wants to stay connected to the current AP.
:::

:::info
**Solicited 802.11v BSS transition management request behaviour:**

A solicited 802.11v BSS transition management packet is sent to the client, per the client's own request. The client device "asks" the AP to provide a "roaming suggestion" (with a "neighbor list") and the AP responds with a transition request (containing the "neighbor list").
:::

:::info
**Unsolicited 802.11v BSS transition management request behaviour:**

An unsolicited 802.11v request is sent to the client, without waiting for the client to request it. The request gets sent, even if the client was not asking for it.

If the client's signal gets below `transition-threshold` (default value: -80 dBm) for longer than `transition-threshold-time` (default value: 10 s), then the client gets marked as a "transition candidate". If the client's signal gets above the `transition-threshold`, then the client's "transition candidate" status gets removed.

If the client is a "transition candidate", then it will start receiving **unsolicited 802.11v BSS transition management request** packets (packets "suggesting" to move to other nearby APs). The first such packet will be sent immediately after the client's status changes to the "transition candidate", and the follow-up packets will be sent every `transition-request-period` (default value: 30 s). The `transition-request-count` (default value: 3) number of transition requests will be sent out in total, after which, the AP will stop suggesting the transition (unless `transition-request-count=unlimited` is configured, which makes the AP send out requests non-stop, one request every `transition-request-period`). After the `transition-request-count` number runs out, the client will get the next transition request either after the client requests it itself, or after the client gets unmarked and marked as a "transition candidate" again.

The value in `transition-time` defines for how long the client device can stay as a "transition candidate", before it gets forcefully disconnected. Possible `transition-time` values: **unlimited** (to continue sending transition requests using `transition-request-period` for the amount of `transition-request-count` and to never forcefully deauthenticate the client), **configurable time** in seconds (to continue sending transition requests using the `transition-request-period` interval and `transition-request-count` number, and then to disconnect the client after the configured `transition-time` has run out), and **immediate** (to send a transition request to the client, when it becomes a "transition candidate", and to instantly disconnect it).
:::

### Miscellaneous properties

| Property | Description |
| :-- | :-- |
| **arp** (*disabled* \| *enabled* \| *local-proxy-arp*  \| *proxy-arp* \| *reply-only; default: **enabled**)* | Address Resolution Protocol mode:<ul><li><em>disabled</em> - the interface will not use ARP</li><li><em>enabled</em> - the interface will use ARP</li><li><em>local-proxy-arp</em> - the router performs proxy ARP on the interface and sends replies to the same interface</li><li><em>proxy-arp</em> - the router performs proxy ARP on the interface and sends replies to other interfaces</li><li><em>reply-only</em> - the interface will only reply to requests originated from matching IP address/MAC address combinations which are entered as static entries in the <a href="/docs/network-management/arp"> ARP</a> table. No dynamic entries will be automatically stored in the ARP table. Therefore for communications to be successful, a valid static entry must already exist.</li></ul> |
| **arp-timeout** (*time interval* \| *'auto'; default: **30s***) | Determines how long a dynamically added ARP table entry is considered valid since the last packet was received from the respective IP address. Value *auto* equals the value of*arp-timeout* in*`/ip/settings`*, which defaults to 30s. |
| **disable-running-check** *(no* \| *yes; default: **no***) | <ul><li><em>yes</em> - interface's <em>r</em><em>unning </em>property will be true whenever the interface is not disabled</li><li><em>no</em> - interface's <em>running</em> property will only be true when it has established a link to another device</li></ul> |
| **disabled** *(no \| yes; default: **yes**)* |  |
| **mac-address** (*MAC*) | MAC address (BSSID) to use for an interface. <br/> Hardware interfaces default to the MAC address of the associated radio interface. <br/> Default MAC addresses for virtual interfaces are generated by <br/><ol><li>Taking the MAC address of the associated master interface</li><li>Setting the second-least-significant bit of the first octet to 1, resulting in a <a href="https://en.wikipedia.org/wiki/MAC_address#Ranges_of_group_and_locally_administered_addresses" rel="nofollow">locally administered MAC address</a></li><li>If needed, incrementing the last octet of the address to ensure it doesn't overlap with the address of another interface on the device</li></ol> |
| **mtu** *(integer [32..2290]; Default: **1500**)* | Layer 3 Maximum transmission unit. |
| **mld-interface** (*interface; default: **none***) | Specifies the affiliated MLD (Multi-Link Device) interface. When two or more wifi interfaces are assigned the same MLD interface (e.g. *mld-interface=mld1*), they operate together as a single logical AP MLD, enabling Multi-Link Operation (MLO). The MLD interface is the logical data forwarding point — traffic is handled at the MLD interface level rather than on the individual affiliated WiFi interfaces. All affiliated WiFi interfaces must share the same SSID, and all participating radios must belong to the same device. MLO requires compatible Wi-Fi 7 (802.11be) hardware. |
| **mld-name** (*string*) | A unique identifier that designates this interface as an MLD interface. Must be unique and explicitly set when creating an MLD interface manually. |
| **l2mtu** *(integer [32..2290]; Default: **2290**)* | Layer 2 Maximum transmission unit. |
| **master-interface** (*interface; default: **none***) | Multiple interface configurations can be run simultaneously on every wireless radio. <br/> Only one of them determines the radio's state (whether it is enabled, what frequency it's using, etc). This 'master' interface is <em>bound</em> to a radio with the corresponding <em>radio-mac.</em><br/> To create additional ('virtual') interface configurations on a radio, they need to be <em>bound</em> to the corresponding master interface. |
| **name** (*string*) | A name for the interface. Defaults to *wifiN*, where *N* is the lowest integer that has not yet been used for naming an interface. |

### Read-only properties

| Property | Description |
| :-- | :-- |
| **bound** (*boolean*) (B) | True for <em>master</em> interfaces that are currently available for WiFi manager. <br/> True for a virtual interface (configurations linked to a master interface) when both the interface itself and its master interface are not disabled and the <em>master</em> interface has a bound flag. |
| **cap** (string) | Shows information about a CAP device if this router is a CAPsMAN and interface does not belong to the device itself, but a CAPsMAN-controlled CAP device. |
| **default-name** (*string*) | The default name for an interface. |
| **inactive** (*boolean*) (I) | False for interfaces in AP mode when they've selected a channel for operation (i.e. configuration has been successfully applied). <br/> False for interfaces in station mode when they've connected to an AP (i.e. configuration has been successfully applied, and an AP with matching settings has been found). <br/> True otherwise. |
| **master** (*boolean*) (M) | True for physical interfaces on the router itself or detected CAP if running as CAPsMAN. <br/> False for virtual interfaces. |
| **radio-mac** (*MAC*) | The MAC address of the associated radio. |
| **running** (*boolean*) (R) | True, when an interface has established a link to another device. <br/> If <em>disable-running-check</em> is set to 'yes', true whenever the interface is not disabled. |

### Access List {#access-list-1}

Filtering parameters:

| Parameter | Description |
| :-- | :-- |
| **interface** (*interface* \| *interface-list* \| *any; default: **any***) | Match if the connection takes place on the specified interface or an interface belonging to a specified list. |
| **mac-address** (*MAC address; default: **none***) | Match if the client device has the specified MAC address. |
| **mac-address-mask** (*MAC address*) | Modifies the <strong>mac-address</strong> parameter to match if it is equal to the result of performing a bit-wise AND operation on the client MAC address and the given address mask. <br/> Default: FF:FF:FF:FF:FF:FF (i.e. client's MAC address must match value of <strong>mac-address</strong> exactly) |
| **signal-range** (*min..max*) | Match if the strength of the received signal from the client device is within the given range. Allowed values: '-120..120' |
| **ssid-regexp** (*regex*) | Match if the given regular expression matches the SSID. |
| **time** (*start-end,days*) | Match during the specified time of day and (optionally) days of the week. Allowed values: 0s-1d |
| **multi-passphrase-group** (*string*) | Name of `/interface/wifi/security/multi-passphrase/` group that will be used. Only a single group can be set under one access list entry. |

Action parameters:

| Parameter | Description |
| :-- | :-- |
| **allow-signal-out-of-range** *(time period \| always; default: **0s**)* | The length of time which a connected peer's signal strength is allowed to be outside the range required by the <strong>signal-range</strong> parameter, before it is disconnected. <br/> If the value is set to 'always', peer signal strength is only checked during association. |
| **action** (*accept* \| *reject* \| *query-radius; default: **accept***) | Whether to authorize a connection <br/><ul><li><em>accept</em> - connection is allowed</li><li><em>reject</em> - connection is not allowed</li><li><em>query-radius</em> - connection is allowed if MAC address authentication of the client's MAC address succeeds</li></ul> |
| **client-isolation** (*no* \| *yes; default: **none***) | Whether to [isolate](/docs/wireless#datapath-properties) the client from others connected to the same AP. |
| **passphrase** (*string; *default: **none***) [sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | Override the default passphrase with the given value. |
| **radius-accounting** (*no* \| *yes; *default: **none***)* | Override the default RADIUS accounting policy with the given value. |
| **vlan-id** (*none* \| *integer 1..4095; *default: **none***)* | Assign the given [VLAN ID](/docs/wireless#datapath-properties) to matched clients. |

### Frequency scan {#frequency-scan-1}

Information about RF conditions on available channels can be obtained by running the frequency-scan command. 
Command parameters:

| Parameter | Description |
| :-- | :-- |
| **duration** (*time interval; *default: **none***)* | Length of time to perform the scan for before exiting. Useful for non-interactive use. |
| **freeze-frame-interval** (*time interval; default: **1s**)* | Time interval at which to update command output. |
| **frequency** (*list of frequencies/ranges)* | Frequencies to perform the scan on. See [channel.frequency parameter syntax](#channel-properties) above for more detail. Defaults to all supported frequencies. |
| **number** (*string*; *default*: **none**) | Either the name or internal id of the interface to perform the scan with. Required. |
| **rounds** (*integer*; *default*: **none**) | Number of times to go through the list of scannable frequencies before exiting. Useful for non-interactive use. |
| **save-file** (*string*; *default*: **none**) | Name of the file to save output to. |

Output parameters:

| Parameter | Description |
| :-- | :-- |
| **channel** (*integer*) | Frequency (in MHz) of the channel scanned. |
| **networks** (*integer*) | Number of access points detected on the channel. |
| **load** (*integer*) | Percentage of time the channel was busy during the scan. |
| **nf** (integer) | Noise floor (in dBm) of the channel. |
| **max-signal** (*integer*) | Maximum signal strength (in dBm) of APs detected in the channel. |
| **min-signal** (*integer*) | Minimum signal strength (in dBm) of APs detected in the channel. |
| **primary** (*boolean*) (P) | Channel is in use as the primary (control) channel by an AP. |
| **secondary** (*boolean*) (S) | Channel is in use as a secondary (extension) channel by an AP. |

### Flat-snoop

The `/interface/wifi/flat-snoop` is a tool for surveying APs and stations. Monitors frequency usage, and displays which devices occupy each frequency. Provides more detailed information regarding nearby APs than scan, and offers an easy overview of frequency usage by station/AP count.
Output parameters:

| Parameters | Description |
| :-- | :-- |
| **duration** (*time interval*; *default*: **none**) | Length of time to perform the scan before exiting. Useful for non-interactive use. |
| **filter-type** (*bss \| frequency \| stas*) | bss - list of active APs and their parameters. <br/> frequency - list of station and AP count per scanned frequency <br/> stas - a detailed list of stations on each scanned frequency <br/> If filter-type is unspecified, all types will be returned. |
| **freeze-frame-interval** (*time interval; default: **1s**)* | Time interval at which to update command output. |

### Scan command {#scan-command-1}

The `/interface/wifi/scan` command will scan for access points and print out information about any APs it detects.
The scan command takes all the same parameters as the frequency-scan command.
Output parameters:

| Parameter | Description |
| :-- | :-- |
| **active** (*boolean*) (A) | This signifies that beacons from the AP have been received in the last 30 seconds. |
| **address** (*MAC*) | The MAC address (BSSID) of the AP. |
| **channel** (*string*) | The control channel frequency used by the AP, its supported wireless standards and control/extension channel layout. |
| **security** (*string*) | Authentication methods supported by the AP. |
| **signal** (*integer*) | The signal strength of the AP's beacons (in dBm). |
| **ssid** (*string*) | The extended service set identifier of the AP. |
| **sta-count** (*integer*) | The number of client devices associated with the AP. It is only available if the AP includes this information in its beacons. |

### Sniffer

Command parameters:

| Parameters | Description |
| :-- | :-- |
| **duration** (*time interval*; **default: **none***)* | Automatically interrupt the sniffer after the specified time has passed. |
| **filter** (*string*) | A string that specifies a filter to apply to captured frames. Only frames matched by the filter expression will be displayed, saved or streamed. <br/> This works similarly to filter strings in libpcap, for example. <br/> The filter can match <br/><ul><li>Address fields (addr1, addr2, addr3)</li><li>Wireless frame type and subtype, including shortcuts such as 'beacon' (type == 0 &amp;&amp; subtype == 8)</li><li>Flags (to-ds, from-ds, retry, power, protected)</li></ul> A string can include the following operators: <br/><ul><li>== (exact match)</li><li>!= (does not equal)</li><li>&amp;&amp; (logical AND)</li><li> &#124;&#124; (logical OR)</li><li>() (for grouping filter expressions)</li></ul> |
| <strong>number</strong> (<em>interface</em>) <br/> | Interface to use for sniffing. |
| **pcap-file** (*string*) | Save captured frames to a file with the given name. No default value (captured frames are not saved to a file by default). |
| **pcap-size-limit** (*integer*; *default*: **none**) | File size limit (in bytes) when storing captured frames locally. When this limit has been reached, no new frames are added to the capture file. |
| **stream-address** (*IP address*; *default*: **none**) | Stream captured packets via the TZSP protocol to the given address. No default value (captured packets are not streamed anywhere by default). |
| **stream-rate** (*integer*) | Limit the rate (in packets per second) at which captured frames are streamed via TZSP. |

### WPS

`/interface/wifi/wps-client/wifi` 
Command parameters:

| Parameters | Description |
| :-- | :-- |
| **duration** (*time interval*) | Length of time after which the command will time out if no AP is found. Unlimited by default. |
| **interval** (*time interval; default: **1s***) | Time interval at which to update command output. Default: 1s. |
| **mac-address** (*MAC*; *default*: **none**) | Only attempt connecting to the AP with the specified MAC (BSSID). |
| **number** (*string; default: **none***) | Name or internal id of the interface with which to attempt a connection. |
| **ssid** (*string; default: **none***) | Only attempt to connect to APs with the specified SSID. |

### Radios

Information about the capabilities of each radio can be gained by running the `/interface/wifi/radio/print detail` command.

| Property | Description |
| :-- | :-- |
| **2g-channels** (*list of integers*) | Frequencies supported in the 2.4GHz band. |
| **5g-channels** (*list of integers*) | Frequencies supported in the 5GHz band. |
| **6g-channels** (*list of integers*) | Frequencies supported in the 6GHz band. |
| **bands** (*list of strings*) | Supported frequency bands, wireless standards, and channel widths. |
| **ciphers** (*list of strings*) | Supported encryption ciphers. |
| **countries** (*list of strings*) | Regulatory domains supported by the interface. |
| **hw-caps** (*list of strings*) | Additional supported features (e.g. sniffer, qos-classifier-dscp). |
| **hw-type** (*string*) | Radio hardware model number. |
| **max-interfaces** (*integer*) | Maximum number of logical interfaces. |
| **max-peers** (*integer*) | Maximum number of associated peers (connected stations). |
| **max-station-interfaces** (*integer*) | Maximum number of logical interfaces in station mode. |
| **max-vlans** (*integer*) | Maximum number of different per-user VLANs. |
| **min-antenna-gain** (*integer*) | Minimum antenna gain permitted for the interface. |
| **ml-group** (*MAC address*) | Radios with a common ML (multi-link) group can be configured to take advantage of multi-link operation. |
| **phy-id** (*string*) | A unique identifier. |
| **radio-mac** (*MAC*) | MAC address of the radio interface. Can be used to match radios to interface configurations. |
| **rx-chains** (*list of integers*) | IDs for radio chains available for receiving radio signals. |
| **tx-chains** (*list of integers*) | IDs for radio chains available for transmitting radio signals. |

### Registration table {#registration-table-1}

The registration table contains read-only information about associated wireless devices.

| Parameter | Description |
| :-- | :-- |
| **authorized** (*boolean*) (A) | True when the peer has successfully authenticated. |
| **auth-type** (*string*) | Authentication type used for the particular client. |
| **band** (*string*) | Band on which particular router is communicating with the AP. |
| **bytes** (*list of integers*) | Number of bytes in packets transmitted to a peer and received from it. |
| **interface** (*string*) | Name of the interface, which was used to associate with the peer. |
| **last-activity**(time) | last interface data tx/rx activity |
| **mac-address** (*MAC*) | The MAC address of the peer. |
| **packets** (*list of integers*) | Number of packets transmitted to a peer and received from it. |
| **tx-bits-per-second** (*integer*) | Rate of transmitted data to peer per second. |
| **rx-bits-per-second** (*integer*) | Rate of received data from peer per second. |
| **rx-rate** *(string*) | Bitrate of received transmissions from peer. |
| **signal** (*integer*) | Strength of signal received from the peer (in dBm). |
| **ssid** *(string*) | The SSID on which the client is connected. |
| **tx-rate** (*string*) | Bitrate used for transmitting to the peer. |
| **uptime** (*time interval*) | Time since association. |
| **vlan-id** (*integer*) | VLAN which is assigned by AP or RADIUS for the particular peer traffic. |
