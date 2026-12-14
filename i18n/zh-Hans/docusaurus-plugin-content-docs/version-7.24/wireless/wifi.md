---
title: "Wi-Fi 6 / 7 (802.11ax/be)"
description: 'This page introduces the WiFi configuration menu in RouterOS, covering basic setup for password-protected and OWE transition mode access points. It explains configuration profiles, security settings, and includes examples for resetting configurations.'
tags:
  - 'wifi'
  - 'configuration-profiles'
  - 'access-lists'
source: https://manual.mikrotik.com/docs/7.24/wireless/wifi
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T09:17:33.073Z"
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

scan 命令接受与 frequency-scan 命令相同的所有参数。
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

wps-client 命令用于从启用了 WPS 的 AP 获取认证信息。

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

| 属性 | 描述 |
| :-- | :-- |
| **band** (*2ghz-g* \| *2ghz-n* \| *2ghz-ax*\| *2ghz-be* \| *5ghz-a* \| *5ghz-ac* \| *5ghz-an* \| *5ghz-ax* \| *5ghz-be*\| *6ghz-ax* \| *6ghz-be*) | AP 将使用的频段和无线标准。默认为最新的受支持标准。<strong>请注意，频段支持受射频能力限制。</strong><br/> |
| **deprioritize-unii-3-4** (*no* \| *yes*) | 是否降低控制频率为 5720 或 5825-5885 MHz 的信道的优先级。某些客户端设备不支持这些信道，因此不宜自动选择它们。在 ETSI 监管域中默认为“yes”，其他地区默认为“no”。 <br/> |
| **frequency** (*list of numbers or number ranges*) | 对于处于 AP 模式的接口，指定在选择控制信道中心频率时要考虑的频率（单位为 MHz）。 <br/> 对于处于 station 模式的接口，指定用于扫描 AP 的频率。 <br/> 保持未设置（默认）时，将考虑射频支持且适用监管配置文件允许的所有频率。 <br/> 该参数可包含 1 个或多个以逗号分隔的十进制数值，或可选的、使用语法 RangeBeginning-RangeEnd:RangeStep 表示的数字范围。 <br/> 有效的 channel.frequency 值示例： <br/><ul><li>2412</li><li>2412,2432,2472</li><li>5180-5240:20,5500-5580:20</li></ul> |
| **preamble-puncturing** (*no \| yes; Default: **no***) | <br/> 为此接口启用针对 DFS/雷达的打孔支持（仅限 802.11be）。 <br/> 设置后，当检测到雷达信号存在时，接入点可以仅禁用（“打孔”）宽 80/160 MHz 信道中受影响的 20 MHz 部分，而不是切换整个信道。 <br/> 对于 80 MHz 信道，可对一个 20 MHz 子信道进行打孔。对于 160 MHz 信道，可对一个 20 MHz 子信道或一个 40 MHz 块进行打孔。 <br/><br/> 可在该接口的 <code>/interface/wifi/monitor</code> 输出中查看当前打孔状态，其中被打孔的子信道用字母 <code>o</code> 标记。 <br/> |
| **reselect-interval** (*time interval; Default: **disabled***) | 指定接口应运行“重新扫描信道可用性”并选择最合适信道使用的时间间隔。指定间隔后，系统将能够动态且随机地选择该间隔。这有助于避免多个 AP 同时扫描网络、选择同一信道并倾向于同时使用该信道的情况。reselect-interval 使用后台扫描。 <br/> 重新选择过程将综合考虑信道中的网络数量、信道使用情况以及与相邻信道中网络的重叠情况，选择最合适的信道。它可用于已定义频率列表的情况，也可在未设置 <code>frequency</code> 时使用——此时使用所有受支持的频率。 <br/> 示例： <br/><ul><li>01:00..01:30 → 将信道重新扫描设置为每 1 小时加最多 30 分钟随机时间运行一次。第一次可能在“1 小时 15 分钟”后运行重新扫描，之后可能是“1 小时 1 秒”，再之后可能是“1 小时 29 分钟 59 秒”……随机情况下，重新扫描会在每 1 小时到 1 小时 30 分钟之间发生一次。</li></ul> |
| **reselect-time** (*time interval; Default: **disabled***) | 指定接口应运行“重新扫描信道可用性”并选择最合适信道使用的时钟时间。指定时钟时间后，系统将能够动态且随机地选择该时间。这有助于避免多个 AP 同时扫描网络、选择同一信道并倾向于同时使用该信道的情况。reselect-time 使用后台扫描。 <br/> 重新选择过程将综合考虑信道中的网络数量、信道使用情况以及与相邻信道中网络的重叠情况，选择最合适的信道。它可用于已定义频率列表的情况，也可在未设置 <code>frequency</code> 时使用——此时使用所有受支持的频率。 <br/> 示例： <br/><ul><li>01:00..01:30 → 将信道重新扫描设置为每晚一次，在系统时钟时间 01:00 AM 到 01:30 AM 之间随机运行。</li><li>14:00..14:30 → 将信道重新扫描设置为每天（中午之后）一次，在系统时钟时间 14:00:00 到 14:30:00（或 2 PM 到 2:30 PM）之间随机运行。</li></ul> |
| **secondary-frequency** (*list of integers* \| *Default: **disabled***) | 对于拆分的 80+80MHz 信道，指定辅助 80MHz 段允许的中心频率。 <br/> 对于 320MHz 信道，指定允许的 320MHz 信道中心。 <br/> 未设置（默认）时，不限制信道选择。 <br/> 例如： <br/> 'width=20/40/80+80mhz frequency=5180' 将允许信道 42 与任何其他受支持的 80MHz 信道组合。'width=20/40/80+80mhz frequency=5180 secondary-frequency=5530' 将仅允许组合信道 42 和 106。 <br/> 'width=20/40/80/160/320mhz frequency=6115' 将允许使用信道 31 或 63。 <br/> 'width=20/40/80/160/320mhz frequency=6115 secondary-frequency=6265' 仅允许使用信道 63。 <br/> 有效的 <a href="https://en.wikipedia.org/wiki/List_of_WLAN_channels#5_GHz_(802.11a/h/n/ac/ax/be)" target="_blank" rel="noopener noreferrer">5GHz</a> 和 <a href="https://en.wikipedia.org/wiki/List_of_WLAN_channels#6_GHz_(802.11ax_and_802.11be)" target="_blank" rel="noopener noreferrer">6GHz</a> 信道列表请参阅此处。 |
| **skip-dfs-channels**  (*10min-cac* \| *all* \| *disabled; Default: **disabled***) | 是否避免使用需要进行信道可用性检查（监听是否存在雷达信号）的信道。 <br/><ul><li><em>10min-cac</em>：接口将避免使用需要 10 分钟 CAC 的信道</li><li><em>all </em>：接口将避免使用所有需要 CAC 的信道</li><li><em>disabled</em>：接口可选择任何受支持的信道，而不考虑 CAC 要求</li></ul> |
| **width** ( *20mhz* \| *20/40mhz* \| *20/40mhz-Ce* \| *20/40mhz-eC* \| *20/40/80mhz* \| *20/40/80+80mhz* \| *20/40/80/160mhz*\| *20/40/80/160/320mhz*) | 射频信道宽度。默认为射频硬件支持的最宽信道。 |

### 配置属性 {#configuration-properties}

本节包含与接口及相关射频的运行有关的属性。

| 属性 | 说明 |
| :-- | :-- |
| **antenna-gain**（*整数 0..30*） | 覆盖默认的天线增益。每个射频的 <em>主</em>接口会为使用同一射频的所有接口设置天线增益。 <br/> 该设置无法将天线增益覆盖为低于射频的最小天线增益。无默认值。 <br/> |
| **beacon-interval**（*时间间隔 100ms..1s；默认：**100ms***） | AP 信标帧之间的间隔。 <br/><br/>🛈 <strong>重要：</strong>802.11 标准以<em>时间单位</em>（1 TU = 1.024 ms）定义信标间隔。每配置 1 ms，实际信标间隔即为 1 TU。 <br/><br/>⚠️ <strong>警告：</strong>在同一射频上运行的每个 AP（即主 AP 及其所有“虚拟”/“从”AP）必须使用相同的信标间隔。 <br/> |
| **chains**（*整数列表 0..7*） | 用于接收信号的[射频链](https://en.wikipedia.org/wiki/RF_chain)。默认为对应射频硬件可用的所有链。 |
| **country**（*国家名称；默认：**Latvia***） | 确定对接口施加哪些监管域限制。 <br/><br/>⚠️ <strong>警告：</strong>必须正确设置该值，以符合当地法规并确保与其他设备的互操作性。 <br/><br/>在受控环境中，或您在所在地区拥有特殊使用许可时，可以选择 <code>country=Superchannel</code>（使用该国家配置时，路由器的 Tx 输出功率不受软件限制，路由器将输出其硬件芯片允许的最大功率，除非手动配置了 <code>tx-power</code> 将其调低）。对 <strong>wifi-qcom-ac</strong> 驱动无效。 |
| **distance** () | 最大链路距离（千米），远距离室外链路需要设置。该值应反映到距离设备最远的 AP 或 station 的距离。未配置时允许使用 2 km 链路。 <br/><br/>⚠️ <strong>警告：</strong><code>distance</code> 不被 wifi-qcom-ac 软件包使用。将 <code>distance</code> 设置为高于实际所需值可能会对吞吐量和延迟产生不利影响。 <br/> |
| **dtim-period**（*整数 1..255；默认：**1***） | DTIM 是信标帧的一部分，用于通知节能（休眠）的 station 有即将到来的组播和广播流量。 <br/> 当有处于省电模式的客户端设备连接到 AP 时，该设置配置发送组播或广播流量的周期。以信标间隔的倍数表示（例如，使用默认值 <code>dtim-period=1</code> 和 <code>beacon-interval=100ms</code> 时，每 1 x 100 ms = 100 ms 发送一次）。 <br/> 较高的值使客户端设备节省更多能量，但会增加网络延迟。较低的值使客户端更频繁地唤醒，消耗更多能量。 |
| **hide-ssid**（*no \| yes；默认：**no***） | <ul><li><em>yes</em> - AP 不在信标帧中包含其 SSID，也不回复带有广播 SSID 的探测请求。</li><li><em>no</em> - AP 在信标帧中包含其 SSID，并回复带有广播 SSID 的探测请求。</li></ul> |
| **hw-protection-mode**（*cts-to-self* \| none \| *rts-cts*） | 为减少帧冲突，可以使用： <br/><ul><li><em>cts-to-self</em> - 接口在发送 MPDU 前向自身地址发送 CTS 帧（以通知附近设备暂停相互抢占信道）；</li><li><em>none </em> - 接口不使用任何硬件保护机制；</li><li><em>rts-cts -</em> 接口在每个 MPDU 前发送 RTS 帧（RTS 之后是接收方发送的 CTS，随后才进行通信 - RTS 和 CTS 帧都能让其他设备暂停发送）；</li></ul> 默认（未设置）：接口在重传 MPDU 前发送 RTS 帧。 |
| **installation**（*indoor*\|*outdoor*；*默认*：**indoor**） | 安装在室外的设备将避免使用仅限室内的无线信道。 |
| **manager**（*capsman* \|*capsman-or-local* \| *local*；默认：**local**） | capsman - 接口将仅充当 CAP；<strong>不应</strong>通过 provisioning 规则将此选项传递给 CAP <br/> capsman-or-local - 接口将通过 CAPsMAN 获取配置，或者如果未启用 <code>/interface/wifi/cap</code>，则使用自身配置。 <br/> local - 接口不会联系 CAPsMAN 以获取配置。 |
| **max-clients**（*整数 1..1000；默认：**1000***） | 关联客户端的最大数量。 |
| **mode**（*ap* \| *station*） | 接口工作模式 <br/><ul><li><em>ap</em>（默认）- 接口作为接入点运行</li><li><em>station</em> - 接口作为客户端设备，扫描通告所配置 SSID 的接入点</li><li>station-bridge - 接口作为客户端设备并支持 4 地址帧格式，从而可将接口用作网桥端口</li><li>station-pseudobridge - 接口跟踪出站 IP 连接，并执行类似于 IP 伪装工作方式的 MAC 地址转换</li></ul><br/>🛈 <strong>重要：</strong>“wifi”的 station-bridge 模式与运行旧版“wireless”软件包的 AP 不兼容，反之亦然。 <br/><br/> |
| **multicast-enhance**（*enabled*\| *disabled；默认：**disabled***） | 启用 multicast-enhance 功能后，AP 会将每个组播寻址的 IP 或 IPv6 数据包转换为多个单播寻址帧，分别发往每个已连接的 station。这可能提高链路吞吐量和可靠性，因为与组播帧不同，单播会被 station 确认，并以更高的数据速率发送。 |
| **qos-classifier**（*dscp-high-3-bits*\| *priority；默认：**priority***） | 指定要遵循的 WMM 规则集。AP 和客户端根据分配给数据包的优先级（依据 WMM 规范）对数据包进行分类 → 1,2 - background；0,3 - best effort；4,5 - video；6,7 - voice。“更优”的接入类别获得信道访问权的概率更高（例如，当信道变为“空闲”后，语音帧的“退避”时间更短，从而确保它们比“较差”类别的帧更有可能被优先发送）。 <br/><ul><li>dscp-high-3-bits - 接口将使用等于 IP DSCP 字段最高 3 位值的 WMM 优先级发送数据包</li><li>priority - 接口将使用由 IP 防火墙或网桥过滤器设置的 WMM 优先级发送数据包<br/></li></ul><br/>🛈 <strong>重要：</strong>802.11ac 无线芯片组不支持 dscp-high-3-bits 分类器模式。对于 802.11ac 接口，请参阅<a href="/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority#set-vlan-or-wmm-priority-from-dscp">由优先级确定 DSCP</a>。 <br/><br/> |
| **ssid**（*字符串；默认：**no***） | 无线网络的名称，即 (E)SSID。 |
| **station-roaming**（*no \| yes；默认：**no***） | 运行在 station 或 station-bridge 模式的 Wifi 接口会定期扫描可漫游的候选 AP。到 AP 的信号越弱，扫描越频繁。如果找到信号更好的 AP，station 将漫游到该 AP。支持 FT，并且如果启用了 `steering.wnm`，station 将响应 BSS Transition Request。 |
| **tx-chains**（*整数列表 0..7*） | 用于发送信号的[射频链](https://en.wikipedia.org/wiki/RF_chain)。默认为对应射频硬件可用的所有链。 |
| **tx-power**（*整数 0..40*） | 接口发射功率（单位为 dBm）的限制。不能用于将功率设置为超过监管配置所施加的限制。默认未设置。 |

### Datapath 属性 {#datapath-properties}

与无线客户端设备之间的数据包转发相关的参数。

| Property | Description |
| :-- | :-- |
| **bridge** (*bridge interface*) | 要将接口作为网桥端口添加到的网桥接口。虚拟（“从属”）接口默认会添加到与其对应的主接口相同的网桥（如果存在）。主接口默认不会添加到任何网桥。 |
| **bridge-cost** (*integer; default: **10***) | 作为网桥端口添加时使用的网桥端口开销。 |
| **bridge-horizon** (*none* \| *integer; default: **none**)* | 作为网桥端口添加时使用的网桥 horizon 值。 |
| **client-isolation** (*no* \| *yes; default: **no***) | 确定连接到此接口的客户端设备是否（默认）与其他设备隔离。可使用访问列表规则按客户端覆盖此策略，因此一个 AP 可以同时存在隔离和非隔离客户端。来自隔离客户端的流量不会转发给其他客户端，来自非隔离客户端的单播流量也不会转发给隔离客户端。 |
| **interface-list** (*interface list; default: **no***) | 要将接口作为成员添加到的列表。 |
| **traffic-processing** (*on-cap \| on-capsman \| on-capsman-secure*) | 🛈 <strong>Important:</strong> 此设置仅在 <strong>7.21beta2</strong> 及更高版本中可用。 <br/><ul><li><code>on-cap</code>：CAP 自身负责处理所有 WiFi 流量（与任何独立 AP 相同）；</li><li><code>on-capsman</code>：CAP 的 WiFi 流量会被转发到通往 CAPsMAN 的伪隧道，由 CAPsMAN 负责 CAP 的流量处理；</li><li><code>on-capsman-secure</code>：CAP 的 WiFi 流量会被转发到通往 CAPsMAN 的加密伪隧道，由 CAPsMAN 负责 CAP 的流量处理。</li></ul><br/> 🛈 <strong>Important:</strong> 使用 <code>traffic-processing=on-capsman</code> 设置时请注意，由于 CAP 的所有 WiFi 流量现在都由 CAPsMAN 处理（被推送到 CAPsMAN），这会增加 CAPsMAN 的资源消耗（CPU 和 RAM 占用）。 <br/><br/> |
| **vlan-id** (none \| integer 1..4095; default: **none**) | 为连接到此接口的客户端设备分配的默认 VLAN ID（仅与处于 AP 模式的接口相关）。为客户端分配 VLAN ID 后，来自该客户端的流量会自动打上该 ID 标签，且只有带此 ID 标签的数据包才会转发给该客户端。 <br/><br/> ⚠️ <strong>Warning:</strong> 802.11ac 芯片组不支持此类 VLAN 标记，但可以在网桥设置中将其<a href="/docs/bridging-and-switching#vlan-example-trunk-and-access-ports">配置</a>为 VLAN 接入端口。 <br/> |

### 安全属性 {#security-properties}

与身份验证相关的参数。

| Property | Description |
| :-- | :-- |
| **authentication-types** (*list of wpa-psk, wpa2-psk, wpa2-psk-sha2, wpa-eap, wpa2-eap, wpa3-psk, owe, wpa3-eap, wpa3-eap-192*) | 要在接口上启用的身份验证类型。 <br/> 默认值为空列表（不进行身份验证，即开放网络）。 <br/> 配置口令会向默认列表添加 <em>wpa2-psk</em> 身份验证方法（如果接口为 AP），或同时添加 <em>wpa-psk</em> 和 <em>wpa2-psk</em>（如果接口为 station）。 <br/> 配置 <em>eap-username</em> 和 <em>eap-password</em> 会向默认列表添加 <em>wpa-eap and wpa2-eap</em> 身份验证方法。 |
| **beacon-protection** (*disabled*\| *enabled*) | 是否启用 beacon 完整性保护。支持情况取决于 'beacon-protection' 射频能力。 <br/> 对于 802.11be 接口默认启用。 |
| **connect-group** ( *string*) | 同一 connect group 内的 AP 不允许存在多于 1 个具有相同 MAC 地址的客户端设备。这是为了防止恶意的已授权用户截获发往其他用户的流量（“MacStealer”攻击），或通过伪造受害者的 MAC 地址实施拒绝服务攻击。 <br/> 对具有重复 MAC 地址的新连接的处理方式取决于所涉 AP 接口的 connect-priority。 <br/> 默认情况下，所有 AP 都被分配相同的 connect-group。 |
| **connect-priority** (accept-priority/hold-priority (*integers*)) | 如果客户端设备的 MAC 地址与另一 AP 上另一活动连接的 MAC 地址相同，这些参数决定如何处理该连接。 <br/>如果（AP2 的 accept-priority）&lt;（AP1 的 hold-priority），则连接到 AP2 会导致客户端从 AP1 被断开。<br/> 如果（AP2 的 accept-priority）=（AP1 的 hold-priority），则仅当无法再通过 AP1 访问该 MAC 地址时才允许连接到 AP2。<br/> 如果（AP2 的 accept-priority）&gt;（AP1 的 hold-priority），则不会接受连接到 AP2。 <br/><br/> 如果省略，hold-priority 与 accept-priority 相同。默认情况下，执行用户身份验证的 AP 比开放 AP 具有更高的优先级（整数值更小）。 |
| **dh-groups** (*list of 19, 20, 21*) | 在 SAE（WPA3）身份验证中使用的[椭圆曲线密码学组](http://www.iana.org/assignments/ipsec-registry/ipsec-registry.xhtml#ipsec-registry-10)标识符。 |
| **disable-pmkid** (*no* \| *yes; default: **no***) | 对于处于 AP 模式的接口，禁止在 EAPOL 帧中包含 PMKID。禁用 PMKID 可能导致使用它的客户端设备出现兼容性问题。<ul><li><em>yes</em> - 不在 EAPOL 帧中包含 PMKID。</li><li><em>no</em> - 在 EAPOL 帧中包含 PMKID。</li></ul> |
| **eap-accounting** (*no* \| *yes; default: **no***) | 为通过 EAP 身份验证的对端向 RADIUS 服务器发送计费信息。 <br/><br/>⚠️ <strong>Warning:</strong> 与 EAP 相关的属性仅与处于 station 模式的接口相关。AP 将 EAP 身份验证委托（透传）给 RADIUS 服务器。 <br/> |
| **eap-anonymous-identity** (*string; default: **none***) | 用于 EAP 外部身份验证的可选匿名身份。 |
| **eap-certificate-mode** (*dont-verify-certificate* \| *no-certificates* \| *verify-certificate* \| *verify-certificate-with-crl; default: **dont-verify-certificate***) | 处理 RADIUS 服务器 TLS 证书的策略。 <br/><ul><li>verify-certificate - 要求服务器具有有效证书。检查该证书是否由受信任的证书颁发机构签名。</li><li>dont-verify-certificate - 不对证书执行任何检查。</li><li>no-certificates - 尝试通过执行匿名 Diffie-Hellman 密钥交换来建立 TLS 隧道。在 RADIUS 服务器完全没有证书时使用。</li><li>verify-certificate-with-crl - 与 <em>verify-certificate</em> 相同，但还会通过检查证书吊销列表来验证证书是否有效。</li></ul> |
| **eap-methods** (*list of* *peap, tls, ttls*) | 用于身份验证的 EAP 方法。默认为所有支持的方法。 |
| **eap-password** (*string; default: **none***) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 在所选的 EAP 方法需要时使用的密码。 |
| **eap-tls-certificate** (*certificate; *default: **none***)* | 在所选的 EAP 身份验证方法需要时，要使用的设备证书存储中的证书名称或 ID。 |
| **eap-username** (*string; *default: **none***)* | 在所选的 EAP 方法需要时使用的用户名。 <br/><br/>⚠️ <strong>Caution:</strong> 配置加密算法时请务必小心。 <br/> 所有客户端设备都必须支持 AP 所使用的组加密算法才能连接，并且如果单播加密算法列表包含某些客户端设备（尤其是 Intel® 8260）不支持的算法，这些设备也会连接失败。 <br/> |
| **encryption** (*list of  ccmp, ccmp-256, gcmp, gcmp-256, tkip; default: **ccmp***) | 用于加密单播流量所支持的加密算法列表。 <br/> 默认为 <em>ccmp</em>。 <br/><br/>⚠️ <strong>Warning:</strong> 要使客户端设备能够在 2 个 AP 之间成功漫游，这些 AP 必须由同一 RouterOS 实例管理。有关如何集中管理多个 AP 的信息，请参阅 <a href="/docs/wireless/wifi/capsman">CAPsMAN</a><br/> |
| **ft** (*no \| yes: default: **no***) | 是否启用 802.11r 快速 BSS 切换（漫游）。 |
| **ft-mobility-domain** (*integer 0..65535; default: **44484 (0xADC4)***) | 快速 BSS 切换的移动域 ID。 |
| **ft-nas-identifier** (string of *2..96 hex characters*) | 快速 BSS 切换 PMK-R0 密钥持有者标识符。默认值：接口的 MAC 地址。 |
| **ft-over-ds** (*no* \| *yes; *default: **no****) | 是否启用通过 DS（分布式系统）进行的快速 BSS 切换。 |
| **ft-preserve-vlanid** (*no* \| *yes* ) | <ul><li>no - 当客户端通过 802.11r 快速 BSS 切换连接到此 AP 时，会根据接入和/或接口设置为其分配 VLAN ID</li><li>yes（默认）- 当客户端通过 802.11r 快速 BSS 切换连接到此 AP 时，会保留其在初始身份验证期间分配的 VLAN ID</li></ul> 当依赖 RADIUS 服务器为用户分配 VLAN ID 时，默认行为至关重要，因为 RADIUS 服务器仅用于初始身份验证。 |
| **ft-r0-key-lifetime** (*time interval 1s..6w3d12h15m; Default: **600000s (~7 days)***) | 快速 BSS 切换 PMK-R0 加密密钥的生命周期。 |
| **ft-reassociation-deadline** (*time interval 0..70s; default: **20s***) | 快速 BSS 切换的重关联期限。 |
| **group-encryption** (*ccmp* \| *ccmp-256* \| *gcmp* \| *gcmp-256* \| *tkip; default: **ccmp***) | 用于加密组播流量的加密算法。 |
| **group-key-update** (*time interval; default: **24 hours***) | 组临时密钥（用于加密广播流量的密钥）的更新间隔。 |
| **management-encryption** (*cmac* \| *cmac-256* \| *gmac* \| *gmac-256; default: **cmac***) | 用于加密受保护管理帧的加密算法。 |
| **management-protection** (*allowed* \| *disabled* \| *required*) | 是否使用 802.11w 管理帧保护。<strong>与标准 wireless 软件包中的管理帧保护不兼容</strong>。 <br/> 默认值取决于所选的身份验证类型。WPA2 允许使用管理帧保护，WPA3 则要求使用。 |
| **multi-passphrase-group** (*string*) | 要使用的 `/interface/wifi/security/multi-passphrase/` 组名称。在安全配置文件中只能定义一个组。 |
| **owe-transition-interface** (*interface* \| *auto*) | 在 OWE 过渡模式下运行时，要作为匹配 AP 通告其 MAC 地址和 SSID 的接口名称。 <br/> 将值设为 'auto' 会使 RouterOS 尝试自动匹配同一射频上的开放 AP 和 OWE AP。 <br/> 在设置提供 OWE、同时又要兼容不支持该标准的旧设备的开放 AP 时必需。请参阅<a href="#basic-configuration">上文的配置示例</a>。 |
| **passphrase** (*string of up to 63 characters*) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于 PSK 身份验证类型的口令。默认为空字符串 - ""。 <br/> WPA-PSK 和 WPA2-PSK 身份验证至少需要 8 个字符，而 WPA3-PSK 没有最小口令长度限制。 |
| **sae-anti-clogging-threshold** (*disabled* \| *integer; default: **5***) | 由于 SAE（WPA3）关联会大量占用 CPU 资源，用伪造的身份验证请求淹没 AP 就构成了一种可行的拒绝服务攻击。 <br/> 此参数通过指定正在进行中的 SAE 身份验证阈值来缓解此类攻击：达到阈值时，AP 会开始要求客户端设备在其身份验证请求中包含绑定到其 MAC 地址的 cookie。之后，AP 只处理包含有效 cookie 的身份验证请求。 |
| **sae-max-failure-rate** (*disabled* \| *integer; default: **40***) | 每分钟失败的 SAE（WPA3）关联速率，达到该值时 AP 将停止处理新的关联请求。 |
| **sae-pwe** (*both* \| *hash-to-element* \| *hunting-and-pecking; default: **both***) | 用于推导 SAE 密码元素所支持的方法。 |
| **wps** (*disabled* \| *push-button; default: **push-button***) | <ul><li><em>push-button</em> - 调用 'wps-push-button' 命令后，AP 将在 2 分钟内接受 WPS 身份验证。物理 WPS 按钮功能尚未实现。</li><li><em>disabled </em>- AP 将不接受 WPS 身份验证</li></ul> |

### 安全 multi-passphrase 属性 {#security-multi-passphrase-properties}

`/interface/wifi/security/multi-passphrase`

`multi-passphrase` 允许使用 PPSK，即私有预共享密钥。可通过创建 access list 条目并设置 `multi-passphrase-group` 名称来使用，也可将该组分配给接口所使用的安全配置文件。

支持的密码短语总数上限为 10000。该上限由所有接口共用。当接口关联了 multi-passphrase 组时，接口启用后会开始缓存指定组中的全部密码短语。缓存进行期间，认证速度会变慢。缓存完成后，使用 multi-passphrase 组不会再带来可察觉的额外延迟。

如果通过 access-list 应用 `multi-passphrase-group`，则缓存会在首次匹配到该组时开始，并持续到匹配到密码短语为止。

如果单个 group 下有数千条可能的 passphrase 条目，缓存完成可能需要几分钟，具体取决于设备配置和型号。

:::info
WPA3-PSK 认证类型不支持 multi-passphrase。
:::

| 属性 | 说明 |
| :-- | :-- |
| **group**（*string*） | 将 group 分配给安全配置文件或访问列表，即可使用其下定义的所有 passphrase |
| **passphrase**（*最长 63 个字符的字符串*）*[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于 PSK 认证类型的 passphrase。多个用户可使用相同的 passphrase。<br/> 与 WPA3-PSK 不兼容。 |
| **vlan-id**（*整数 0..4095；默认：**none***） | 将分配给使用此 passphrase 的客户端的 vlan-id <br/><br/> ⚠️ <strong>注意：</strong>仅在 wifi-qcom 接口上受支持。如果 wifi-qcom-ac AP 的客户端使用带关联 vlan-id 的 passphrase，该客户端将无法加入。 |
| **expires**（*日期和时间*；“YYYY-MM-DD HH:SS”） | 此条目中指定的 passphrase 的过期日期和时间不会影响整个 group。到期后，使用该 passphrase 的现有客户端将被断开，新客户端也将无法使用它连接。如果未设置，则该 passphrase 可无限期使用。 |
| **isolation**（*yes* \| *no*；默认：**no**） | 确定使用该 passphrase 的客户端设备是否与 AP 上的其他客户端隔离。来自隔离客户端的流量不会转发给其他客户端，来自非隔离客户端的单播流量也不会转发给隔离客户端。 |
| **disabled**（*yes* \| *no*；默认：**no**） |  |

### Steering 属性 {#steering-properties}

:::info
自 7.21 起，支持非请求的 802.11v BSS 转换管理请求功能。
:::

此类属性控制向客户端设备通告潜在漫游候选的机制。

| 属性 | 说明 |
| :-- | :-- |
| **2g-probe-delay**(*no* \| *yes*; Default: *no*) | 如果 <br/><ol><li>在 2.4GHz AP 上将该属性设置为 <em>yes</em>，并且</li><li>该 AP 与至少一个 5GHz AP 位于同一引导邻居组中，</li></ol> 则该 2.4GHz AP 将放弃响应每个客户端在 60 秒间隔内、信噪比 &gt; 35 dB 的前 3 个探测请求。 <br/> |
| **neighbor-group** (*string*) | 发送邻居报告和 BSS 转换管理请求时，AP 会将其邻居组内的所有其他 AP 列为潜在的漫游候选。 <br/> 默认情况下，会为每一组具有相同 SSID 和认证设置的 AP 创建动态邻居组。工作在 5GHz 频段的 AP 会被标记为优先于工作在 2.4GHz 频段的 AP。 <br/> 如果使用 EAP，则不会创建动态邻居组，需要手动定义。 <br/><br/> |
| **rrm** (*no* \| *yes; Default: **yes***) | 启用 802.11k 邻居报告的发送。 <br/> 当设备希望“探测/绘制”其周围环境时，客户端可以向 AP 请求“邻居报告”（客户端设备可以保存该报告，并在当下或之后据此漫游）。 |
| **transition-threshold** (*integer; Default: **-80***) | 设置发送非请求的 802.11v BSS 转换管理请求的 RSSI 阈值。如果客户端设备在 `transition-threshold-time` 时长内持续“低于”配置的阈值，则会被标记为“转换候选”。 |
| **transition-threshold-time** (*time interval; Default: **10***) | 定义客户端设备持续“低于”配置的 `transition-threshold` 值多久（以秒计）后会被标记为“转换候选”。 |
| **transition-request-period** (*time interval; Default: **30***) | 定义时间间隔（以秒计）：如果客户端设备是“转换候选”，AP 将按此间隔向其发送非请求的 802.11v BSS 转换管理请求。 <br/> 例如，使用默认值（30 秒）时，每隔 30 秒向客户端发送一个请求，共发送 <code>transition-request-count</code> 个请求。 |
| **transition-request-count** (*count, unlimited; Default: **3***) | 定义应向被标记为“转换候选”的客户端发送多少个非请求的 802.11v BSS 转换管理请求。客户端获得“转换候选”状态后，会立即发送一个请求（“-1”计数），其余的“计数”则每隔 <code>transition-request-period</code> 发送一次。 <br/> 例如，使用默认值（3）时，客户端获得“转换候选”状态时发送第 1 个请求；<code>transition-request-period</code> 秒后发送第 2 个请求，再经过一个 <code>transition-request-period</code> 后发送第 3 个（最后一个）请求。 <br/> 如果希望不限请求数量，请设置为 <code>unlimited</code>。 |
| **transition-time** (*time interval, immediate \| unlimited; Default: **unlimited***) | 定义客户端设备在被强制解除认证前可以保持“转换候选”状态的时长。它可以是 <code>time interval</code>（以秒计：一旦设备成为“转换候选”即开始计时，时间到后对客户端解除认证）、<code>immediate</code>（客户端成为“转换候选”后立即解除认证）或 <code>unlimited</code>（从不强制客户端，而是每隔 <code>transition-request-period</code> 秒持续发送 <code>transition-request-count</code> 数量的转换请求）。 <br/><br/>🛈 <strong>重要：</strong>请注意，当 <code>transition-time=immediate</code> 时，<code>transition-request-period</code> 和 <code>transition-request-count</code> 将失去作用，因为客户端在 <code>transition-threshold-time</code> 后会立即被解除认证。 <br/><br/> |
| **wnm** (*no* \| *yes; Default: **yes***) | 启用发送客户端所请求的 802.11v BSS 转换管理请求。 <br/> 客户端可以请求包含“邻居列表”的“漫游建议”数据包，以帮助设备切换 AP。客户端设备可以接受该建议并立即漫游，也可以忽略该建议并保持当前连接。 |

:::info
请注意，**客户端可以忽略 BSS 转换管理请求**。BSS 转换请求只是给客户端的一个“建议”，让其寻找信号更好的其他 AP。收到转换请求后，完全由客户端决定是切换 AP 还是保持与当前 AP 的连接。
:::

:::info
**主动请求的 802.11v BSS 转换管理请求行为：**

主动请求的 802.11v BSS 转换管理数据包会应客户端自身请求发送给客户端。客户端设备“请求” AP 提供“漫游建议”（附带“邻居列表”），AP 则响应一个转换请求（其中包含“邻居列表”）。
:::

:::info
**未经请求的 802.11v BSS 转换管理请求行为：**

未经请求的 802.11v 请求会在不等待客户端发起请求的情况下发送给客户端。即使客户端并未请求，该请求也会发送。

如果客户端的信号低于 `transition-threshold`（默认值：-80 dBm）且持续时间超过 `transition-threshold-time`（默认值：10 s），则客户端会被标记为“转换候选者”。如果客户端的信号高于 `transition-threshold`，则移除客户端的“转换候选者”状态。

如果客户端是“转换候选者”，则会开始接收**未经请求的 802.11v BSS 转换管理请求**数据包（这些数据包“建议”客户端迁移到附近的其他 AP）。第一个此类数据包会在客户端状态变为“转换候选者”后立即发送，后续数据包则每隔 `transition-request-period`（默认值：30 s）发送一次。总共会发送 `transition-request-count`（默认值：3）个转换请求，之后 AP 将停止建议转换（除非配置了 `transition-request-count=unlimited`，这会使 AP 不间断地发送请求，每隔 `transition-request-period` 发送一个请求）。`transition-request-count` 指定的数量用完后，客户端只有在自身发起请求后，或者在取消标记并再次被标记为“转换候选者”后，才会收到下一个转换请求。

`transition-time` 的值定义客户端设备在被强制断开之前，可以作为“转换候选者”保持多久。`transition-time` 的可能值：**unlimited**（按照 `transition-request-count` 的数量，使用 `transition-request-period` 继续发送转换请求，并且永不强制对客户端执行去认证）、以秒为单位的 **configurable time**（使用 `transition-request-period` 间隔和 `transition-request-count` 数量继续发送转换请求，然后在配置的 `transition-time` 用完后断开客户端），以及 **immediate**（当客户端成为“转换候选者”时，向客户端发送转换请求，并立即断开它）。
:::

### 其他属性 {#miscellaneous-properties}

| 属性 | 说明 |
| :-- | :-- |
| **arp** (*disabled* \| *enabled* \| *local-proxy-arp*  \| *proxy-arp* \| *reply-only; default: **enabled**)* | Address Resolution Protocol 模式：<ul><li><em>disabled</em>：接口将不使用 ARP</li><li><em>enabled</em>：接口将使用 ARP</li><li><em>local-proxy-arp</em>：路由器在接口上执行代理 ARP，并向同一接口发送应答</li><li><em>proxy-arp</em>：路由器在接口上执行代理 ARP，并向其他接口发送应答</li><li><em>reply-only</em>：接口仅应答来自匹配 IP 地址/MAC 地址组合的请求，这些组合以静态条目形式录入 <a href="/docs/network-management/arp"> ARP</a> 表。动态条目不会自动存储到 ARP 表中。因此，要使通信成功，必须已存在有效的静态条目。</li></ul> |
| **arp-timeout** (*time interval* \| *'auto'; default: **30s***) | 确定动态添加的 ARP 表条目自上次从相应 IP 地址收到数据包以来被视为有效的时长。值 *auto* 等于 *`/ip/settings`* 中的 *arp-timeout* 值，该值默认为 30s。 |
| **disable-running-check** *(no* \| *yes; default: **no***) | <ul><li><em>yes</em>：只要接口未禁用，接口的 <em>r</em><em>unning </em>属性就为 true</li><li><em>no</em>：仅当接口已与另一台设备建立链路时，接口的 <em>running</em> 属性才为 true</li></ul> |
| **disabled** *(no \| yes; default: **yes**)* |  |
| **mac-address** (*MAC*) | 用于接口的 MAC 地址（BSSID）。<br/> 硬件接口默认使用关联无线接口的 MAC 地址。<br/> 虚拟接口的默认 MAC 地址通过以下方式生成：<br/><ol><li>取关联主接口的 MAC 地址</li><li>将第一个八位组的次低有效位设置为 1，从而得到<a href="https://en.wikipedia.org/wiki/MAC_address#Ranges_of_group_and_locally_administered_addresses" rel="nofollow">本地管理 MAC 地址</a></li><li>如有必要，递增地址的最后一个八位组，以确保其不与设备上另一个接口的地址重叠</li></ol> |
| **mtu** *(integer [32..2290]; Default: **1500**)* | 第 3 层最大传输单元。 |
| **mld-interface** (*interface; default: **none***) | 指定所属的 MLD（Multi-Link Device）接口。当两个或更多 Wi-Fi 接口被分配到同一个 MLD 接口（例如 *mld-interface=mld1*）时，它们会作为单个逻辑 AP MLD 协同工作，从而启用多链路操作（MLO）。MLD 接口是逻辑数据转发点——流量在 MLD 接口层面处理，而不是在各个关联的 Wi-Fi 接口上处理。所有关联的 Wi-Fi 接口必须共享同一 SSID，并且所有参与的射频必须属于同一设备。MLO 需要兼容的 Wi-Fi 7 (802.11be) 硬件。 |
| **mld-name** (*string*) | 用于将此接口指定为 MLD 接口的唯一标识符。手动创建 MLD 接口时，必须显式设置且保持唯一。 |
| **l2mtu** *(integer [32..2290]; Default: **2290**)* | 第 2 层最大传输单元。 |
| **master-interface** (*interface; default: **none***) | 每个无线射频上都可以同时运行多个接口配置。<br/> 其中只有一个配置决定射频的状态（是否启用、使用哪个频率等）。此“主”接口<em>绑定</em>到具有对应 <em>radio-mac.</em> 的射频。<br/> 要在射频上创建额外的（“虚拟”）接口配置，需要将它们<em>绑定</em>到对应的主接口。 |
| **name** (*string*) | 接口的名称。默认为 *wifiN*，其中 *N* 是尚未用于命名接口的最小整数。 |

### 只读属性 {#read-only-properties}

| 属性 | 说明 |
| :-- | :-- |
| **bound** (*boolean*) (B) | 对于当前可供 WiFi manager 使用的 <em>master</em> 接口，为 True。<br/>对于虚拟接口（配置关联到 master 接口），当接口本身及其 master 接口均未禁用，且 <em>master</em> 接口具有 bound 标志时，为 True。 |
| **cap** (string) | 如果此路由器是 CAPsMAN，且接口不属于本设备本身，而属于受 CAPsMAN 控制的 CAP 设备，则显示该 CAP 设备的信息。 |
| **default-name** (*string*) | 接口的默认名称。 |
| **inactive** (*boolean*) (I) | 对于处于 AP 模式的接口，当其已选择用于工作的信道时（即配置已成功应用），为 False。<br/>对于处于 station 模式的接口，当其已连接到 AP 时（即配置已成功应用，并且已找到设置匹配的 AP），为 False。<br/>其他情况下为 True。 |
| **master** (*boolean*) (M) | 对于路由器自身的物理接口，或在作为 CAPsMAN 运行时检测到的 CAP，为 True。<br/>对于虚拟接口，为 False。 |
| **radio-mac** (*MAC*) | 关联射频的 MAC 地址。 |
| **running** (*boolean*) (R) | 当接口已与其他设备建立链路时，为 True。<br/>如果 <em>disable-running-check</em> 设置为 'yes'，则只要接口未禁用，就为 true。 |

### 访问列表 {#access-list-1}

过滤参数：

| 参数 | 描述 |
| :-- | :-- |
| **interface** (*interface* \| *interface-list* \| *any; default: **any***) | 当连接发生在指定接口或属于指定列表的接口上时匹配。 |
| **mac-address** (*MAC address; default: **none***) | 当客户端设备具有指定的 MAC 地址时匹配。 |
| **mac-address-mask** (*MAC address*) | 修改 <strong>mac-address</strong> 参数，使其在等于客户端 MAC 地址与给定地址掩码执行按位 AND 运算的结果时匹配。<br/> 默认值：FF:FF:FF:FF:FF:FF（即客户端 MAC 地址必须与 <strong>mac-address</strong> 的值完全匹配） |
| **signal-range** (*min..max*) | 当来自客户端设备的接收信号强度处于给定范围内时匹配。允许值：'-120..120' |
| **ssid-regexp** (*regex*) | 当给定正则表达式与 SSID 相匹配时匹配。 |
| **time** (*start-end,days*) | 在指定的每日时间段和（可选的）星期几内匹配。允许值：0s-1d |
| **multi-passphrase-group** (*string*) | 将要使用的 `/interface/wifi/security/multi-passphrase/` 组的名称。一个访问列表条目下只能设置一个组。 |

动作参数：

| 参数 | 描述 |
| :-- | :-- |
| **allow-signal-out-of-range** *(time period \| always; default: **0s**)* | 已连接对等端的信号强度在断开连接之前，允许超出 <strong>signal-range</strong> 参数所要求范围的时间长度。<br/> 如果该值设置为 'always'，则仅在关联期间检查对端信号强度。 |
| **action** (*accept* \| *reject* \| *query-radius; default: **accept***) | 是否授权连接 <br/><ul><li><em>accept</em> - 允许连接</li><li><em>reject</em> - 不允许连接</li><li><em>query-radius</em> - 如果对客户端的 MAC 地址进行 MAC 地址认证成功，则允许连接</li></ul> |
| **client-isolation** (*no* \| *yes; default: **none***) | 是否将客户端与连接到同一 AP 的其他客户端 [isolate](/docs/wireless#datapath-properties)。 |
| **passphrase** (*string; *default: **none***) [sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 使用给定值覆盖默认密码短语。 |
| **radius-accounting** (*no* \| *yes; *default: **none***)* | 使用给定值覆盖默认的 RADIUS 计费策略。 |
| **vlan-id** (*none* \| *integer 1..4095; *default: **none***)* | 为匹配的客户端分配给定的 [VLAN ID](/docs/wireless#datapath-properties)。 |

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
