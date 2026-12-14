---
title: "CAPsMAN"
description: 'This page documents CAPsMAN (Centralized Access Point Management) in RouterOS, covering configuration of wireless controller settings including AAA authentication, RADIUS server integration, access lists for client management, and security profiles. It provides detailed parameters like MAC address formatting, caching intervals, and RADIUS accounting updates, along with example configurations for radius authentication across multiple SSIDs.'
tags:
  - 'caps-man'
  - 'radius'
  - 'access-list'
source: https://manual.mikrotik.com/docs/7.24/wireless/abgn/capsman
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T04:36:41.178Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
这是旧版 CAPsMAN（`/caps-man`），供运行 `wireless` 软件包（`/interface/wireless`）的设备使用。对于运行 `wifi-qcom` 或 `wifi-qcom-ac` 软件包（`/interface/wifi` 菜单）的设备，请参阅 [WiFi CAPsMAN](/docs/wireless/abgn/capsman)。二者相互独立：WiFi CAP 只能加入 WiFi CAPsMAN，旧版 CAP 只能加入旧版 CAPsMAN。
:::

本节介绍 CAPsMAN 无线控制器的文档。可用于为受支持的 RouterOS 无线设备配置集中式接入点管理。

<DocCardList />

## CAPsMAN AAA

用于配置 CAPsMAN AAA 功能的设置位于 `/caps-man/aaa` 菜单中：

| 属性 | 说明 |
| :-- | :-- |
| **mac-format** (*string*; Default: **XX:XX:XX:XX:XX:XX**) | 控制接入点在 MAC 认证和 MAC 计费 RADIUS 请求的 User-Name 属性中如何编码客户端的 MAC 地址。 |
| **mac-mode** (*as-username \| as-username-and-password*; Default: **as-username**) | 默认情况下，接入点在 MAC 认证期间发送 Access-Request 时使用空密码。当该属性设置为 as-username-and-password 时，接入点将把与 User-Name 属性相同的值用于 User-Password 属性。 |
| **mac-caching** (*disabled \| time-interval*; Default: **disabled**) | 如果将该值设置为时间间隔，接入点会缓存 RADIUS MAC 认证响应指定的时间，并且如果已存在匹配的缓存条目，则不会联系 RADIUS 服务器。值 disabled 将禁用缓存。接入点将始终联系 RADIUS 服务器。 |
| **interim-update** (*disabled \| time-interval*; Default: **disabled**) | 使用 RADIUS 计费时，接入点会定期向 RADIUS 服务器发送计费信息更新。该属性指定默认更新间隔，RADIUS 服务器可使用 [Acct-Interim-Interval](#capsman-aaa) 属性覆盖该间隔。 |
| **called-format** (*mac \| mac:ssid \| ssid*; Default: **mac:ssid**) | “called-id”标识符传递给 RADIUS 的格式。配置 RADIUS 服务器客户端时，可以指定“called-id”以区分多个条目。 |

### 示例 {#example}

假设其余设置均已配置完成，仅剩“Security”部分尚未设置。

#### 使用单个服务器进行 RADIUS 认证 {#radius-authentication-with-one-server}

1. 创建 CAPsMAN 安全配置。

2. 配置 RADIUS 服务器客户端。

3. 将该配置分配到主配置文件（或直接分配到 CAP 本身）。

```ros
/caps-man/security/add authentication-types=wpa2-eap eap-methods=passthrough encryption=aes-ccm group-encryption=aes-ccm name=radius
/radius/add address=x.x.x.x secret=SecretUserPass service=wireless
/caps-man/configuration/set security=radius
```

#### 为每个 SSID 使用不同 RADIUS 服务器的 RADIUS 认证 {#radius-authentication-with-different-radius-servers-for-each-ssid}

1. 创建 CAPsMAN 安全配置。

2. 配置 AAA 设置。

3. 配置 RADIUS 服务器客户端。

4. 将该配置分配给主配置模板（或直接分配给 CAP 本身）。

```ros
/caps-man/security/add authentication-types=wpa2-eap eap-methods=passthrough encryption=aes-ccm group-encryption=aes-ccm name=radius 
/caps-man/aaa/set called-format=ssid 
/radius/add address=x.x.x.x secret=SecretUserPass service=wireless called-id=SSID1 
/radius/add address=y.y.y.y secret=SecretUserPass service=wireless called-id=SSID2 
/caps-man/configuration/set security=radius
```

现在，所有使用 ssid=**SSID1** 连接到 CAP 的客户端，其 RADIUS 认证请求都会发送到 **x.x.x.x**；所有使用 ssid=**SSID2** 连接到 CAP 的客户端，其 RADIUS 认证请求都会发送到 **y.y.y.y**

## CAPsMAN 访问列表 {#capsman-access-list}

CAPsMAN 上的访问列表是一个有序规则列表，用于允许或拒绝客户端连接到 CAPsMAN 控制下的任意 CAP。当客户端尝试连接到由 CAPsMAN 控制的 CAP 时，CAP 会将请求转发给 CAPsMAN。作为注册过程的一部分，CAPsMAN 会查询访问列表，以确定是否应允许客户端连接。访问列表的默认行为是允许连接。

访问列表规则会逐条处理，直到找到匹配的规则。随后执行匹配规则中的操作。如果操作指定应接受该客户端，则接受该客户端，并可能用访问列表规则中指定的参数覆盖其默认连接参数。

访问列表在 `/caps-man/access-list` 菜单中配置。访问列表规则包含以下参数：

- 客户端匹配参数：
  - address - 客户端的 MAC 地址。
  - mask - 比较客户端地址时应用的 MAC 地址掩码。
  - interface - 可选的接口，用于与客户端实际连接的接口进行比较。
  - time - 规则匹配的时段和星期。
  - signal-range - 客户端信号必须落入才能匹配规则的信号范围。
  - allow-signal-out-of-range - 允许客户端信号始终或在一段时间内超出范围的选项。
- 操作参数 - 指定客户端匹配时执行的操作：
  - accept - 接受客户端。
  - reject - 拒绝客户端。
  - query-radius - 向 RADIUS 服务器查询特定客户端是否允许连接。
- 连接参数：
  - ap-tx-limit - 到客户端方向的发送速率限制。
  - client-tx-limit - 到 AP 方向的发送速率限制（仅适用于 RouterOS 客户端）。
  - client-to-client-forwarding - 指定是否允许将从该客户端接收的数据转发给连接到同一接口的其他客户端。
  - private-passphrase - 如果使用某种 PSK 认证算法，则为该客户端使用的 *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* PSK 口令。
  - radius-accounting - 指定在对此客户端进行 RADIUS 认证时是否应使用 RADIUS 流量计费。
  - vlan-mode - VLAN 标记模式，指定来自客户端的流量是否应打上标记（并在发往客户端时去掉标记）。
  - vlan-id - 进行 VLAN 标记时使用的 VLAN ID。

## CAPsMAN channel

信道组设置可用于配置与无线信道相关的设置列表，例如频段、频率、发射功率、扩展信道和宽度。

信道组设置通过 Channels 配置文件菜单 `/caps-man/channels` 进行配置。

| 属性 | 说明 |
| :-- | :-- |
| **band** (*2ghz-b \| 2ghz-b/g \| 2ghz-b/g/n \| 2ghz-onlyg \| 2ghz-onlyn \| 5ghz-a \| 5ghz-a/n \| 5ghz-onlyn*；默认值：) | 根据无线网卡的硬件能力定义工作射频频段和模式 |
| **comment** (*string*；默认值：) | 信道组配置文件的简短说明 |
| **extension-channel** (*Ce \| Ceee \| eC \| eCee \| eeCe \| eeeC \| disabled*；默认值：) | 扩展信道配置。（例如：Ce 表示扩展信道位于控制信道之上，eC 表示扩展信道位于控制信道之下） |
| **frequency** (*integer [0..4294967295]*；默认值：) | AP 工作信道的频率值，单位为 MHz。 |
| **name** (*string*；默认值：) | 信道组配置文件的描述性名称 |
| **tx-power** (*integer [-30..40]*；默认值：) | CAP 接口的发射功率（针对整个接口，而非各个链），单位为 dBm。无法将其设置为高于国家法规或接口所允许的值。默认情况下，使用国家或接口所允许的最大值。 |
| **width** (；默认值：) | 设置信道宽度，单位为 MHz。（例如：20、40） |
| **save-selected** (；默认值：**yes**) | 为 CAP 射频保存所选信道：CAP 重新连接到 CAPsMAN 后将选择此信道，并持续使用，直到对该 CAP 完成信道重新优化。 |

## CAPsMAN 配置 {#capsman-configuration}

Configuration profiles permit pre-defined 'top-level' master settings to be applied to CAP radios being provisioned.

Configuration Profiles are configured in the `/caps-man/configuration` menu:

| Property | Description |
| :-- | :-- |
| **channel** (*list*; Default: ) | User defined list taken from Channel names (`/caps-man/channels`) |
| **channel.band** (*2ghz-b \| 2ghz-b/g \| 2ghz-b/g/n \| 2ghz-onlyg \| 2ghz-onlyn \| 5ghz-a \| 5ghz-a/n \| 5ghz-onlyn \| 5ghz-a/n/ac \| 5ghz-only-ac*; Default: ) | Defines a set of used channels. |
| **channel.control-channel-width** (*40mhz-turbo \| 20mhz \| 10mhz \| 5mhz*; Default: ) | Defines a set of used channel widths. |
| **channel.extension-channel** (*Ce \| Ceee \| eC \| eCee \| eeCe \| eeeC \| xx \| xxxx \| disabled*; Default: ) | Extension channel configuration. (E.g. Ce = extension channel is above Control channel, eC = extension channel is below Control channel) |
| **channel.frequency** (*integer [0..4294967295]*; Default: ) | Channel frequency value in MHz on which AP will operate. If left blank, CAPsMAN will automatically determine the best frequency that is least occupied. |
| **channel.reselect-interval** (*time [00:00:00]; [00:00:00..00:00:00]*; Default: ) | The interval after which the least occupied frequency is chosen, can be defined as a random interval, ex. as "30m..60m". Works only if **channel.frequency** is left blank. |
| **channel.save-selected** (*yes \| no*; Default: **no**) | If channel frequency is chosen automatically and **channel.reselect-interval** is used, then it saves the last picked frequency. |
| **channel.secondary-frequency** (*integer [0..4294967295]*; Default: **auto**) | Specifies the second frequency that will be used for 80+80MHz configuration. Set it to **Disabled** in order to disable 80+80MHz capability. |
| **channel.skip-dfs-channels** (*yes \| no*; Default: **no**) | If **channel.frequency** is left blank, the selection will skip DFS channels |
| **channel.tx-power** (*integer [-30..40]*; Default: ) | TX Power for CAP interface (for the whole interface not for individual chains) in dBm. It is not possible to set higher than allowed by country regulations or interface. By default max allowed by country or interface is used. |
| **channel.width** (; Default: ) | Sets Channel Width in MHz. |
| **comment** (*string*; Default: ) | Short description of the Configuration profile |
| **country** (*name of the country \| no\_country\_set*; Default: **no\_country\_set**) | Limits available bands, frequencies and maximum transmit power for each frequency. Also specifies default value of **scan-list**. Value *no\_country\_set* is an FCC compliant set of channels. |
| **datapath** (*list*; Default: ) | User defined list taken from Datapath names (`/caps-man/datapath`) |
| **datapath.bridge** (*list*; Default: ) | Bridge to which particular interface should be automatically added as port. Required only when local-forwarding is not used. |
| **datapath.bridge-cost** (*integer [1..*200000000*]*; Default: ) | bridge port cost to use when adding as bridge port |
| **datapath.bridge-horizon** (*integer [0..4294967295]*; Default: ) | bridge horizon to use when adding as bridge port |
| **datapath.client-to-client-forwarding** (*yes \| no*; Default: **no**) | controls if client-to-client forwarding between wireless clients connected to interface should be allowed, in local forwarding mode this function is performed by CAP, otherwise it is performed by CAPsMAN |
| **datapath.interface-list** (; Default: ) |  |
| **datapath.l2mtu** (; Default: ) | set Layer2 MTU size |
| **datapath.local-forwarding** (*yes \| no*; Default: **no**) | Controls forwarding mode. If disabled, all L2 and L3 data will be forwarded to CAPsMAN, and further forwarding decisions will be made only then. **Note**, if disabled, make sure that each CAP interface MAC Address that participates in the same broadcast domain is unique (including local MACs, like Bridge-MAC). |
| **datapath.mtu** (; Default: ) | set MTU size |
| **datapath.openflow-switch** (; Default: ) | OpenFlow switch port (when enabled) to add interface to |
| **datapath.vlan-id** (*integer [1..4095]*; Default: ) | VLAN ID to assign to interface if vlan-mode enables use of VLAN tagging |
| **datapath.vlan-mode** (*use-service-tag \| use-tag*; Default: ) | Enables and specifies the type of VLAN tag to be assigned to the interface (causes all received data to get tagged with VLAN tag and allows the interface to only send out data tagged with given tag) |
| **disconnect-timeout** (; Default: ) |  |
| **distance** (; Default: ) |  |
| **frame-lifetime** (; Default: ) |  |
| **guard-interval** (*any \| long*; Default: **any**) | Whether to allow the use of short guard interval (refer to 802.11n MCS specification to see how this may affect throughput). "any" will use either short or long, depending on data rate, "long" will use long only. |
| **hide-ssid** (*yes \| no*; Default: ) | <ul><li><em>yes</em> - AP does not include SSID in the beacon frames and does not reply to probe requests that have broadcast SSID.</li><li><em>no</em> - AP includes SSID in the beacon frames and replies to probe requests that have broadcast SSID.</li></ul>This property has an effect only in AP mode. Setting it to <em>yes</em> can remove this network from the list of wireless networks that are shown by some client software. Changing this setting does not improve the security of the wireless network, because SSID is included in other frames sent by the AP. |
| **hw-protection-mode** (; Default: ) |  |
| **hw-retries** (; Default: ) |  |
| **installation** (*any \| indoor \| outdoor*; Default: **any**) |  |
| **keepalive-frames** (*enabled \| disabled*; Default: **enabled**) |  |
| **load-balancing-group** (*string*; Default: ) | Tags the interface to the load balancing group. For a client to connect to interface in this group, the interface should have the same number of already connected clients as all other interfaces in the group or smaller. Useful in setups where ranges of CAPs mostly overlap. |
| **max-sta-count** (*integer [1..2007]*; Default: ) | Maximum number of associated clients. |
| **mode** (; Default: **ap**) | Set operational mode. Only ap is currently supported. |
| **multicast-helper** (*default \| disabled \| full*; Default: **default**) | When set to full multicast packets will be sent with unicast destination MAC address, resolving multicast problems on a wireless link. This option should be enabled only on the access point, clients should be configured in <strong>station-bridge</strong> mode.<ul><li>disabled - disables the helper and sends multicast packets with multicast destination MAC addresses</li><li>full - all multicast packet MAC addresses are changed to unicast mac addresses prior to sending them out</li><li>default - default choice that currently is set to <em>disabled</em>. Value can be changed in future releases.</li></ul> |
| **name** (*string*; Default: ) | Descriptive name for the Configuration Profile |
| **rates** (; Default: ) | User defined list taken from Rates names (`/caps-man/rates`) |
| **rates.basic** (*1Mbps \| 2Mbps \| 5.5Mbps \| 6Mbps \| 9Mbps \| 11Mbps \| 12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps*; Default: ) |  |
| **rates.supported** (*1Mbps \| 2Mbps \| 5.5Mbps \| 6Mbps \| 9Mbps \| 11Mbps \| 12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps*; Default: ) |  |
| **rates.ht-basic-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7**) | [Modulation and Coding Schemes](http://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates) that every connecting client must support. Refer to 802.11n for MCS specification. |
| **rates.ht-supported-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7; mcs-8; mcs-9; mcs-10; mcs-11; mcs-12; mcs-13; mcs-14; mcs-15; mcs-16; mcs-17; mcs-18; mcs-19; mcs-20; mcs-21; mcs-22; mcs-23**) | [Modulation and Coding Schemes](http://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates) that this device advertises as supported. Refer to 802.11n for MCS specification. |
| **rates.vht-basic-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **none**) | <a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">Modulation and Coding Schemes</a> that every connecting client must support. Refer to 802.11ac for MCS specification. You can set MCS interval for each of Spatial Stream <br/><ul><li><em>none</em> - will not use selected Spatial Stream</li><li><em>MCS 0-7</em> - client must support MCS-0 to MCS-7</li><li><em>MCS 0-8</em> - client must support MCS-0 to MCS-8</li><li><em>MCS 0-9</em> - client must support MCS-0 to MCS-9</li></ul> |
| **rates.vht-supported-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **none**) | <a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">Modulation and Coding Schemes</a> that this device advertises as supported. Refer to 802.11ac for MCS specification. You can set MCS interval for each of Spatial Stream <br/><ul><li><em>none</em> - will not use selected Spatial Stream</li><li><em>MCS 0-7</em> - devices will advertise as supported MCS-0 to MCS-7</li><li><em>MCS 0-8</em> - devices will advertise as supported MCS-0 to MCS-8</li><li><em>MCS 0-9</em> - devices will advertise as supported MCS-0 to MCS-9</li></ul> |
| **rx-chains** (*list of integer [0..3]*; Default: **0**) | Which antennas to use for receiving. |
| **security** (*string*; Default: **none**) | Name of security configuration from `/caps-man/security` |
| **security.authentication-types** (*list of string*; Default: **none**) | Specify the type of Authentication from **wpa-psk**, **wpa2-psk**, **wpa-eap** or **wpa2-eap** |
| **security.disable-pmkid** (; Default: ) |  |
| **security.eap-methods** (*eap-tls \| passthrough*; Default: **none**) | <ul><li>eap-tls - Use built-in EAP TLS authentication.</li><li>passthrough - Access point will relay authentication process to the RADIUS server.</li></ul> |
| **security.eap-radius-accounting** (; Default: ) | specifies if RADIUS traffic accounting should be used if RADIUS authentication gets done for this client |
| **security.encryption** (*aes-ccm \| tkip*; Default: ) | Set type of unicast encryption algorithm used |
| **security.group-encryption** (*aes-ccm \| tkip*; Default: **aes-ccm**) | Access Point advertises one of these ciphers, multiple values can be selected. Access Point uses it to encrypt all broadcast and multicast frames. Client attempts connection only to Access Points that use one of the specified group ciphers.<ul><li>tkip - Temporal Key Integrity Protocol - encryption protocol, compatible with legacy WEP equipment, but enhanced to correct some of the WEP flaws.</li><li>aes-ccm - more secure WPA encryption protocol, based on the reliable AES (Advanced Encryption Standard). Networks free of WEP legacy should use only this cipher.</li></ul> |
| **security.group-key-update** (*time: 30s..1h*; Default: **5m**) | Controls how often Access Point updates the group key. This key is used to encrypt all broadcast and multicast frames. property only has effect for Access Points. |
| **security.passphrase** (*string*; Default: ) *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | WPA or WPA2 pre-shared key |
| **security.tls-certificate** (*none \| name*; Default: ) | Access Point always needs a certificate when **security.tls-mode** is set to value other than **no-certificates**. |
| **security.tls-mode** (*verify-certificate \| dont-verify-certificate \| no-certificates \| verify-certificate-with-crl*; Default: ) | This property has effect only when <strong>security.eap-methods</strong> contains <em>eap-tls</em>.<ul><li>verify-certificate - Require remote device to have valid certificate. Check that it is signed by known certificate authority. No additional identity verification is done. Certificate may include information about time period during which it is valid. If router has incorrect time and date, it may reject valid certificate because router's clock is outside that period. See also the <a href="/docs/authentication-authorization-accounting/certificates">Certificates</a> configuration.</li><li>dont-verify-certificate - Do not check certificate of the remote device. Access Point will not require client to provide certificate.</li><li>no-certificates - Do not use certificates. TLS session is established using 2048 bit anonymous Diffie-Hellman key exchange.</li><li>verify-certificate-with-crl - Same as verify-certificate but also checks if the certificate is valid by checking the Certificate Revocation List.</li></ul> |
| **ssid** (*string (0..32 chars)*; Default: ) | SSID (service set identifier) is a name broadcast in the beacons that identifies wireless network. |
| **tx-chains** (*list of integer [0..3]*; Default: **0**) | Which antennas to use for transmitting. |

## CAPsMAN datapath

Datapath settings control data forwarding related aspects. In CAPsMAN datapath settings are configured in the datapath profile menu `/caps-man/datapath` or directly in a configuration profile or interface menu as settings with the **datapath.** prefix.

There are 2 major forwarding modes:

- Local forwarding mode, where CAP is locally forwarding data to and from the wireless interface.
- Manager forwarding mode, where CAP sends to CAPsMAN all data received over wireless and only sends out the wireless data received from CAPsMAN. In this mode, even client-to-client forwarding is controlled and performed by CAPsMAN.

Forwarding mode is configured on a per-interface basis - so if one CAP provides 2 radio interfaces, one can be configured to operate in local forwarding mode and the other in manager forwarding mode. The same applies to Virtual-AP interfaces - each can have a different forwarding mode from the master interface or other Virtual-AP interfaces.

Most of the datapath settings are used only when in manager forwarding mode, because in local forwarding mode CAPsMAN does not have control over data forwarding.

There are the following datapath settings:

- bridge -- bridge interface to add the interface to, as a bridge port, when enabled.
- bridge-cost -- bridge port cost to use when adding as a bridge port.
- bridge-horizon -- bridge horizon to use when adding as a bridge port.
- client-to-client-forwarding -- controls if client-to-client forwarding between wireless clients connected to the interface should be allowed, in local forwarding mode this function is performed by CAP, otherwise it is performed by CAPsMAN.
- local-forwarding -- controls forwarding mode.
- openflow-switch -- OpenFlow switch to add the interface to, as a port when enabled.
- vlan-id -- VLAN ID to assign to the interface if vlan-mode enables use of VLAN tagging.
- vlan-mode -- VLAN tagging mode specifies if a VLAN tag should be assigned to the interface (causes all received data to get tagged with a VLAN tag and allows the interface to only send out data tagged with the given tag).

## CAPsMAN interface

CAPsMAN interfaces are managed in the `/caps-man/interface` menu:

```ros
[admin@CM] > /caps-man/interface/print 
Flags: M - master, D - dynamic, B - bound, X - disabled, I - inactive, R - running 
# NAME RADIO-MAC MASTER-INTERFACE 
0 M BR cap2 00:0C:42:1B:4E:F5 none 
1 B cap3 00:00:00:00:00:00 cap2
```

## CAPsMAN manager

| Property | Description |
| :-- | :-- |
| **enabled** (*yes \| no*; Default: **no**) | Disable or enable CAPsMAN functionality |
| **certificate** (*auto \| certificate name \| none*; Default: **none**) | Device certificate |
| **ca-certificate** (*auto \| certificate name \| none*; Default: **none**) | Device CA certificate |
| **require-peer-certificate** (*yes \| no*; Default: **no**) | Require all connecting CAPs to have a valid certificate |
| **package-path** (*string \|*; Default: ) | Folder location for the RouterOS packages. For example, use "/upgrade" to specify the upgrade folder from the files section. If an empty string is set, CAPsMAN can use built-in RouterOS packages, note that in this case only CAPs with the same architecture as CAPsMAN will be upgraded. |
| **upgrade-policy** (*none \| require-same-version \| suggest-same-version*; Default: **none**) | CAPsMAN can send NPK packages to CAP devices to upgrade them. This circumvents any upgrade channel preferences the CAP device might have and works by simple number comparison. If a newer version is installed on the CAPsMAN, it will send packages and upgrade the devices, no matter the channel. <br/><ul><li>none - do not perform upgrade</li><li>require-same-version - CAPsMAN suggests to upgrade the CAP RouterOS version and if it fails it will not provision the CAP. (Manual provision is still possible)</li><li>suggest-same-version - CAPsMAN suggests to upgrade the CAP RouterOS version and if it fails it will still be provisioned</li></ul> |

## CAPsMAN provisioning

CAPsMAN distinguishes between CAPs based on a common-name identifier. The identifier is generated based on the following rules:

- If CAP provides a certificate, the identifier is set to the Common Name field in the certificate.
- Otherwise, an identifier is based on Base-MAC provided by CAP in the form: '[XX:XX:XX:XX:XX:XX]'.

When the DTLS connection with CAP is successfully established (which means that the CAP identifier is known and valid), CAPsMAN makes sure there is no stale connection with CAP using the same identifier. Currently connected CAPs are listed in the `/caps-man/remote-cap` menu:

```ros
[admin@CM] /caps-man> remote-cap print 
# ADDRESS IDENT STATE RADIOS
0 00:0C:42:00:C0:32/27044 MT-000C4200C032 Run 1
```

CAPsMAN distinguishes between actual wireless interfaces (radios) based on their built-in MAC address (radio-mac). This implies that it is impossible to manage two radios with the same MAC address on one CAPsMAN. Radios currently managed by CAPsMAN (provided by connected CAPs) are listed in the `/caps-man/radio` menu:

```ros
[admin@CM] /caps-man> radio print 
Flags: L - local, P - provisioned 
# RADIO-MAC INTERFACE REMOTE-AP-IDENT 
0 P 00:03:7F:48:CC:07 cap1 MT-000C4200C032
```

When a CAP connects, CAPsMAN at first tries to bind each CAP radio to a CAPsMAN master interface based on radio-mac. If an appropriate interface is found, the radio gets set up using the master interface configuration and the configuration of slave interfaces that refer to a particular master interface. At this moment, the interfaces (both master and slaves) are considered bound to the radio and the radio is considered provisioned.

If no matching master interface for radio is found, CAPsMAN executes 'provisioning rules'. Provisioning rules are an ordered list of rules that contain settings that specify which radio to match and settings that specify what action to take if a radio matches.

Provisioning rules for matching radios are configured in the `/caps-man/provisioning` menu:

| Property | Description |
| :-- | :-- |
| **action** (*create-disabled \| create-enabled \| create-dynamic-enabled \| none*; Default: **none**) | Action to take if rule matches, specified by the following settings:<ul><li><strong>create-disabled</strong> - create disabled static interfaces for radio. I.e., the interfaces will be bound to the radio, but the radio will not be operational until the interface is manually enabled;</li><li><strong>create-enabled</strong> - create enabled static interfaces. I.e., the interfaces will be bound to the radio and the radio will be operational;</li><li><strong>create-dynamic-enabled</strong> - create enabled dynamic interfaces. I.e., the interfaces will be bound to the radio, and the radio will be operational;</li><li><strong>none</strong> - do nothing, leaves radio in the non-provisioned state;</li></ul> |
| **comment** (*string*; Default: ) | Short description of the Provisioning rule |
| **common-name-regexp** (*string*; Default: ) | Regular expression to match radios by common name. Each CAP's common name identifier can be found under `/caps-man/radio` as the value "REMOTE-CAP-NAME" |
| **hw-supported-modes** (*a\|a-turbo\|ac\|an\|b\|g\|g-turbo\|gn*; Default: ) | Match radios by supported wireless modes |
| **identity-regexp** (*string*; Default: ) | Regular expression to match radios by router identity |
| **ip-address-ranges** (*IpAddressRange[,IpAddressRanges] max 100x*; Default: **""**) | Match CAPs with IPs within the configured address range. |
| **master-configuration** (*string*; Default: ) | If **action** is set to create interfaces, then a new master interface with its configuration set to this configuration profile will be created |
| **name-format** (*cap \| identity \| prefix \| prefix-identity*; Default: **cap**) | Specifies the syntax of the CAP interface name creation<ul><li>cap - default name</li><li>identity - CAP board's system identity name</li><li>prefix - name from the name-prefix value</li><li>prefix-identity - name from the name-prefix value and the CAP board's system identity name</li></ul> |
| **name-prefix** (*string*; Default: ) | Name prefix which can be used in the name-format for creating the CAP interface names |
| **radio-mac** (*MAC address*; Default: **00:00:00:00:00:00**) | MAC address of the radio to be matched, empty MAC (00:00:00:00:00:00) means match all MAC addresses |
| **slave-configurations** (*string*; Default: ) | If **action** is set to create interfaces, then a new slave interface for each configuration profile in this list is created. |

:::warning
If no rule matches the radio, then the implicit default rule with action **create-enabled** and no configurations set is executed.
:::

To get the active provisioning matchers:

```ros
[admin@CM] /caps-man/provisioning> print 
Flags: X - disabled 
0 radio-mac=00:00:00:00:00:00 action=create-enabled master-configuration=main-cfg 
slave-configurations=virtual-ap-cfg name-prefix=""
```

For the user's convenience there are commands that allow the re-execution of the provisioning process for some radio or all radios provided by some AP:

```ros
[admin@CM] > /caps-man/radio/provision 0
```

and

```ros
[admin@CM] > /caps-man/remote-cap/provision 0
```

### CAPsMAN radio

[See `/caps-man/provisioning`](#capsman-provisioning)

### CAPsMAN rates

[See `/caps-man/configuration`](#capsman-configuration)

### CAPsMAN registration-table

The Registration table contains a list of clients that are connected to radios controlled by CAPsMAN and is available in the `/caps-man/registration-table` menu:

```ros
[admin@CM] /caps-man> registration-table print
# INTERFACE MAC-ADDRESS UPTIME RX-SIGNAL
0 cap1 00:03:7F:48:CC:0B 1h38m9s210ms -36
```

### CAPsMAN remote-cap

[See `/caps-man/provisioning`](#capsman-provisioning)

### CAPsMAN security

Assuming that the rest of the settings are already configured and only the "Security" part has been left.

**Radius authentication with one server**

1. Create a CAPsMAN security configuration.

2. Configure a Radius server client.

3. Assign the configuration to your master profile (or directly to CAP itself).

```ros
/caps-man/security/add authentication-types=wpa2-eap eap-methods=passthrough encryption=aes-ccm group-encryption=aes-ccm name=radius 
/radius/add address=x.x.x.x secret=SecretUserPass service=wireless 
/caps-man/configuration/set security=radius
```

**Radius authentication with different radius servers for each SSID**

1. Create CAPsMAN security configuration.

2. Configure AAA settings.

3. Configure Radius server clients.

4. Assign the configuration to your master profile (or directly to CAP itself).

```ros
/caps-man/security/add authentication-types=wpa2-eap eap-methods=passthrough encryption=aes-ccm group-encryption=aes-ccm name=radius 
/caps-man/aaa/set called-format=ssid 
/radius/add address=x.x.x.x secret=SecretUserPass service=wireless called-id=SSID1 
/radius/add address=y.y.y.y secret=SecretUserPass service=wireless called-id=SSID2 
/caps-man/configuration/set security=radius
```

Now everyone connecting to CAPs with ssid=**SSID1** will have their radius authentication requests sent to **x.x.x.x** and everyone connecting to CAPs with ssid=**SSID2** will have their radius authentication requests sent to **y.y.y.y**
