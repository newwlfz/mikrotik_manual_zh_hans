---
title: "WiFi CAPsMAN"
description: 'WiFi CAPsMAN (Controlled Access Point system Manager) for the wifi-qcom / wifi-qcom-ac packages centralizes management of multiple WiFi access points. Covers CAP discovery, radio provisioning, datapath/forwarding modes, VLAN and OWE examples, and the CAPsMAN/CAP/provisioning property reference.'
tags:
  - 'wifi'
  - 'caps-man'
  - 'capsman'
source: https://manual.mikrotik.com/docs/7.24/wireless/wifi/capsman
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T07:11:48.711Z"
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
CAPsMAN forwarding is only possible starting with **7.21beta2** version. **On older versions, only CAP forwarding is supported.**

CAPsMAN forwarding is not supported by **wifi-qcom-ac** devices (wifi-qcom-ac drivers only **support** **local forwarding**).
:::

### CAPsMAN - CAP simple configuration example

CAPsMAN in WiFi uses the same menu as a regular WiFi interface, meaning when you pass configuration to CAPs, you have to use the same configuration, security, channel configuration, etc. as you would for regular WiFi interfaces.

:::info
You can configure sub-configuration menus, directly under `/interface/wifi/configuration` or reference previously created profiles in the main configuration profile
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
If the CAP is hAP ax<sup>2</sup> or hAP ax<sup>3</sup>, it is strongly recommended to enable RSTP in the bridge configuration, on the CAP

configuration.manager should only be set on the CAP device itself, don't pass it to the CAP or configuration profile that you provision.
:::

:::info
The interface that should act as CAP needs additional configuration under `/interface/wifi/set wifi1 configuration.manager=`
:::

### CAPsMAN - CAP VLAN configuration example

In this example, we will assign VLAN10 to our main SSID, and will add VLAN20 for the guest network, ether5 from CAPsMAN is connected to CAP.

:::info
CAPs using "wifi-qcom" package can get "vlan-id" via Datapath from CAPsMAN, CAPs using "wifi-qcom-ac" package will need to use the configuration provided at the end of this example.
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

#### CAP using "wifi-qcom" package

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

#### CAP using "wifi-qcom-ac" package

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
Check the dynamically created interface and assign the PVID to the appropriate one. Make sure not to use `/interface/bridge/port/add bridge=bridgeLocal interface=all`, as this will prevent you from applying PVIDs to wifi interfaces.
:::

Additionally, the configuration below has to be added to the **CAPsMAN configuration**:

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
Passing datapaths "MAIN/GUEST" from the start of the example to "wifi-qcom-ac" CAP would be a misconfiguration, make sure to use datapath without "vlan-id" specified to such devices.

With wifi-qcom-ac drivers, datapath setting on the CAPSMAN is not needed. The example, simply, showcases that "vlan-id" must be omitted.
:::

### CAPsMAN - OWE configuration example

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

## Property reference

### CAPsMAN Global Configuration

Menu: `/interface/wifi/capsman`

| Property | Description |
| :-- | :-- |
| **ca-certificate** (*auto \| certificate name*) | Device CA certificate, CAPsMAN server requires a certificate, certificate on CAP is optional. |
| **certificate** (*auto \| certificate name \| none*; Default: **none**) | Device certificate |
| **enabled** *(no* \| *yes*) | Disable or enable CAPsMAN functionality |
| **package-path** (*string*) | Folder location for the RouterOS packages. For example, use "/upgrade" to specify the upgrade folder from the files section. If an empty string is set, CAPsMAN can use built-in RouterOS packages. Note that in this case only CAPs with the same architecture as CAPsMAN will be upgraded. |
| **require-peer-certificate** (*yes \| no; Default: **no**)* | Require all connecting CAPs to have a valid certificate |
| **upgrade-policy** *(none \| require-same-version \| suggest-same-upgrade; Default: **none**)* | Upgrade policy options <br/><ul><li>none - do not perform upgrade</li><li>require-same-version - CAPsMAN suggests upgrading the CAP RouterOS version and, if it fails, it will not provision the CAP. (Manual provision is still possible)</li><li>suggest-same-version - CAPsMAN suggests upgrading the CAP RouterOS version and if it fails, it will still be provisioned</li></ul> |
| **interfaces** *(all \| interface name \| none; Default: **all**)* | Interfaces on which CAPsMAN will listen for layer 2 CAP connections |

### CAPsMAN Provisioning

Provisioning rules for matching radios are configured in `/interface/wifi/provisioning/` menu:

| Property | Description |
| :-- | :-- |
| **action** (*create-disabled \| create-enabled \| create-dynamic-enabled \| none; Default: **none**)* | Action to take if rule matches are specified by the following settings:<ul><li><strong>create-disabled</strong> - create disabled static interfaces for radio. I.e., the interfaces will be bound to the radio, but the radio will not be operational until the interface is manually enabled;</li><li><strong>create-enabled</strong> - create enabled static interfaces. I.e., the interfaces will be bound to the radio and the radio will be operational;</li><li><strong>create-dynamic-enabled</strong> - create enabled dynamic interfaces. I.e., the interfaces will be bound to the radio, and the radio will be operational;</li><li><strong>none</strong> - do nothing, leaves radio in the non-provisioned state;</li></ul> The basic difference between enabled and dynamic-enabled, is that dynamic interfaces can't be manually edited to override settings and can't be referenced in firewall or other menus, since they will be recreated. In both cases any <code>/interface/wifi/configuration</code> changes will be pushed to CAP automatically. |
| **comment** (*string*) | Short description of the Provisioning rule |
| **common-name-regexp** (*string*) | Regular expression to match radios by common name. Each CAP's common name identifier can be found under `/interface/wifi/radio` as value "REMOTE-CAP-NAME" |
| **supported-bands** (*2ghz-ax \| 2ghz-be \| 2ghz-g \| 2ghz-n \| 5ghz-a \| 5ghz-ac \| 5ghz-ax \| 5ghz-be \| 5ghz-n \| 60ghz-ad \| 6ghz-ax \| 6ghz-be*) | Match radios by supported wireless modes. This parameter accepts one or more bands as a comma-separated list (for example, *supported-bands=5ghz-ac,5ghz-ax*). When multiple bands are specified, the device must support all listed bands for the match to succeed and for the defined configuration to be applied. |
| **supported-hw-caps** (*beacon-protection \| channel-switch \| hw-protection-mode \| mlo \| qos-qualifier \| sniffer \| spectral*) | Matches radios by their supported additional features, as reported in the *hw-caps* field under `/interface/wifi/radio`. Accepts one or more comma-separated values. A radio must support all listed capabilities to match this provisioning rule. |
| **identity-regexp** (*string*) | Regular expression to match radios by router identity |
| **address-ranges** (*IpAddressRange[,IpAddressRanges] max 100x*;) | Match CAPs with IPs within the configured address range. Will only work for CAPs that joined CAPsMAN using IP, not MAC address. |
| **master-configuration** (*string*) | If **action** specifies to create interfaces, then a new master interface with its configuration set to this configuration profile will be created |
| **multi-link-mode** (*all \| auto \| disabled \| master; Default: **disabled**)* | Controls MLO (Multi-Link Operation) behavior during provisioning.<ul><li><strong>all</strong> or <strong>auto</strong> - CAPsMAN will automatically assign the provisioned WiFi interfaces as affiliated links of an MLD interface. If a matching MLD interface does not already exist, one will be created using the corresponding configuration. This applies to both master and slave interfaces;</li><li><strong>disabled</strong> - no MLD interface is created or assigned during provisioning;</li><li><strong>master</strong> - same behavior as <strong>all</strong> or <strong>auto</strong>, but only the master interface is added as an affiliated MLD link;</li></ul> |
| **name-format** (*string*) | Base string to use when constructing names of provisioned interfaces. Each new interface will be created by taking the base string and appending a number to the end of it. A number will only be appended if the string is not unique. <br/> If included in the string, the character sequence <strong>%I</strong> will be replaced by the system identity of the cAP, <strong>%C</strong> will be replaced with the cAP's TLS certificate's Common Name, <strong>%R</strong>, or <strong>%r</strong> for lowercase, will be replaced with the CAP's radio MAC <br/> Default: "cap-wifi" |
| **slave-name-format** (*string*) | Base string to use when constructing names of virtual interfaces. Each new interface will be created by taking the base string and appending a number to the end of it. A number will only be appended if the string is not unique. <br/> If included in the string, the character sequence <strong>%v</strong> will be replaced with "virtual", the character sequence <strong>%m</strong> will be replaced with the name of the master interface, if included in the string, the character sequence <strong>%I</strong> will be replaced by the system identity of the cAP, <strong>%C</strong> will be replaced with the cAP's TLS certificate's Common Name, <strong>%R</strong>, or <strong>%r</strong> for lowercase, will be replaced with the CAP's radio MAC <br/> Default: "<em>master-interface-name</em>-virtual" |
| **radio-mac** (*MAC address*) | MAC address of radio to be matched. No default value. |
| **slave-configurations** (*string*) | If the **action** specifies to create interfaces, then a new slave interface for each configuration profile in this list is created. |
| **disabled** (*yes* *\| no*) | Specifies if the provision rule is disabled. |

### CAP configuration

Menu: `/interface/wifi/cap`

| Property | Description |
| :-- | :-- |
| **caps-man-addresses** *(list of IP addresses or host names; Default:*  \_capsman.\_tcp.lan) | List of comma-separated Manager IP addresses or host names that CAP will attempt to contact during discovery |
| **caps-man-names** () | An ordered list of CAPs Manager names that the CAP will connect to, if empty - CAP does not check Manager name |
| **discovery-interfaces** (*list of interfaces*) | List of interfaces over which CAP should attempt to discover the Manager |
| **lock-to-caps-man** (*yes \| no; Default: **no***) | Sets if CAP should lock to the first CAPsMAN it connects to. |
| **slaves-static** (*yes \| no; Default: **no***) | Creates Static Virtual Interfaces and allows the possibility to assign IP configuration to those interfaces. MAC address is used to remember each static-interface when applying the configuration from the CAPsMAN. |
| **mld-static** (*yes \| no; Default: **no***) | When set to yes, MLD interfaces created on cAP by CAPsMAN ar static; otherwise, they are dynamic. Static interfaces have persistent internal IDs and can be manually manipulated, added to bridges, referenced in firewall rules etc. Dynamic interfaces do not persist between reboots. They should be assigned an appopriate datapath profile. |
| **caps-man-certificate-common-names** () | List of Manager certificate CommonNames that CAP will connect to, if empty - CAP does not check Manager certificate CommonName |
| **certificate** () | Certificate to use for authenticating |
| **enabled** (*yes \| no; Default: **no***) | Disable or enable the CAP feature |
| **current-caps-man-address** () | Shows currently used CAPsMAN address |
| **current-caps-man-identity** () | Shows currently used CAPsMAN identity |
| **slaves-datapath** *(datapath profile)* | Datapath profile to apply to the slave interfaces. Primarily used to designate a bridge that slave interfaces are automatically added to on the CAP. Required when using local forwarding (*traffic-processing=on-cap*), since in that mode all routing and forwarding decisions are made by the CAP itself — CAPsMAN does not include those interfaces in its own bridge, so a datapath must be set either here or manually on the CAP. |
| **mld-datapath** *(datapath profile)* | Datapath profile to apply to the MLD interfaces created by CAPsMAN. Determines how traffic is forwarded on the MLD interface, including which bridge it is added to and whether forwarding is handled locally on the CAP or centrally by CAPsMAN. Has effect only when MLD is in use. |

### Remote CAP

Information about the remote CAPs can be seen by running the `/interface/wifi/capsman/remote-cap/print detail` command.

| Property | Description |
| :-- | :-- |
| **address**(*IP address/MAC address%interface*) | IP address of CAP or MAC address used to connect to CAPsMAN |
| **identity** (*list of integers*) | Configured system identity of CAP |
| **board-name** (*string*) | Describes the model name |
| **serial** (*string*) | The serial number of CAP |
| **version** (*string*) | RouterOS version of CAP |
| **base-mac** (*MAC address*) | Base-MAC provided by CAP in the form: '[XX:XX:XX:XX:XX:XX]' |
| **common-name** (*string*) | Common name of the CAP |
| **connected-time** (*time*) | Time interval passed since the CAP connected to CAPsMAN |
| **uptime** (*time*) | Time interval passed since boot-up |
