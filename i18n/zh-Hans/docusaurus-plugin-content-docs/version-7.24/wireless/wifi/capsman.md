---
title: "WiFi CAPsMAN"
description: "用于 wifi-qcom / wifi-qcom-ac 软件包的 WiFi CAPsMAN（受控接入点系统管理器）可集中管理多个 WiFi 接入点。内容涵盖 CAP 发现、射频配置、datapath/转发模式、VLAN 和 OWE 示例，以及 CAPsMAN/CAP/provisioning 属性参考。"
tags:
  - 'wifi'
  - 'caps-man'
  - 'capsman'
source: https://manual.mikrotik.com/docs/7.24/wireless/wifi/capsman
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T07:39:57.582Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
本节介绍 wifi-qcom 和 wifi-qcom-ac 软件包中 CAPsMAN 功能的操作。对于使用较旧“wireless”软件包的设备，请参阅[此处的相应手册](/docs/wireless/abgn/capsman)。此处及下文中，提到“WiFi”时，指的是新的 WiFi 菜单，而非该技术。
:::

受控接入点系统管理器（CAPsMAN）允许从集中式配置界面向多个 MikroTik WiFi AP 设备应用无线设置，即实现无线网络管理的集中化。使用 CAPsMAN 时，网络将由若干提供无线连接的“受控接入点”（CAP）和一个管理 AP 配置的“系统管理器”（CAPsMAN）组成，该管理器还负责客户端认证。

Requirements:

- 任何支持 WiFi 软件包的 RouterOS 设备，只要至少具有 Level 4 RouterOS 许可证，都可以作为受控无线接入点（CAP）。
- WiFi CAPsMAN 服务器可以安装在任何支持 WiFi 软件包的 RouterOS 设备上，即使该设备本身没有无线接口。
- CAPsMAN 支持不限数量的 CAP（接入点）。

:::info
WiFi CAPsMAN 只能控制 WiFi 接口，WiFi CAP 也只能加入 WiFi CAPsMAN。同样，常规 CAPsMAN 仅支持非 WiFi CAP。

CAP 不会向 CAPsMAN 发送流量使用信息。
:::

### CAP 发现 CAPsMAN {#capsman-discovery-by-cap}

CAP 通过以下方式发现 CAPsMAN 的地址/主机名：

- 二层发现。
- DHCP option 138（CAPsMAN 地址）。
- DHCP option 15（自定义域名）：`resolves _capsman._tcp.<domain>.`
- MikroTik 默认的“lan”域名：`resolves _capsman._tcp.lan.`

### 射频配置 {#radio-provisioning}

一旦创建了配置模板，就可以选择为哪些设备调配每个模板。当然，在简单部署中，只有一条调配规则就足够了；但如果希望向 2.4GHz 接口下发一种配置，向 5GHz 接口下发另一种配置，可以创建两条调配规则，并使用 `supported-bands` 参数定义将哪个模板发送到何处。

CAPsMAN 根据无线接口（radio）的内置 MAC 地址（radio-mac）来区分实际无线接口。这意味着，在同一台 CAPsMAN 上无法管理两个 MAC 地址相同的 radio。当前由 CAPsMAN 管理（由已连接的 CAP 提供）的 radio 列在 `/interface/wifi/radio` 菜单中。如果 CAPsMAN 自身存在内置 wifi 接口，该列表也会将其包含在内：

```ros
[admin@c52i] > /interface/wifi/radio/print 
Flags: L - LOCAL
Columns: CAP, RADIO-MAC, INTERFACE
#   CAP                  RADIO-MAC          INTERFACE 
0 L                      18:FD:74:AF:F4:28  wifi1     
1 L                      18:FD:74:AF:F4:29  wifi2     
2   hapAX3@192.168.88.30  48:A9:8A:0B:F7:4B  cap1
```

当 CAP 连接时，CAPsMAN 首先尝试根据 radio-mac 将每个 CAP radio 绑定到 CAPsMAN 主接口。如果找到合适的接口，则使用主接口配置以及引用特定主接口的从接口配置来设置该 radio。此时，接口（包括主接口和从接口）视为已绑定到该 radio，且该 radio 视为已调配。仅当 `/interface/wifi` 下已存在匹配的静态条目时才会发生这种情况，通常该条目是先前手动创建，或通过包含 action 为 “create-enabled” 或 “create-disabled” 的调配规则创建。

如果未找到与该 radio 匹配的主接口，CAPsMAN 将执行在 `/interface/wifi/provisioning/` 下定义的“调配规则”。调配规则是一个有序规则列表，其中包含用于指定要匹配哪个 radio 的设置，以及用于确定 radio 匹配后要执行什么操作的设置。

当 CAP 加入 CAPsMAN，且 `/interface/wifi` 下不存在与其匹配的接口时，系统会自动检查 provisioning 规则；一旦找到匹配项，CAP 的无线接口就会出现在 `/interface/wifi` 下。此类接口即处于“provisioned”状态；在此语境下，provisioned 表示该射频已有对应的 wifi 接口，并且已为其分配配置模板。

也可以手动对接口执行 provision：这会让 CAPsMAN 针对特定接口开始评估 provisioning 规则，并在匹配时创建新接口。如果 `/interface/wifi/` 下已存在该射频的条目，该条目将被删除并重新创建。手动执行 provision 会重新创建接口，**通常不需要**这样做，因为 provisioning 规则会自动评估；并且如果你更改与 provisioning 规则关联的配置模板，这些更改将应用于所有使用该配置的 wifi 接口。如果手动对接口执行 provision，接口 ID 或名称可能发生变化，从而导致对其他对象的引用失效，例如网桥端口。

手动 provision 可在 `/interface/wifi/capsman/remote-cap/provision` 下执行，以对与特定 CAP 关联的所有射频执行 provision；也可在 `/interface/wifi/radio/provision` 下执行，以对特定射频执行 provision。

CAPsMAN 无法通过 `configuration.manager=capsman` 管理自身的 wifi 接口；只需像对待 provisioning 规则那样，在本地接口上手动设置相同的配置模板，最终结果将与它们是 CAP 时相同。话虽如此，也可以通过 `/interface/wifi/radio` 菜单对本地接口执行 provision；需要注意的是，要在 provisioning 后重新获得对本地接口的控制，你需要禁用匹配的 provisioning 规则并再次按“provision”，这会使本地接口恢复到未配置状态。

:::info
Provision 只应在初始时执行，如果存在已启用且匹配的 provisioning 规则，则 CAP 加入时会自动执行 Provision。  
如果调整了与已预配置接口关联的任何配置模板，则在将更改应用到该模板后，所有更改都会立即“推送”，无需重新创建已存在的接口。  
Provisioning 本身并非用于发送配置，其本质是创建一个新接口。在大多数情况下，当 CAP 接口已在运行时，无需再执行手动 Provisioning。
:::

### CAPSMAN Datapath

Datapath 设置控制与数据转发相关的方面。在 CAPsMAN 上，datapath 设置在 datapath 模板菜单 **/interface/wifi/datapath/** 中配置，也可直接在配置模板或接口菜单中作为带有 **datapath.** 前缀的设置进行配置。

共有 2 种主要的转发/流量处理模式：

- 本地转发模式（`traffic-processing=on-cap`），CAP 在本地转发往来于无线接口的数据；
- CAPsMAN 转发模式（`traffic-processing=on-capsman`），CAP 将无线接收到的所有数据发送给 CAPsMAN，并且仅发送从 CAPsMAN 接收到的无线数据。

:::info
从 **7.21beta2** 版本开始，才支持 CAPsMAN 转发。**在旧版本中，仅支持 CAP 转发。**

**wifi-qcom-ac** 设备不支持 CAPsMAN 转发（wifi-qcom-ac 驱动仅**支持** **本地转发**）。
:::

### CAPsMAN - CAP 简单配置示例 {#capsman---cap-simple-configuration-example}

WiFi 中的 CAPsMAN 与普通 WiFi 接口使用相同的菜单，也就是说，向 CAPs 传递配置时，必须使用与普通 WiFi 接口相同的配置、安全、信道配置等。

:::info
可直接在 `/interface/wifi/configuration` 下配置子配置菜单，或在主配置文件中引用之前创建的配置文件
:::

#### CAPsMAN

```ros
#create a security profile
/interface/wifi/security
add authentication-types=wpa3-psk name=sec1 passphrase=HaveAg00dDay

#create configuration profiles to use for provisioning
/interface/wifi/configuration
add country=Latvia name=5ghz security=sec1 ssid=CAPsMAN_5
add name=2ghz security=sec1 ssid=CAPsMAN2
add country=Latvia name=5ghz_v security=sec1 ssid=CAPsMAN5_v

#configure provisioning rules, configure band matching as needed
/interface/wifi/provisioning
add action=create-dynamic-enabled master-configuration=5ghz slave-configurations=5ghz_v supported-bands=\
    5ghz-n
add action=create-dynamic-enabled master-configuration=2ghz supported-bands=2ghz-n

#enable CAPsMAN service
/interface/wifi/capsman
set ca-certificate=auto enabled=yes
```

#### CAP

```ros
#enable CAP service, in this case CAPsMAN is on the same LAN, but you can also specify "caps-man-addresses=x.x.x.x" here
/interface/wifi/cap/set enabled=yes

#set configuration.manager= on the WiFi interface that should act as CAP
/interface/wifi/set wifi1,wifi2 configuration.manager=capsman-or-local
```

:::warning
如果 CAP 是 hAP ax<sup>2</sup> 或 hAP ax<sup>3</sup>，强烈建议在 CAP 上的网桥配置中启用 RSTP。

configuration.manager 只应在 CAP 设备本身上设置，请勿将其传递给所下发的 CAP 或配置配置文件。
:::

:::info
应充当 CAP 的接口需要在 `/interface/wifi/set wifi1 configuration.manager=` 下进行额外配置。
:::

### CAPsMAN - CAP VLAN 配置示例 {#capsman---cap-vlan-configuration-example}

本示例中，将 VLAN10 分配给主 SSID，并为访客网络添加 VLAN20；CAPsMAN 上的 ether5 连接到 CAP。

:::info
使用 “wifi-qcom” 软件包的 CAP 可以通过 CAPsMAN 的 Datapath 获取 “vlan-id”；使用 “wifi-qcom-ac” 软件包的 CAP 则需要使用本示例末尾提供的配置。
:::

#### CAPsMAN

```ros
/interface/bridge
add name=br vlan-filtering=yes
/interface/vlan
add interface=br name=MAIN vlan-id=10
add interface=br name=GUEST vlan-id=20
/interface/wifi/datapath
add bridge=br name=MAIN vlan-id=10
add bridge=br name=GUEST vlan-id=20
/interface/wifi/security
add authentication-types=wpa2-psk,wpa3-psk ft=yes ft-over-ds=yes name=Security_MAIN passphrase=HaveAg00dDay
add authentication-types=wpa2-psk,wpa3-psk ft=yes ft-over-ds=yes name=Security_GUEST passphrase=HaveAg00dDay
/interface/wifi/configuration
add datapath=MAIN name=MAIN security=Security_MAIN ssid=MAIN_Network
add datapath=GUEST name=GUEST security=Security_GUEST ssid=GUEST_Network
/ip/pool
add name=dhcp_pool0 ranges=192.168.1.2-192.168.1.254
add name=dhcp_pool1 ranges=192.168.10.2-192.168.10.254
add name=dhcp_pool2 ranges=192.168.20.2-192.168.20.254
/ip/dhcp-server
add address-pool=dhcp_pool0 disabled=yes interface=br name=dhcp1
add address-pool=dhcp_pool1 interface=MAIN name=dhcp2
add address-pool=dhcp_pool2 interface=GUEST name=dhcp3
/interface/bridge/port
add bridge=br interface=ether5 
add bridge=br interface=ether4 
add bridge=br interface=ether3 
add bridge=br interface=ether2 
/interface/bridge/vlan
add bridge=br tagged=br,ether5,ether4,ether3,ether2 vlan-ids=20
add bridge=br tagged=br,ether5,ether4,ether3,ether2 vlan-ids=10
/interface/wifi/capsman
set enabled=yes interfaces=br
/interface/wifi/provisioning
add action=create-dynamic-enabled master-configuration=MAIN slave-configurations=GUEST supported-bands=5ghz-ax
add action=create-dynamic-enabled master-configuration=MAIN slave-configurations=GUEST supported-bands=2ghz-ax
/ip/address
add address=192.168.1.1/24 interface=br network=192.168.1.0
add address=192.168.10.1/24 interface=MAIN network=192.168.10.0
add address=192.168.20.1/24 interface=GUEST network=192.168.20.0
/ip/dhcp-server/network
add address=192.168.1.0/24 gateway=192.168.1.1
add address=192.168.10.0/24 gateway=192.168.10.1
add address=192.168.20.0/24 gateway=192.168.20.1
/system/identity
set name=cAP_Controller
```

#### 使用 “wifi-qcom” 软件包的 CAP {#cap-using-wifi-qcom-package}

```ros
/interface/bridge
add name=bridgeLocal
/interface/wifi/datapath
add bridge=bridgeLocal comment=defconf disabled=no name=capdp
/interface/wifi
set [ find default-name=wifi1 ] configuration.manager=capsman datapath=capdp disabled=no
set [ find default-name=wifi2 ] configuration.manager=capsman datapath=capdp disabled=no
/interface/bridge/port
add bridge=bridgeLocal comment=defconf interface=ether1
add bridge=bridgeLocal comment=defconf interface=ether2
add bridge=bridgeLocal comment=defconf interface=ether3
add bridge=bridgeLocal comment=defconf interface=ether4
add bridge=bridgeLocal comment=defconf interface=ether5
/interface/wifi/cap
set discovery-interfaces=bridgeLocal enabled=yes slaves-datapath=capdp
/ip/dhcp-client
add interface=bridgeLocal disabled=no
```

#### 使用 “wifi-qcom-ac” 软件包的 CAP {#cap-using-wifi-qcom-ac-package}

```ros
/interface/bridge
add name=bridgeLocal vlan-filtering=yes
/interface/wifi
set [ find default-name=wifi1 ] configuration.manager=capsman disabled=no
set [ find default-name=wifi2 ] configuration.manager=capsman disabled=no
/interface/bridge/port
add bridge=bridgeLocal comment=defconf interface=ether1
add bridge=bridgeLocal comment=defconf interface=ether2
add bridge=bridgeLocal comment=defconf interface=ether3
add bridge=bridgeLocal comment=defconf interface=ether4
add bridge=bridgeLocal comment=defconf interface=ether5
add bridge=bridgeLocal interface=wifi1 pvid=10
add bridge=bridgeLocal interface=wifi21 pvid=20
add bridge=bridgeLocal interface=wifi2 pvid=10
add bridge=bridgeLocal interface=wifi22 pvid=20
/interface/bridge/vlan
add bridge=bridgeLocal tagged=ether1 untagged=wifi1,wifi2 vlan-ids=10
add bridge=bridgeLocal tagged=ether1 untagged=wifi21,wifi22 vlan-ids=20
/interface/wifi/cap
set discovery-interfaces=bridgeLocal enabled=yes slaves-static=yes
```

:::info
检查动态创建的接口，并将 PVID 分配给相应的接口。请勿使用 `/interface/bridge/port/add bridge=bridgeLocal interface=all`，否则将无法为 wifi 接口应用 PVID。
:::

此外，还需将以下配置添加到 **CAPsMAN 配置**中：

```ros
/interface/wifi/datapath
add bridge=br name=DP_AC
/interface/wifi/configuration
add datapath=DP_AC name=MAIN_AC security=Security_MAIN ssid=MAIN_Network
add datapath=DP_AC name=GUEST_AC security=Security_GUEST ssid=GUEST_Network
/interface/wifi/provisioning
add action=create-dynamic-enabled master-configuration=MAIN_AC slave-configurations=GUEST_AC supported-bands=5ghz-ac
add action=create-dynamic-enabled master-configuration=MAIN_AC slave-configurations=GUEST_AC supported-bands=2ghz-n
```

:::info
将示例开头的 datapath “MAIN/GUEST” 传给 “wifi-qcom-ac” CAP 会造成配置错误，请确保对此类设备使用未指定 “vlan-id” 的 datapath。

使用 wifi-qcom-ac 驱动时，无需在 CAPSMAN 上设置 datapath。该示例只是说明必须省略 “vlan-id”。
:::

### CAPsMAN - OWE 配置示例 {#capsman---owe-configuration-example}

#### CAPsMAN

```ros
/interface/wifi/configuration
add country=Latvia disabled=no hide-ssid=yes name=OWE security.authentication-types=owe .owe-transition-interface=auto ssid=MikroTik_OWE
add country=Latvia disabled=no name=open security.owe-transition-interface=auto ssid=Mikrotik_open

/interface/wifi/provisioning
add action=create-dynamic-enabled disabled=no master-configuration=open slave-configurations=OWE

/interface/wifi/capsman
set ca-certificate=auto enabled=yes
```

#### CAP

```ros
/interface/wifi/cap/set enabled=yes
/interface/wifi/set wifi1,wifi2 configuration.manager=capsman-or-local
```

## 属性参考 {#property-reference}

### CAPsMAN 全局配置 {#capsman-global-configuration}

菜单：`/interface/wifi/capsman`

| 属性 | 描述 |
| :-- | :-- |
| **ca-certificate** (*auto \| certificate name*) | 设备 CA 证书。CAPsMAN 服务器需要证书，CAP 上的证书为可选。 |
| **certificate** (*auto \| certificate name \| none*; Default: **none**) | 设备证书 |
| **enabled** *(no* \| *yes*) | 禁用或启用 CAPsMAN 功能 |
| **package-path** (*string*) | RouterOS 软件包所在的文件夹位置。例如，使用“/upgrade”指定文件区域中的升级文件夹。如果设置为空字符串，CAPsMAN 可以使用 RouterOS 内置软件包。请注意，在这种情况下，只有与 CAPsMAN 架构相同的 CAP 才会升级。 |
| **require-peer-certificate** (*yes \| no; Default: **no**)* | 要求所有连接的 CAP 均持有有效证书 |
| **upgrade-policy** *(none \| require-same-version \| suggest-same-upgrade; Default: **none**)* | 升级策略选项 <br/><ul><li>none：不执行升级</li><li>require-same-version：CAPsMAN 建议升级 CAP 的 RouterOS 版本；如果升级失败，则不会配置该 CAP。（仍可手动配置）</li><li>suggest-same-version：CAPsMAN 建议升级 CAP 的 RouterOS 版本；如果升级失败，仍会进行配置</li></ul> |
| **interfaces** *(all \| interface name \| none; Default: **all**)* | CAPsMAN 用于监听二层 CAP 连接的接口 |

### CAPsMAN 配置 {#capsman-provisioning}

匹配无线射频的配置规则在 `/interface/wifi/provisioning/` 菜单中设置：

| 属性 | 说明 |
| :-- | :-- |
| **action** (*create-disabled \| create-enabled \| create-dynamic-enabled \| none; Default: **none**)* | 当规则匹配时执行的操作，由以下设置指定：<ul><li><strong>create-disabled</strong> - 为射频创建已禁用的静态接口。即接口将绑定到射频，但在手动启用接口之前，射频不会运行；</li><li><strong>create-enabled</strong> - 创建已启用的静态接口。即接口将绑定到射频，且射频将可工作；</li><li><strong>create-dynamic-enabled</strong> - 创建已启用的动态接口。即接口将绑定到射频，且射频将可工作；</li><li><strong>none</strong> - 不执行任何操作，使射频保持未预配状态；</li></ul> enabled 与 dynamic-enabled 的基本区别在于，动态接口无法手动编辑以覆盖设置，也无法在防火墙或其他菜单中引用，因为它们会被重新创建。无论哪种情况，任何 <code>/interface/wifi/configuration</code> 的更改都会自动推送到 CAP。 |
| **comment** (*string*) | 预配规则的简短说明 |
| **common-name-regexp** (*string*) | 用于按通用名称匹配射频的正则表达式。每个 CAP 的通用名称标识可在 `/interface/wifi/radio` 下作为值 "REMOTE-CAP-NAME" 找到 |
| **supported-bands** (*2ghz-ax \| 2ghz-be \| 2ghz-g \| 2ghz-n \| 5ghz-a \| 5ghz-ac \| 5ghz-ax \| 5ghz-be \| 5ghz-n \| 60ghz-ad \| 6ghz-ax \| 6ghz-be*) | 按支持的无线模式匹配射频。此参数接受一个或多个频段，以逗号分隔的列表表示（例如 *supported-bands=5ghz-ac,5ghz-ax*）。指定多个频段时，设备必须支持所有列出的频段，匹配才能成功，定义的配置才会被应用。 |
| **supported-hw-caps** (*beacon-protection \| channel-switch \| hw-protection-mode \| mlo \| qos-qualifier \| sniffer \| spectral*) | 按射频支持的附加功能进行匹配，这些功能由 `/interface/wifi/radio` 下的 *hw-caps* 字段报告。接受一个或多个逗号分隔的值。射频必须支持所有列出的能力，才能匹配此预配规则。 |
| **identity-regexp** (*string*) | 用于按路由器身份匹配射频的正则表达式 |
| **address-ranges** (*IpAddressRange[,IpAddressRanges] max 100x*;) | 匹配 IP 位于所配置地址范围内的 CAP。仅适用于通过 IP（而非 MAC 地址）加入 CAPsMAN 的 CAP。 |
| **master-configuration** (*string*) | 如果 **action** 指定创建接口，则会创建一个新的主接口，其配置设置为此配置方案 |
| **multi-link-mode** (*all \| auto \| disabled \| master; Default: **disabled**)* | 控制预配期间的 MLO（多链路操作）行为。<ul><li><strong>all</strong> 或 <strong>auto</strong> - CAPsMAN 会自动将预配的 WiFi 接口分配为 MLD 接口的关联链路。如果尚不存在匹配的 MLD 接口，则会使用相应配置创建一个。这适用于主接口和从接口；</li><li><strong>disabled</strong> - 预配期间不创建或分配 MLD 接口；</li><li><strong>master</strong> - 行为与 <strong>all</strong> 或 <strong>auto</strong> 相同，但仅将主接口添加为关联的 MLD 链路；</li></ul> |
| **name-format** (*string*) | 用于构造已预配接口名称的基础字符串。每个新接口都将通过取基础字符串并在其末尾追加数字来创建。仅当字符串不唯一时才会追加数字。 <br/> 如果字符串中包含字符序列 <strong>%I</strong>，它将被替换为 cAP 的系统身份，<strong>%C</strong> 将被替换为 cAP 的 TLS 证书的通用名称，<strong>%R</strong>（或小写的 <strong>%r</strong>）将被替换为 CAP 的射频 MAC <br/> 默认值："cap-wifi" |
| **slave-name-format** (*string*) | 用于构造虚拟接口名称的基础字符串。每个新接口都将通过取基础字符串并在其末尾追加数字来创建。仅当字符串不唯一时才会追加数字。 <br/> 如果字符串中包含字符序列 <strong>%v</strong>，它将被替换为 "virtual"；如果包含字符序列 <strong>%m</strong>，它将被替换为主接口的名称；如果包含字符序列 <strong>%I</strong>，它将被替换为 cAP 的系统身份，<strong>%C</strong> 将被替换为 cAP 的 TLS 证书的通用名称，<strong>%R</strong>（或小写的 <strong>%r</strong>）将被替换为 CAP 的射频 MAC <br/> 默认值："<em>master-interface-name</em>-virtual" |
| **radio-mac** (*MAC address*) | 要匹配的射频的 MAC 地址。无默认值。 |
| **slave-configurations** (*string*) | 如果 **action** 指定创建接口，则会为此列表中的每个配置方案创建一个新的从接口。 |
| **disabled** (*yes* *\| no*) | 指定是否禁用预配规则。 |

### CAP 配置 {#cap-configuration}

菜单：`/interface/wifi/cap`

| 属性 | 描述 |
| :-- | :-- |
| **caps-man-addresses** *（IP 地址或主机名列表；默认值：*  \_capsman.\_tcp.lan） | 以逗号分隔的 Manager IP 地址或主机名列表，CAP 在发现过程中将尝试联系这些地址或主机名 |
| **caps-man-names** () | CAP 将连接的有序 CAPs Manager 名称列表；如果为空，CAP 不检查 Manager 名称 |
| **discovery-interfaces** *（接口列表）* | CAP 应在其上尝试发现 Manager 的接口列表 |
| **lock-to-caps-man** (*yes \| no; 默认值：**no***) | 设置 CAP 是否锁定到其连接的第一个 CAPsMAN。 |
| **slaves-static** (*yes \| no; 默认值：**no***) | 创建静态虚拟接口，并允许为这些接口分配 IP 配置。在应用来自 CAPsMAN 的配置时，使用 MAC 地址记住每个静态接口。 |
| **mld-static** (*yes \| no; 默认值：**no***) | 设置为 yes 时，由 CAPsMAN 在 cAP 上创建的 MLD 接口为静态；否则为动态。静态接口具有持久的内部 ID，可以手动操作、添加到网桥、在防火墙规则中引用等。动态接口在重启后不会保留。应为它们分配适当的 datapath 配置文件。 |
| **caps-man-certificate-common-names** () | CAP 将连接的 Manager 证书 CommonName 列表；如果为空，CAP 不检查 Manager 证书 CommonName |
| **certificate** () | 用于认证的证书 |
| **enabled** (*yes \| no; 默认值：**no***) | 禁用或启用 CAP 功能 |
| **current-caps-man-address** () | 显示当前使用的 CAPsMAN 地址 |
| **current-caps-man-identity** () | 显示当前使用的 CAPsMAN 标识 |
| **slaves-datapath** *(datapath 配置文件)* | 应用于从接口的 datapath 配置文件。主要用于指定一个网桥，从接口会在 CAP 上自动添加到该网桥。使用本地转发（*traffic-processing=on-cap*）时必须设置，因为在该模式下所有路由和转发决策都由 CAP 本身做出，CAPsMAN 不会将这些接口包含在其自身的网桥中，因此必须在此处或在 CAP 上手动设置 datapath。 |
| **mld-datapath** *(datapath 配置文件)* | 应用于由 CAPsMAN 创建的 MLD 接口的 datapath 配置文件。决定 MLD 接口上流量的转发方式，包括该接口添加到哪个网桥，以及转发是在 CAP 上本地处理还是由 CAPsMAN 集中处理。仅在 MLD 使用时生效。 |

### 远程 CAP {#remote-cap}

运行 `/interface/wifi/capsman/remote-cap/print detail` 命令可以查看远程 CAP 的信息。

| 属性 | 说明 |
| :-- | :-- |
| **address**(*IP address/MAC address%interface*) | CAP 的 IP 地址，或用于连接 CAPsMAN 的 MAC 地址 |
| **identity** (*list of integers*) | CAP 已配置的系统标识 |
| **board-name** (*string*) | 描述型号名称 |
| **serial** (*string*) | CAP 的序列号 |
| **version** (*string*) | CAP 的 RouterOS 版本 |
| **base-mac** (*MAC address*) | CAP 提供的 Base-MAC，格式为：'[XX:XX:XX:XX:XX:XX]' |
| **common-name** (*string*) | CAP 的通用名称 |
| **connected-time** (*time*) | 自 CAP 连接到 CAPsMAN 以来经过的时间间隔 |
| **uptime** (*time*) | 自启动以来经过的时间间隔 |
