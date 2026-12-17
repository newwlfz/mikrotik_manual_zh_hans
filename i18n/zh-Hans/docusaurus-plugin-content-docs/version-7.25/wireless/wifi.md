---
title: "Wi-Fi 6 / 7 (802.11ax/be)"
description: "本页介绍 RouterOS 中的 WiFi 配置菜单，涵盖受密码保护的接入点和 OWE 过渡模式接入点的基本设置。文中说明了配置模板与安全设置，并包含重置配置的示例。"
tags:
  - 'wifi'
  - 'configuration-profiles'
  - 'access-lists'
source: https://manual.mikrotik.com/docs/7.25/wireless/wifi
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T13:14:22.564Z"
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

## WiFi Terminology

继续之前，先熟悉一下理解该菜单运行方式所需的重要术语。这些术语将在全文使用。

- **Profile**：指在以下某个 WiFi 子菜单下创建的配置预设：**aaa**、**channel**、**security**、**datapath** 或 **interworking**。
- **Configuration profile**：在 `/interface/wifi/configuration` 下定义的配置预设，可引用多个 profile。
- **Station**：无线客户端。

## 基础配置 {#basic-configuration}

完全配置兼容设备的最简单方法是使用 `/interface/wifi/network` 菜单，该菜单将 SSID、security、datapath 和 radio 设置整合到单个配置实体中。也可以按照下方示例所示，按接口应用设置。

### Network

网络将应用于与其 `labels` 匹配的 WiFi 接口。如果未指定 `labels`，则网络的配置将应用于所有接口。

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

#### 网络 radio 属性 {#network-radio-properties}

`/interface/wifi/network/radio` 下的各射频设置：

| 属性 | 描述 |
| :-- | :-- |
| **labels** (*object*) | 按指定的标签将无线电配置与物理无线电匹配。 |
| **extra-labels** (*multi string*) | 用于匹配的附加标签，是对主 `labels` 字段的扩展。 |
| **disabled** (*no* \| *yes; default: **no***) | 该无线电条目是否被禁用。 |

无线电参数（country、band、frequency、width、chains、power 等）使用 [Channel Properties](#channel-properties) 和 [Configuration Properties](#configuration-properties) 中所述的相同属性。

### Basic password-protected AP

在每台设备上都可以直接按接口进行配置；当 `/interface/wifi/network` 菜单不可用，或需要按接口进行覆盖设置时，这种方式仍完全受支持。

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

### WPS client

wps-client 命令用于从启用了 WPS 的 AP 获取认证信息。

```ros
/interface/wifi/wps-client/wifi1
```

### WPS server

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

### AAA properties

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

| 属性 | 说明 |
| :-- | :-- |
| **authentication-types** (*list of wpa-psk, wpa2-psk, wpa2-psk-sha2, wpa-eap, wpa2-eap, wpa3-psk, owe, wpa3-eap, wpa3-eap-192*) | 要在接口上启用的认证类型。 <br/> 默认值为空列表（不进行认证，即开放网络）。 <br/> 配置口令会将 <em>wpa2-psk</em> 认证方式添加到默认列表（如果接口是 AP），或同时添加 <em>wpa-psk</em> 和 <em>wpa2-psk</em>（如果接口是 station）。 <br/> 配置 <em>eap-username</em> 和 <em>eap-password</em> 会将 <em>wpa-eap 和 wpa2-eap</em> 认证方式添加到默认列表。 |
| **beacon-protection** (*disabled*\| *enabled*) | 是否启用 beacon 完整性保护。是否支持取决于 'beacon-protection' 射频能力。 <br/> 对于 802.11be 接口，默认启用。 |
| **connect-group** ( *string*) | 同一 connect group 内的 AP 不允许存在超过 1 个具有相同 MAC 地址的客户端设备。这可防止恶意的已授权用户拦截发往其他用户的流量（“MacStealer”攻击），或通过伪造受害者的 MAC 地址实施拒绝服务攻击。 <br/> 对具有重复 MAC 地址的新连接的处理方式，取决于所涉及 AP 接口的 connect-priority。 <br/> 默认情况下，所有 AP 都被分配相同的 connect-group。 |
| **connect-priority** (accept-priority/hold-priority (*integers*)) | 如果客户端设备的 MAC 地址与到另一 AP 的另一条活动连接的 MAC 地址相同，这些参数决定如何处理该连接。 <br/>如果（AP2 的 accept-priority）&lt;（AP1 的 hold-priority），则连接到 AP2 会导致客户端从 AP1 被断开。<br/> 如果（AP2 的 accept-priority）=（AP1 的 hold-priority），则仅当无法再通过 AP1 访问该 MAC 地址时，才允许连接到 AP2。<br/> 如果（AP2 的 accept-priority）&gt;（AP1 的 hold-priority），则不会接受到 AP2 的连接。 <br/><br/> 如果省略，hold-priority 与 accept-priority 相同。默认情况下，执行用户认证的 AP 比开放 AP 具有更高的优先级（整数值更小）。 |
| **dh-groups** (*list of 19, 20, 21*) | 用于 SAE（WPA3）认证的[椭圆曲线密码学分组](http://www.iana.org/assignments/ipsec-registry/ipsec-registry.xhtml#ipsec-registry-10)标识符。 |
| **disable-pmkid** (*no* \| *yes; default: **no***) | 对于 AP 模式下的接口，禁用 EAPOL 帧中包含 PMKID。禁用 PMKID 可能导致使用它的客户端设备出现兼容性问题。<ul><li><em>yes</em> - 不在 EAPOL 帧中包含 PMKID。</li><li><em>no</em> - 在 EAPOL 帧中包含 PMKID。</li></ul> |
| **eap-accounting** (*no* \| *yes; default: **no***) | 为通过 EAP 认证的对端向 RADIUS 服务器发送计费信息。 <br/><br/>⚠️ <strong>警告：</strong>与 EAP 相关的属性仅适用于 station 模式下的接口。AP 将 EAP 认证委托（透传）给 RADIUS 服务器。 <br/> |
| **eap-anonymous-identity** (*string; default: **none***) | 用于 EAP 外部认证的可选匿名身份。 |
| **eap-certificate-mode** (*dont-verify-certificate* \| *no-certificates* \| *verify-certificate* \| *verify-certificate-with-crl; default: **dont-verify-certificate***) | 处理 RADIUS 服务器 TLS 证书的策略。 <br/><ul><li>verify-certificate - 要求服务器具有有效证书。检查该证书是否由受信任的证书颁发机构签名。</li><li>dont-verify-certificate - 不对证书执行任何检查。</li><li>no-certificates - 尝试通过执行匿名 Diffie-Hellman 密钥交换来建立 TLS 隧道。在 RADIUS 服务器完全没有证书时使用。</li><li>verify-certificate-with-crl - 与 <em>verify-certificate</em> 相同，但还会通过检查证书吊销列表来验证证书是否有效。</li></ul> |
| **eap-methods** (*list of* *peap, tls, ttls*) | 用于认证的 EAP 方法。默认为所有支持的方法。 |
| **eap-password** (*string; default: **none***) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 当所选的 EAP 方法需要时使用的口令。 |
| **eap-tls-certificate** (*certificate; *default: **none***)* | 当所选的 EAP 认证方法需要时，要使用的设备证书存储中证书的名称或 id。 |
| **eap-username** (*string; *default: **none***)* | 当所选的 EAP 方法需要时使用的用户名。 <br/><br/>⚠️ <strong>注意：</strong>配置加密算法时请务必小心。 <br/> 所有客户端设备必须支持 AP 用于连接的组加密算法，并且如果单播加密算法列表包含某些客户端设备不支持的算法，这些设备（尤其是 Intel® 8260）也将无法连接。 <br/> |
| **encryption** (*list of  ccmp, ccmp-256, gcmp, gcmp-256, tkip; default: **ccmp***) | 用于加密单播流量所支持的加密算法列表。 <br/> 默认为 <em>ccmp</em>。 <br/><br/>⚠️ <strong>警告：</strong>要使客户端设备能在 2 个 AP 之间成功漫游，这些 AP 必须由同一个 RouterOS 实例管理。有关如何集中管理多个 AP 的信息，请参阅 <a href="/docs/wireless/wifi/capsman">CAPsMAN</a><br/> |
| **ft** (*no \| yes: default: **no***) | 是否启用 802.11r 快速 BSS 转换（漫游）。 |
| **ft-mobility-domain** (*integer 0..65535; default: **44484 (0xADC4)***) | 快速 BSS 转换的移动域 ID。 |
| **ft-nas-identifier** (string of *2..96 hex characters*) | 快速 BSS 转换 PMK-R0 密钥持有者标识符。默认值：接口的 MAC 地址。 |
| **ft-over-ds** (*no* \| *yes; *default: **no****) | 是否启用通过 DS（分布式系统）的快速 BSS 转换。 |
| **ft-preserve-vlanid** (*no* \| *yes* ) | <ul><li>no - 当客户端通过 802.11r 快速 BSS 转换连接到此 AP 时，会根据 access 和/或接口设置为其分配 VLAN ID</li><li>yes（默认）- 当客户端通过 802.11r 快速 BSS 转换连接到此 AP 时，会保留其在初始认证期间被分配的 VLAN ID</li></ul> 当依赖 RADIUS 服务器为用户分配 VLAN ID 时，默认行为至关重要，因为 RADIUS 服务器仅用于初始认证。 <br/> 不受 <strong>wifi-qcom-ac</strong> 驱动支持。 |
| **ft-r0-key-lifetime** (*time interval 1s..6w3d12h15m; Default: **600000s (~7 days)***) | 快速 BSS 转换 PMK-R0 加密密钥的生命周期。 |
| **ft-reassociation-deadline** (*time interval 0..70s; default: **20s***) | 快速 BSS 转换的重关联截止时间。 |
| **group-encryption** (*ccmp* \| *ccmp-256* \| *gcmp* \| *gcmp-256* \| *tkip; default: **ccmp***) | 用于加密组播流量的加密算法。 |
| **group-key-update** (*time interval; default: **24 hours***) | 组临时密钥（用于加密广播流量的密钥）的更新间隔。 |
| **management-encryption** (*cmac* \| *cmac-256* \| *gmac* \| *gmac-256; default: **cmac***) | 用于加密受保护管理帧的加密算法。 |
| **management-protection** (*allowed* \| *disabled* \| *required*) | 是否使用 802.11w 管理帧保护。<strong>与标准 wireless 软件包中的管理帧保护不兼容</strong>。 <br/> 默认值取决于所选认证类型的值。WPA2 允许使用管理帧保护，WPA3 则要求使用。 |
| **multi-passphrase-group** (*string*) | 将使用的 `/interface/wifi/security/multi-passphrase/` 组的名称。在安全配置文件下只能定义一个组。 |
| **owe-transition-interface** (*interface* \| *auto*) | 在 OWE 过渡模式下运行时，要作为匹配 AP 通告其 MAC 地址和 SSID 的接口名称。 <br/> 将值设置为 'auto' 会让 RouterOS 尝试自动匹配同一射频上的开放 AP 和 OWE AP。 <br/> 在设置提供 OWE、同时也要与不支持该标准的旧设备配合使用的开放 AP 时必需。请参阅<a href="#basic-configuration">上方的配置示例</a>。 |
| **passphrase** (*string of up to 63 characters*) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 用于 PSK 认证类型的口令。默认为空字符串 - ""。 <br/> WPA-PSK 和 WPA2-PSK 认证至少需要 8 个字符，而 WPA3-PSK 没有最小口令长度限制。 |
| **sae-anti-clogging-threshold** (*disabled* \| *integer; default: **5***) | 由于 SAE（WPA3）关联会大量占用 CPU 资源，用伪造的认证请求淹没 AP 会形成一种可行的拒绝服务攻击。 <br/> 此参数提供了一种缓解此类攻击的方法：指定正在进行中的 SAE 认证阈值，达到该阈值时，AP 将开始要求客户端设备在其认证请求中包含绑定到其 MAC 地址的 cookie。之后，它只处理包含有效 cookie 的认证请求。 |
| **sae-max-failure-rate** (*disabled* \| *integer; default: **40***) | 每分钟失败的 SAE（WPA3）关联速率，达到该速率时 AP 将停止处理新的关联请求。 |
| **sae-pwe** (*both* \| *hash-to-element* \| *hunting-and-pecking; default: **both***) | 用于派生 SAE 密码元素所支持的方法。 |
| **wps** (*disabled* \| *push-button; default: **push-button***) | <ul><li><em>push-button</em> - 调用 'wps-push-button' 命令后，AP 将在 2 分钟内接受 WPS 认证。物理 WPS 按钮功能尚未实现。</li><li><em>disabled </em>- AP 将不接受 WPS 认证</li></ul> |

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

### 频率扫描 {#frequency-scan-1}

运行 frequency-scan 命令可获取可用信道的射频状况信息。
命令参数：

| 参数 | 说明 |
| :-- | :-- |
| **duration**（*时间间隔；默认值：**none***） | 执行扫描后在退出前持续的时间。适用于非交互式使用。 |
| **freeze-frame-interval**（*时间间隔；默认值：**1s***） | 更新命令输出的时间间隔。 |
| **frequency**（*频率/范围列表*） | 要执行扫描的频率。详情请参阅上文的 [channel.frequency 参数语法](#channel-properties)。默认为所有支持的频率。 |
| **number**（*字符串*；*默认值*：**none**） | 用于执行扫描的接口名称或内部 ID。必填。 |
| **rounds**（*整数*；*默认值*：**none**） | 在退出前遍历可扫描频率列表的次数。适用于非交互式使用。 |
| **save-file**（*字符串*；*默认值*：**none**） | 用于保存输出的文件名。 |

输出参数：

| 参数 | 说明 |
| :-- | :-- |
| **channel** (*integer*) | 所扫描信道的频率（MHz）。 |
| **networks** (*integer*) | 在该信道上检测到的接入点数量。 |
| **load** (*integer*) | 扫描期间该信道处于忙碌状态的时间百分比。 |
| **nf** (integer) | 该信道的噪声本底（dBm）。 |
| **max-signal** (*integer*) | 在该信道中检测到的 AP 的最大信号强度（dBm）。 |
| **min-signal** (*integer*) | 在该信道中检测到的 AP 的最小信号强度（dBm）。 |
| **primary** (*boolean*) (P) | 该信道正被某个 AP 用作主（控制）信道。 |
| **secondary** (*boolean*) (S) | 该信道正被某个 AP 用作辅助（扩展）信道。 |

### Flat-snoop

`/interface/wifi/flat-snoop` 是用于勘察 AP 和站点的工具。它会监控频率使用情况，并显示哪些设备占用各个频率。与 scan 相比，它可提供有关附近 AP 的更详细信息，并可轻松概览按站点/AP 数量统计的频率使用情况。
输出参数：

| 参数 | 说明 |
| :-- | :-- |
| **duration** (*time interval*; *default*: **none**) | 退出前执行扫描的时间长度。适用于非交互式使用。 |
| **filter-type** (*bss \| frequency \| stas*) | bss：活动 AP 及其参数的列表。 <br/> frequency：每个扫描频率的站点数和 AP 数列表 <br/> stas：每个扫描频率上站点的详细列表 <br/> 如果未指定 filter-type，将返回所有类型。 |
| **freeze-frame-interval** (*time interval; default: **1s**)* | 更新命令输出的时间间隔。 |

### 扫描命令 {#scan-command-1}

`/interface/wifi/scan` 命令将扫描接入点，并输出检测到的所有 AP 的信息。
scan 命令接受与 frequency-scan 命令相同的全部参数。
输出参数：

| 参数 | 描述 |
| :-- | :-- |
| **active** (*boolean*) (A) | 表示在过去 30 秒内收到了来自该 AP 的信标。 |
| **address** (*MAC*) | AP 的 MAC 地址（BSSID）。 |
| **channel** (*string*) | AP 使用的控制信道频率、其支持的无线标准以及控制/扩展信道布局。 |
| **security** (*string*) | AP 支持的身份验证方法。 |
| **signal** (*integer*) | AP 信标的信号强度（单位 dBm）。 |
| **ssid** (*string*) | AP 的扩展服务集标识符。 |
| **sta-count** (*integer*) | 与该 AP 关联的客户端设备数量。仅当 AP 在其信标中包含此信息时可用。 |

### Sniffer

命令参数：

| 参数 | 描述 |
| :-- | :-- |
| **duration** (*time interval*; **default: **none***)* | 在指定时间过后自动中断嗅探。 |
| **filter** (*string*) | 用于指定应用于捕获帧的过滤器的字符串。只有与过滤表达式匹配的帧才会被显示、保存或流式传输。 <br/> 例如，其工作方式类似于 libpcap 中的过滤字符串。 <br/> 过滤器可以匹配 <br/><ul><li>地址字段（addr1、addr2、addr3）</li><li>无线帧类型和子类型，包括 'beacon'（type == 0 &amp;&amp; subtype == 8）等快捷方式</li><li>标志（to-ds、from-ds、retry、power、protected）</li></ul> 字符串可以包含以下运算符： <br/><ul><li>==（精确匹配）</li><li>!=（不等于）</li><li>&amp;&amp;（逻辑与）</li><li> &#124;&#124;（逻辑或）</li><li>()（用于对过滤表达式分组）</li></ul> |
| <strong>number</strong> (<em>interface</em>) <br/> | 用于嗅探的接口。 |
| **pcap-file** (*string*) | 将捕获的帧保存到具有指定名称的文件中。无默认值（默认情况下捕获的帧不会保存到文件）。 |
| **pcap-size-limit** (*integer*; *default*: **none**) | 在本地存储捕获帧时的文件大小限制（以字节为单位）。达到此限制后，不会向捕获文件添加新帧。 |
| **stream-address** (*IP address*; *default*: **none**) | 通过 TZSP 协议将捕获的数据包流式传输到指定地址。无默认值（默认情况下捕获的数据包不会流式传输到任何位置）。 |
| **stream-rate** (*integer*) | 限制通过 TZSP 流式传输捕获帧的速率（单位为数据包/秒）。 |

### WPS

`/interface/wifi/wps-client/wifi`
命令参数：

| 参数 | 说明 |
| :-- | :-- |
| **duration**（*时间间隔*） | 若未找到 AP，命令在多长时间后超时。默认无限制。 |
| **interval**（*时间间隔*；默认：**1s**） | 更新命令输出的时间间隔。默认值：1s。 |
| **mac-address**（*MAC*；默认：**none**） | 仅尝试连接具有指定 MAC（BSSID）的 AP。 |
| **number**（*字符串*；默认：**none**） | 用于尝试连接的接口名称或内部 ID。 |
| **ssid**（*字符串*；默认：**none**） | 仅尝试连接具有指定 SSID 的 AP。 |

### Radios

通过运行 `/interface/wifi/radio/print detail` 命令，可获取每个射频支持的功能信息。

| 属性 | 说明 |
| :-- | :-- |
| **2g-channels**（*整数列表*） | 2.4GHz 频段支持的频率。 |
| **5g-channels**（*整数列表*） | 5GHz 频段支持的频率。 |
| **6g-channels**（*整数列表*） | 6GHz 频段支持的频率。 |
| **bands**（*字符串列表*） | 支持的频段、无线标准和信道宽度。 |
| **ciphers**（*字符串列表*） | 支持的加密套件。 |
| **countries**（*字符串列表*） | 接口支持的监管域。 |
| **hw-caps**（*字符串列表*） | 额外支持的功能（例如 sniffer、qos-classifier-dscp）。 |
| **hw-type**（*字符串*） | 射频硬件型号。 |
| **max-interfaces**（*整数*） | 逻辑接口的最大数量。 |
| **max-peers**（*整数*） | 关联对等端（已连接站点）的最大数量。 |
| **max-station-interfaces**（*整数*） | 站点模式下逻辑接口的最大数量。 |
| **max-vlans**（*整数*） | 每用户不同 VLAN 的最大数量。 |
| **min-antenna-gain**（*整数*） | 接口允许的最小天线增益。 |
| **ml-group**（*MAC 地址*） | 具有相同 ML（多链路）组的射频可进行配置，以利用多链路操作。 |
| **phy-id**（*字符串*） | 唯一标识符。 |
| **radio-mac**（*MAC*） | 射频接口的 MAC 地址。可用于将射频与接口配置进行匹配。 |
| **rx-chains**（*整数列表*） | 可用于接收无线电信号的射频链 ID。 |
| **tx-chains**（*整数列表*） | 可用于发送无线电信号的射频链 ID。 |

### 注册表 {#registration-table-1}

注册表包含有关已关联无线设备的只读信息。

| 参数 | 说明 |
| :-- | :-- |
| **authorized** (*boolean*) (A) | 当对等端已成功通过认证时为 True。 |
| **auth-type** (*string*) | 特定客户端使用的认证类型。 |
| **band** (*string*) | 特定路由器与 AP 通信所使用的频段。 |
| **bytes** (*list of integers*) | 发送至对等端以及从对等端接收的数据包字节数。 |
| **interface** (*string*) | 用于与对等端建立关联的接口名称。 |
| **last-activity**(time) | 接口数据最近一次发送/接收活动。 |
| **mac-address** (*MAC*) | 对等端的 MAC 地址。 |
| **packets** (*list of integers*) | 发送至对等端以及从对等端接收的数据包数量。 |
| **tx-bits-per-second** (*integer*) | 每秒向对等端发送的数据速率。 |
| **rx-bits-per-second** (*integer*) | 每秒从对等端接收的数据速率。 |
| **rx-rate** *(string*) | 从对等端接收传输的比特率。 |
| **signal** (*integer*) | 从对等端接收的信号强度（单位为 dBm）。 |
| **ssid** *(string*) | 客户端所连接的 SSID。 |
| **tx-rate** (*string*) | 用于向对等端发送数据的比特率。 |
| **uptime** (*time interval*) | 自关联以来的时间。 |
| **vlan-id** (*integer*) | 由 AP 或 RADIUS 为该对等端流量分配的 VLAN。 |
