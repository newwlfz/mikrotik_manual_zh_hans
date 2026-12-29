---
sidebar_key: "wireless/wifi"
title: "Wi-Fi"
description: "/interface/wifi 菜单用于 Wi-Fi 6 和 Wi-Fi 7 设备以及装有 wifi-qcom-ac 软件包的 Wi-Fi 5 设备：设置接入点、将设置分组到配置文件中、使用 network 菜单、通过访问列表限制客户端、扫描空口、查看无线电限制和注册表，并在 Wi-Fi 5 设备上替换 wireless 软件包。"
tags:
  - 'wifi'
  - 'configuration-profiles'
  - 'access-lists'
source: https://manual.mikrotik.com/docs/wireless/wifi
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

`/interface/wifi` 菜单用于配置 **Wi-Fi 6 及更高版本**（802.11ax/be）设备的 Wi-Fi 接口、**Wi-Fi HaLow**（802.11ah）接口，以及运行 `wifi-qcom-ac` 驱动包的 Wi-Fi 5（802.11ac）设备的 Wi-Fi 接口。

设备需要哪个驱动包取决于其无线芯片组和标准。

:::tip[这是适用于我的设备的章节吗？]
每台运行以下任一驱动包的设备均使用此菜单（和本手册）：

| 驱动包 | 设备 | 示例 |
| :-- | :-- | :-- |
| `wifi-qcom` | Wi-Fi 6 / 6E (Qualcomm) | wAP ax, cAP ax, hAP ax³ |
| `wifi-qcom-be` | Wi-Fi 7 (Qualcomm) | hAP be3 media |
| `wifi-mediatek` | Wi-Fi 6 / 7 (MediaTek) | hAP ax S, hAP be lite |
| `wifi-qcom-ac` | Wi-Fi 5 / 802.11ac (Qualcomm) | 请参阅 [Wi-Fi 5 (802.11ac)](./wifi-ac.md) |

标准通常编码在型号名称中：**ax** 表示 Wi-Fi 6，**be** 表示 Wi-Fi 7。对于 `wifi-qcom-ac` 设备，请参阅 [Wi-Fi 5 (802.11ac)](./wifi-ac.md)，确认您的设备应使用此菜单还是旧版 `/interface/wireless` 菜单。

如果您的设备使用的是旧版 `/interface/wireless` 菜单，请参阅 [802.11 a/b/g/n](./abgn.md)。
:::

## 本节内容 {#in-this-section}

任务指南：

- [hAP be³ Media 入门](./wifi/first-steps-hap-be3-media.md)：Wi-Fi 7 家庭路由器的默认配置以及如何自定义网络名称。
- [配置独立接入点](./wifi/configuring-standalone-access-point.md)：将家庭路由器配置为主路由器后方的接入点。
- [配置中继器](./wifi/configuring-repeater.md)：无需线缆即可扩展主路由器的 Wi-Fi。
- [配置室外 CPE 到 AP 链路](./wifi/configuring-outdoor-cpe-to-ap-links.md)：接入点与客户端设备之间的长距离链路。
- [使用 WiFi CAPsMAN 进行集中管理](./wifi/capsman.md)：通过一台路由器配置多个接入点。
- [在接入点之间引导客户端](./wifi/configuring-steering.md)、[按设备设置的密码短语（PPSK）](./wifi/configuring-ppsk.md) 和 [企业级 Wi-Fi 和 MAC 认证](./wifi/configuring-enterprise-and-mac-authentication.md)。
- [多链路操作（MLO）](./wifi/multi-link-operation.md)、[配置 EasyMesh](./wifi/configuring-easymesh.md) 和 [配置 MeshPoint](./wifi/configuring-meshpoint.md)。
- [互通（802.11u / Hotspot 2.0）](./wifi/interworking-for-wifi6.md)。

每个参数均在 [/interface/wifi](./wifi.md) 及其子菜单的 CLI 参考中说明。

## 设置接入点 {#set-up-an-access-point}

双频设备每个射频有一个接口，即 `wifi1` 和 `wifi2`；而 hAP be³ Media 这样的 Wi-Fi 7 设备还有第三个用于 6 GHz 的接口。`/interface/wifi/radio/print detail` 显示各射频的频段，请参阅 Radios。

要使用 WPA2/WPA3 密码开启接入点，请在接口上设置国家、网络名称（SSID）和密码：

```ros
/interface/wifi
set wifi1 disabled=no configuration.country=Latvia \
    configuration.ssid=MikroTik \
    security.authentication-types=wpa2-psk,wpa3-psk \
    security.passphrase="long passphrase for home WiFi"
```

国家决定法规限制：射频可以使用的频率和发射功率。请设置你所在的国家。

`configuration.mode` 决定接口是接入点（`ap`）还是站点，即 Wi-Fi 客户端（`station`、`station-bridge`、`station-pseudobridge`）。

接口首先选择信道。在需要进行雷达检查（DFS）的 5 GHz 信道上，检查运行期间接口未运行（没有 `R` 标志），其注释会说明这一点，例如 `DFS channel availability check (1 min)`。客户端连接后，会出现在注册表中：

```ros
/interface/wifi/registration-table/print
```

```text
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, LAST-ACTIVITY, SIGNAL, 
         AUTH-TYPE, BAND
#   INTER  SSID      MAC-ADDRESS        UPT  LAS  SIG  AUTH-TYPE  BAND   
0 A wifi1  MikroTik  02:00:00:00:02:00  43s  0ms  -18  wpa3-psk   5ghz-ax
```

由 `/interface/wifi/network` 菜单创建的网络所对应的接口是动态的（标志 `D`），不能以这种方式更改。请改为更改网络，参见网络。

### 重置接口 {#reset-an-interface}

`reset` 会移除接口的设置（名称和注释除外），使接口回退到默认值以及稍后分配的配置文件：

```ros
/interface/wifi/reset wifi1
```

`reset-mac-address` 将接口的 MAC 地址重置为其射频的地址：

```ros
/interface/wifi/reset-mac-address wifi1
```

## 配置方案 {#configuration-profiles}

接口的设置可以直接在接口本身上配置（如上所述），也可以归组到多个接口共享的配置文件中。每种配置文件都有各自的菜单：

| 配置文件 | 菜单 | 设置 |
| :-- | :-- | :-- |
| 配置 | [/interface/wifi/configuration](../cli-reference/interface/wifi/configuration.md) | 模式、SSID、国家/地区、发射功率、天线链，以及其他配置文件 |
| 安全 | [/interface/wifi/security](../cli-reference/interface/wifi/security.md) | 认证类型、密码短语、EAP、管理帧保护、快速漫游（802.11r） |
| 信道 | [/interface/wifi/channel](../cli-reference/interface/wifi/channel.md) | 频段、频率、信道宽度、DFS |
| 数据路径 | [/interface/wifi/datapath](../cli-reference/interface/wifi/datapath.md) | 网桥、VLAN ID、客户端隔离 |
| AAA | [/interface/wifi/aaa](../cli-reference/interface/wifi/aaa.md) | 用于 MAC 认证和计费的 RADIUS 属性 |
| 引导 | [/interface/wifi/steering](../cli-reference/interface/wifi/steering.md) | 802.11k 邻居报告和 802.11v BSS 转换请求 |
| 互通 | [/interface/wifi/interworking](../cli-reference/interface/wifi/interworking.md) | 802.11u 和 Hotspot 2.0 信息 |

配置类配置文件可以使用其他配置文件，也可以直接包含它们的参数，例如 `security.passphrase`。因此，同一个参数可以在多个位置取值。RouterOS 按以下顺序使用找到的第一个值：

1. 在接口上设置的值（`/interface/wifi` 上的 `configuration.ssid=...`）。
2. 在分配给接口的配置文件中设置的值（`/interface/wifi` 上的 `security=...`）。
3. 在分配给接口的配置类配置文件中设置的值。
4. 在分配给该配置类配置文件的配置文件中的值。

一台双频家用接入点，每个频段各有一个安全配置文件、一个配置配置文件和一个信道配置文件：

```ros
# 两个接口共享的安全设置
/interface/wifi/security
add name=home-sec authentication-types=wpa2-psk,wpa3-psk \
    passphrase="diceware makes good passwords" wps=disable
# 通用设置，并将安全配置文件关联到其中
/interface/wifi/configuration
add name=home-conf ssid=MikroTik country=Latvia security=home-sec
# 每个频段一个信道配置文件
/interface/wifi/channel
add name=ch-2ghz frequency=2412,2437,2462 width=20mhz
add name=ch-5ghz frequency=5180,5260,5500 width=20/40/80mhz
# 每个接口使用通用配置及其所在频段的信道
/interface/wifi
set wifi1 channel=ch-5ghz configuration=home-conf disabled=no
set wifi2 channel=ch-2ghz configuration=home-conf disabled=no
```

在此示例的 cAP ax 上，`wifi1` 是 5 GHz 射频，`wifi2` 是 2.4 GHz 射频。为每个接口分配其所在频段的信道配置文件。

`print detail` 显示接口使用的所有值，包括从配置文件中继承的值。口令不会显示：

```ros
/interface/wifi/print detail
```

```text
Flags: M - MASTER; B - BOUND; I - INACTIVE
0  MBI default-name="wifi1" name="wifi1" l2mtu=1560
       mac-address=02:00:00:00:01:00 arp-timeout=auto
       radio-mac=02:00:00:00:01:00 configuration=home-conf
       configuration.ssid="MikroTik" .country=Latvia security.wps=disable
       .authentication-types=wpa2-psk,wpa3-psk channel=ch-5ghz
       channel.frequency=5180,5260,5500 .width=20/40/80mhz
 
1  MB  default-name="wifi2" name="wifi2" l2mtu=1560
       mac-address=02:00:00:00:01:01 arp-timeout=auto
       radio-mac=02:00:00:00:01:01 configuration=home-conf
       configuration.ssid="MikroTik" .country=Latvia security.wps=disable
       .authentication-types=wpa2-psk,wpa3-psk channel=ch-2ghz
       channel.frequency=2412,2437,2462 .width=20mhz
```

`print detail config` 仅显示在接口自身上设置的值：

```ros
/interface/wifi/print detail config
```

```text
Flags: M - MASTER; B - BOUND; I - INACTIVE
0  MBI default-name="wifi1" name="wifi1" l2mtu=1560
       mac-address=02:00:00:00:01:00 arp-timeout=auto
       radio-mac=02:00:00:00:01:00 configuration=home-conf channel=ch-5ghz
 
1  MB  default-name="wifi2" name="wifi2" l2mtu=1560
       mac-address=02:00:00:00:01:01 arp-timeout=auto
       radio-mac=02:00:00:00:01:01 configuration=home-conf channel=ch-2ghz
```

两种形式也可在 `/interface/wifi/configuration` 中使用。

## Network

`/interface/wifi/network` 菜单定义一次 Wi-Fi 网络（包括其 SSID、安全性和数据路径设置），RouterOS 会为该网络适用的每个射频创建接口。每个射频的设置（例如国家/地区）应放入 `/interface/wifi/network/radio`。

:::warning
网络对已配置接口的无线电无效，例如默认配置。如果 `/interface/wifi/print` 显示已启用的接口没有标志 `D`，请先在此处添加家庭网络，然后按“Converting to/from network-managed Wi-Fi”所述转换无线电。要保留现有 Wi-Fi 并仅添加另一个网络，请改为添加虚拟接口，参见 [为智能家居设备添加网络](./wifi/configuring-standalone-access-point.md#add-a-network-for-smart-home-devices)。
:::

```ros
# 所有射频使用同一个网络，并将其接口加入网桥
/interface/wifi/network
add ssid=MikroTik security.authentication-types=wpa2-psk,wpa3-psk \
    security.passphrase="long passphrase for home WiFi" \
    datapath.bridge=bridge
# 所有射频的法规国家/地区
/interface/wifi/network/radio
add configuration.country=Latvia
```

在 hAP be³ Media 上，这会为每个射频生成一个接口，并生成一个 MLD 接口，将它们组合在一起以用于 [多链路操作](./wifi/multi-link-operation.md)。这些接口是动态的（标志 `D`）：

```ros
/interface/wifi/print
```

```text
Flags: M - MASTER; D - DYNAMIC, N - NETWORK; B - BOUND; I - INACTIVE
Columns: NAME, CONFIGURATION.SSID
#      NAME   CONFIGURATION.SSID
0  DB  mld1   MikroTik          
1 MDBI wifi1  MikroTik          
2 MDB  wifi2  MikroTik          
3 MDB  wifi3  MikroTik          
```

网络适用于与其 `labels` 匹配的射频。每个射频都有一个表示其频段的标签（`2ghz`、`5ghz`、`6ghz`），以及一个包含其 MAC 地址的标签，而 `all` 匹配所有射频。标签前的 `-` 会排除具有该标签的射频。`/interface/wifi/network/radio` 中的 `extra-labels` 可向该条目匹配的射频添加自己的标签。射频上的第二个网络会成为该射频上的虚拟接口。

例如，在除 6 GHz 之外的所有无线电上添加访客网络，并仅在 2.4 GHz 上添加智能家居设备网络。访客将获得拥有各自地址的独立网桥：

```ros
/interface/bridge
add name=bridge-guest
/ip/address
add address=192.168.89.1/24 interface=bridge-guest
/ip/pool
add name=guest ranges=192.168.89.10-192.168.89.254
/ip/dhcp-server
add name=guest interface=bridge-guest address-pool=guest
/ip/dhcp-server/network
add address=192.168.89.0/24 gateway=192.168.89.1 dns-server=192.168.89.1
```

仅靠独立网桥无法将访客隔离在本地网络之外，因为路由器会在其网络之间转发流量。在将密码提供给访客之前，请添加 [将访客网络与本地网络隔离](../firewall-and-quality-of-service/firewall/filter.md#keep-a-guest-network-away-from-the-local-network) 中的防火墙规则。这些规则还允许访客使用路由器的 DNS 服务器，而默认防火墙会阻止访客使用它。

然后添加两个 Wi-Fi 网络：

```ros
/interface/wifi/network/radio
add labels=2ghz extra-labels=iot
/interface/wifi/network
add ssid=Guest labels=-6ghz \
    security.authentication-types=wpa2-psk,wpa3-psk \
    security.passphrase="passphrase for guests" \
    datapath.bridge=bridge-guest
add ssid=Home-IoT labels=iot mlo=no \
    security.authentication-types=wpa2-psk \
    security.passphrase="passphrase for smart home devices" \
    datapath.bridge=bridge
```

访客网络会在 2.4 GHz 和 5 GHz 无线电上获得一个虚拟接口，智能家居网络则会在 2.4 GHz 无线电上获得一个虚拟接口：

```ros
/interface/wifi/print
```

```text
Flags: M - MASTER; D - DYNAMIC, N - NETWORK; B - BOUND; I - INACTIVE
Columns: NAME, MASTER-INTERFACE, CONFIGURATION.SSID
#      NAME            MASTER-INTERFACE  CONFIGURATION.SSID
0  DB  mld1                              MikroTik          
1  DB  mld2                              Guest             
2 MDB  wifi1                             MikroTik          
3  DB  wifi1-virtual1  wifi1             Guest             
4  DB  wifi1-virtual2  wifi1             Home-IoT          
;;; DFS channel availability check (10 min)
5 MDB  wifi2                             MikroTik          
6  DBI wifi2-virtual1  wifi2             Guest             
7 MDB  wifi3                             MikroTik          
```

要检查访客网络，将手机连接到该网络。它必须能打开网页，且不能访问本地网络中的设备。

网络菜单中的更改会立即应用于其接口。无法在 `/interface/wifi` 中更改网络的接口：对其执行 `set` 会失败，并提示 `can not change dynamic interface`。

### 转换为网络管理的 Wi-Fi 及反向转换 {#converting-tofrom-network-managed-wi-fi}

RouterOS 按以下顺序决定如何处理无线电：

1. 使用 `/interface/wifi` 中针对该射频 MAC 地址的现有接口配置。
2. 如果没有，则按照 `/interface/wifi/provisioning` 中的匹配规则处理。
3. 如果没有任何规则匹配，则使用 `/interface/wifi/network` 中适用于该射频的网络。
4. 如果也没有适用的网络，RouterOS 会为该射频创建一个禁用的静态接口。

因此，网络只会更改其已管理的射频，以及仅有第 4 步所述禁用接口的射频。如果射频已有自己的已启用接口，或已有由配置规则创建的接口，则添加网络不会在该射频上创建接口。

要让网络管理这些无线电，先将家庭网络添加到网络菜单。下一步会删除接口的 Wi-Fi 设置，因此请从以太网端口连接的计算机上执行。删除供应规则并重新供应无线电：

```ros
/interface/wifi/provisioning/remove [find]
/interface/wifi/radio/provision [find]
```

这会用网络的接口替换射频的静态接口。

要将网络接口转换为可在 `/interface/wifi` 中更改的静态接口，请使用 `liberate`。它会转换设备上该网络的所有接口（包括 MLD 接口），此后对该网络的更改不再作用于这些接口：

```ros
/interface/wifi/liberate wifi1
```

## 采用 OWE 过渡模式的开放 AP {#open-ap-with-owe-transition-mode}

机会性无线加密（OWE）创建的网络无需密码即可连接，但仍会加密流量并保护管理帧。它是对普通开放接入点的改进。

同一网络无法同时加密和不加密，因此要同时服务不支持 OWE 的旧设备和支持 OWE 的设备，需要使用两个接口。这种配置称为 OWE 过渡模式。

```ros
/interface/wifi
add master-interface=wifi1 name=wifi1_owe \
    configuration.ssid=MikroTik_OWE \
    security.authentication-types=owe \
    security.owe-transition-interface=wifi1 configuration.hide-ssid=yes
set wifi1 configuration.country=Latvia configuration.ssid=MikroTik \
    security.authentication-types="" \
    security.owe-transition-interface=wifi1_owe
enable wifi1,wifi1_owe
```

接入点广播两个网络：可见的 `MikroTik` 不加密，供不支持 OWE 的设备使用；隐藏的 `MikroTik_OWE` 使用 OWE。客户端不会列出隐藏网络，但 `MikroTik` 的信标通过 OWE 过渡模式元素指向该网络，因此支持 OWE 的客户端会连接到 `MikroTik_OWE`。

如果注册表长时间显示开放接口上没有客户端，可以只运行一个 OWE 接口：

```ros
/interface/wifi
set wifi1 configuration.country=Latvia configuration.ssid=MikroTik_OWE \
    security.authentication-types=owe
```

802.11r（快速漫游）在 OWE 网络上不工作。

## 访问列表 {#access-list}

访问列表决定哪些客户端可以连接，并可更改单个客户端的设置。RouterOS 按列表顺序将每个新连接与规则进行匹配，且仅应用第一条匹配的规则。未匹配任何规则的客户端将使用接口的设置进行连接。

规则包含匹配条件（MAC 地址和掩码、接口、SSID、信号范围、时间和星期）和动作：接受、拒绝或向 RADIUS 服务器询问，以及客户端设置，例如单独的密码短语、VLAN ID 或客户端隔离。所有参数请参阅[访问列表 CLI 参考](/docs/wireless/docs/cli-reference/interface/wifi/access-list)。

RouterOS 会持续根据已接受连接所匹配规则中的时间、星期和信号范围进行检查，并断开超出这些范围的客户端。当列表发生变化时，将根据新规则检查已连接的客户端。

请谨慎使用拒绝客户端的规则：被接入点反复拒绝的客户端设备可能会开始避开该接入点。

### MAC 地址认证 {#mac-address-authentication}

`query-radius` 操作在客户端连接时发送 RADIUS Access-Request，并将客户端的 MAC 地址用作用户名。如果服务器返回 Access-Accept，客户端将继续使用接口所采用的认证方式（passphrase 或 EAP）。有关使用 User Manager 进行测试的配置，请参阅[Enterprise Wi-Fi 和 MAC 认证](./wifi/configuring-enterprise-and-mac-authentication.md)。

### 允许访客在附近且处于办公时间时接入 {#accept-guests-nearby-and-in-office-hours}

仅允许信号强的设备在工作日 7:00 至 19:00 期间连接到访客网络，其余连接一律拒绝：

```ros
/interface/wifi/access-list
add ssid-regexp="MikroTik Guest" signal-range=-60..0 \
    allow-signal-out-of-range=5m time=7h-19h \
    days=mon,tue,wed,thu,fri action=accept
add ssid-regexp="MikroTik Guest" action=reject
```

`allow-signal-out-of-range=5m` 会使已连接的客户端在信号离开范围后仍保持连接五分钟。

### 拒绝随机 MAC 地址 {#reject-randomized-mac-addresses}

手机和笔记本电脑通常为每个网络使用随机、本地管理的 MAC 地址。若仅接受使用真实 MAC 地址的设备，请拒绝设置了本地管理位的地址：

```ros
/interface/wifi/access-list
add mac-address=02:00:00:00:00:00 mac-address-mask=02:00:00:00:00:00 \
    action=reject
```

### 为单个设备设置密码短语 {#a-passphrase-for-one-device}

若要让设备连接而不向其提供网络的密码短语，请为其设置单独的密码短语。该设备随后仅使用此密码短语连接。请将该规则置于任何会首先匹配该设备的更宽泛规则之前。

```ros
/interface/wifi/access-list
add mac-address=02:00:00:00:30:01 interface=wifi1 \
    passphrase="passphrase for one device" action=accept
```

对于使用各自独立密码短语的众多设备，请使用 [PPSK](./wifi/configuring-ppsk.md)。

### 仅允许列表中的设备 {#allow-only-listed-devices}

若要仅允许列表中列出的设备连接，请为每台设备添加一条 accept 规则，并在列表末尾添加一条 reject 规则。如果列表中已有规则，请先使用 `print` 检查：由第一条匹配的规则决定结果。

在添加 reject 规则之前，请在设备连接期间从注册表中获取每台设备的 MAC 地址。请通过有线连接进行更改，或先将用于操作的设备加入列表。

```ros
/interface/wifi/access-list
add mac-address=02:00:00:00:30:01 action=accept comment=laptop
add action=reject comment="reject other clients"
```

列表更改后，已连接的客户端会根据新规则进行检查，被规则拒绝的客户端将断开连接。

`add` 会将新规则放在列表末尾，即 reject 规则之后。要让另一台设备稍后连接，请将其规则放在 reject 规则之前：

```ros
/interface/wifi/access-list
add mac-address=02:00:00:00:20:01 action=accept comment=phone \
    place-before=[find comment="reject other clients"]
```

检查是否只有列出的设备已连接。注册表显示每个客户端的接受规则注释，拒绝规则的 `MATCH-COUNT` 统计被拒绝的连接尝试：

```ros
/interface/wifi/registration-table/print
```

```text
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, UPTIME, LAST-ACTIVITY, SIGNAL,
         AUTH-TYPE
#   INTER  SSID      MAC-ADDRESS        UPTIME  LAST-AC  SIGNAL  AUTH-TYPE
;;; laptop
0 A wifi1  ACL-Test  02:00:00:00:30:01  1m18s   12s10ms  -35     wpa2-psk
;;; phone
1 A wifi2  ACL-Test  02:00:00:00:20:01  19s     0ms      -23     wpa2-psk
```

```ros
/interface/wifi/access-list/print
```

```text
Columns: MAC-ADDRESS, ACTION, MATCH-COUNT
#  MAC-ADDRESS        ACTION  MATCH-COUNT
;;; laptop
0  02:00:00:00:30:01  accept            1
;;; phone
1  02:00:00:00:20:01  accept            1
;;; reject other clients
2                     reject            3
```

## 注册表 {#registration-table}

`/interface/wifi/registration-table` 列出已连接的客户端，或站点所连接的接入点，并显示接口、SSID、信号、认证类型、频段、速率和流量计数器。

![Registration tab with one client on wifi1, SSID hAPax5, VLAN 10 and its rates](/img/1a1213c18d4f7d6d.png)

### De-authentication

从注册表中删除客户端会断开该客户端的连接。客户端可立即重新连接：

```ros
/interface/wifi/registration-table
remove [find mac-address=02:01:02:03:04:05]
```

若要阻止客户端接入，请在访问列表中添加 reject 规则。

## 扫描空口 {#scan-the-air}

### 频率扫描 {#frequency-scan}

`/interface/wifi/frequency-scan` 显示每个信道的繁忙程度：网络数量、负载、底噪，以及最强和最弱接入点的信号。使用该命令可找到较不拥挤的信道。

```ros
/interface/wifi/frequency-scan wifi2 duration=10s
```

![Freq. Usage window for wifi1 with networks, load, noise floor and signal per channel](/img/b57fb1af479c697c.png)

扫描期间，接口停止为客户端提供服务：接入点会断开其客户端。

### Scan

`/interface/wifi/scan` 列出接口能侦听到的接入点，包括其 SSID、信道、安全设置和信号。在 WinBox 中，**Connect** 按钮会建立到所选接入点的 station 连接。该扫描采用与频率扫描相同的参数。在 station 上，扫描会中断其与接入点的连接。

```ros
/interface/wifi/scan wifi2 duration=10s
```

![Scan window for wifi1 listing two access points with SSID, channel, security and signal](/img/1903d63fa62d0ab0.png)

### Sniffer

`/interface/wifi/sniffer` 将接口置于监控模式，并捕获该接口所配置信道上的所有 Wi-Fi 帧。它会打印这些帧、将其保存到 pcap 文件，或通过 TZSP 协议流式传输：

```ros
/interface/wifi/sniffer wifi2 duration=30s pcap-file=wifi.pcap
```

![Sniffer window for wifi1 listing captured frames with addresses, size, type and SSID](/img/8499c08ea5530509.png)

### 频谱扫描 {#spectral-scan}

`/interface/wifi/spectral-scan` 测量接口各频率上的信号，并在控制台中绘制。它需要无线设备的 `hw-caps` 中具备 `spectral` 能力（`/interface/wifi/radio/print detail`）。`wifi-qcom` 无线设备支持该功能。`wifi-qcom-be`、`wifi-qcom-ac` 和 `wifi-mediatek` 驱动程序不支持频谱扫描。

```ros
/interface/wifi/spectral-scan wifi2 range=2400-2500
```

![Spectral scan output for wifi1 from 5180 to 5805 MHz with magnitude, peak and a text graph per frequency](/img/cb53652d1a12ce6b.png)

每一行是频谱图的一个桶：频率、以 dBm 为单位的幅度、峰值和一个条形。条形使用 `:` 字符显示功率，使用 `.` 字符显示平均峰值保持。诸如 `range`、`data`（`avg`、`min` 或 `max`）和 `peak-mode` 等参数位于 [频谱扫描 CLI 参考](./abgn/spectral-scan.md) 中。`min` 有助于查找存在恒定信号的频率，`max` 显示该区间内最强的信号。

使用 `show-interference=yes` 时，扫描会对干扰进行分类：

- 微波炉（`MWO`）。
- 连续波（`CW`）。
- WLAN，宽带（`WIFI`）。
- 无绳电话 2.4 GHz（`CORDLESS24`）。
- 无绳电话 5 GHz（`CORDLESS5`）。
- 蓝牙（`BLUETOOTH`）。
- 跳频扩频（`FHSS`）。

### 频谱历史 {#spectral-history}

`/interface/wifi/spectral-history` 使用相同的数据源，并随时间绘制频谱图。不同范围内的功率值会以不同颜色的字符打印，但前景色和背景色相同，因此可以从终端复制粘贴输出。

```ros
/interface/wifi/spectral-history wifi2 range=2400-2500
```

![Spectral history output for wifi1 from 5180 to 5800 MHz with colour-coded signal levels per frequency](/img/407c01ab7a981996.png)

该命令使用 `data`、`duration`、`range`（必需）、`resolution`、`show-interference` 和 `interval`（两行之间的时间）。设置 `show-interference=yes` 后，干扰会用以下字符标记：

- 微波炉（`O`）。
- 连续波（`C`）。
- WLAN，宽带（`W`）。
- 无绳电话 2.4 GHz 和 5 GHz（`T`）。
- 蓝牙（`BB`）。
- 跳频扩频（`F`）。

## WPS

执行此命令后，接入点会在两分钟内接受 WPS 按钮认证；前提是其 `security.wps` 为 `push-button`（默认值）：

```ros
/interface/wifi/wps-push-button wifi1
```

站点接口通过 `wps-client` 从处于 WPS 按钮模式下的接入点获取网络名称和密码短语：

```ros
/interface/wifi/wps-client wifi1
```

要在接入点上关闭 WPS，请设置 `security.wps=disable`。

## Radios

`/interface/wifi/radio/print detail` 显示每个射频所支持的功能：频段和信道宽度、加密算法、链路、接口和客户端数量、硬件能力（`hw-caps`），以及它在当前国家/地区下可使用的信道：

```ros
/interface/wifi/radio/print detail where interface=wifi2
```

```text
Flags: L - LOCAL
1  L radio-mac=02:00:00:00:01:01 tx-chains=0,1 rx-chains=0,1
     bands=2ghz-g:20mhz,2ghz-n:20mhz,20/40mhz,2ghz-ax:20mhz,20/40mhz
     ciphers=tkip,ccmp,gcmp,ccmp-256,gcmp-256,cmac,gmac,cmac-256,gmac-256
     min-antenna-gain=6 countries=all
     2g-channels=2412,2417,2422,2427,2432,2437,2442,2447,2452,2457,2462,2467,
        2472 max-vlans=128 max-interfaces=16 max-station-interfaces=3
     max-peers=512 hw-type="QCA6018"
     hw-caps=sniffer,qos-classifier-dscp,spectral,channel-switch,6,hw-
        protection-mode interface=wifi2 current-country=Latvia
     current-channels=2412/g,2412/n,2412/n/Ce,2412/ax,2412/ax/Ce,2417/g,2417/n,
        2417/n/Ce,2417/ax,2417/ax/Ce,2422/g,2422/n,2422/n/Ce,2422/ax,
        2422/ax/Ce,2427/g,2427/n,2427/n/Ce,2427/ax,2427/ax/Ce,2432/g,2432/n,
        2432/n/Ce,2432/n/eC,2432/ax,2432/ax/Ce,2432/ax/eC,2437/g,2437/n,
        2437/n/Ce,2437/n/eC,2437/ax,2437/ax/Ce,2437/ax/eC,2442/g,2442/n,
        2442/n/Ce,2442/n/eC,2442/ax,2442/ax/Ce,2442/ax/eC,2447/g,2447/n,
        2447/n/Ce,2447/n/eC,2447/ax,2447/ax/Ce,2447/ax/eC,2452/g,2452/n,
        2452/n/Ce,2452/n/eC,2452/ax,2452/ax/Ce,2452/ax/eC,2457/g,2457/n,
        2457/n/eC,2457/ax,2457/ax/eC,2462/g,2462/n,2462/n/eC,2462/ax,
        2462/ax/eC,2467/g,2467/n,2467/n/eC,2467/ax,2467/ax/eC,2472/g,2472/n,
        2472/n/eC,2472/ax,2472/ax/eC current-gopclasses=81,83,84
     current-max-reg-power=20
```

`reg-info` 显示某个国家/地区对射频的法规限制：频率范围、最大功率（EIRP，即发射功率加上天线增益）、最宽信道，以及该范围是仅限室内使用还是需要雷达检测（`dfs`）：

```ros
/interface/wifi/radio/reg-info country=Latvia 0
```

```text
  ranges: 2402-2482/20dBm/40MHz            
          5170-5250/23dBm/160MHz/indoor    
          5250-5330/23dBm/160MHz/indoor/dfs
          5490-5730/30dBm/160MHz/dfs       
          5735-5875/14dBm/80MHz            
```

产品页面还会显示射频支持的最宽信道。根据链路数和最大数据速率，在 MCS（调制与编码方案）表中查找，例如 [mcsindex.com](https://mcsindex.com/)。hAP ax² 具有 2 条链路，在 5 GHz 下最大速率为 1200 Mbit/s。在 MCS 表中，2 个空间流在 80 MHz 下达到 1201 Mbit/s，因此 80 MHz 是该射频的最宽信道。

## WiFi CAPsMAN

CAPsMAN（受控接入点系统管理器）可通过一台路由器配置多个接入点。请参阅 [WiFi CAPsMAN](./wifi/capsman.md)。

## WiFi EasyMesh

EasyMesh 是 Wi-Fi Alliance 制定的标准，用于由多个接入点组成的网络，其中控制器管理代理，包括其他厂商的认证设备。请参阅[配置 EasyMesh](./wifi/configuring-easymesh.md)。

## WiFi MeshPoint

MeshPoint 是 IEEE 802.11s 二层网状网络。它可在 `wifi-qcom-be` 和 `wifi-mediatek` 上运行，无法在 `wifi-qcom` 或 `wifi-qcom-ac` 上运行。请参阅[配置 MeshPoint](./wifi/configuring-meshpoint.md)。

## 替换 'wireless' 软件包 {#replacing-wireless-package}

部分自带 Wi-Fi 5 接口并位于 `/interface/wireless` 菜单中的 MikroTik Wi-Fi 5 接入点，可以使用 `wifi-qcom-ac` 软件包代替 `wireless` 软件包。这些设备的接口随后将在 `/interface/wifi` 中配置。

操作方法：先卸载 `wireless` 软件包，再安装 `wifi-qcom-ac`。

`wifi-qcom-ac` 驱动程序占用更多资源：使用这些驱动程序时，设备的可用内存会减少。

### Compatibility

`wifi-qcom-ac` 软件包包含 IPQ4018/4019 和 QCA9984 射频的驱动程序。有关软件包组合的详细信息，请参阅[无线部分的软件包表](/docs/wireless/docs/wireless)。

一般而言，该软件包适用于配备 ARM CPU 的 802.11ac 产品，不适用于配备 MIPS CPU 的 802.11ac 产品。

| 兼容性 | 设备 |
| :-- | :-- |
| 兼容 | Audience、Audience LTE kit、Chateau（D53 的所有型号）、hAP ac<sup>2</sup>、hAP ac<sup>3</sup>、cAP ac、cAP XL ac、LDF 5 ac、LHG XL 5 ac、LHG XL 52 ac、NetMetal ac<sup>2</sup>、mANTBox 52 15s、wAP ac（RBwAPG-5HacD2HnD）、SXTsq 5 ac |
| 不兼容 | RB4011iGS+5HacQ2HnD-IN（不支持 2.4GHz 接口）、Cube 60Pro ac（不支持 60GHz 接口）、wAP ac（RBwAPG-5HacT2HnD）以及 **所有其他配备 MIPSBE CPU 的设备** |

### Benefits

以下内容适用于 `wifi-qcom` 和 `wifi-qcom-ac`：

- WPA3 认证和 OWE（机会性无线加密）。
- 802.11w 管理帧保护。
- 802.11r/k/v。
- MU-MIMO 和波束成形。
- 对于 IPQ4019 接口，2.4 GHz 频段的最大数据速率为 400 Mbit/s。

### 失去的功能 {#lost-features}

`wireless` 软件包的以下功能在 `wifi-qcom-ac` 中不可用：

- Nstreme 和 Nv2 无线协议。
- 无线设置中的 VLAN 设置。每个接口的 VLAN 在网桥中配置。
- 使用 `wireless` 设备进行站点桥接：station-bridge 仅在同一类型的驱动程序之间工作，即 `wifi` 到 `wifi` 和 `wireless` 到 `wireless`。
