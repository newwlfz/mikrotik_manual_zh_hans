---
title: "CAPsMAN"
description: "本页介绍 RouterOS 中的 CAPsMAN（集中式接入点管理），涵盖无线控制器设置的配置，包括 AAA 认证、RADIUS 服务器集成、用于客户端管理的访问列表和安全配置文件。文中提供 MAC 地址格式、缓存间隔和 RADIUS 计费更新等详细参数，以及跨多个 SSID 进行 RADIUS 认证的示例配置。"
tags:
  - 'caps-man'
  - 'radius'
  - 'access-list'
source: https://manual.mikrotik.com/docs/7.25/wireless/abgn/capsman
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T10:51:50.529Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "memory"
---

:::info
这是旧版 CAPsMAN（`/caps-man`），供运行 `wireless` 软件包（`/interface/wireless`）的设备使用。对于运行 `wifi-qcom` 或 `wifi-qcom-ac` 软件包（`/interface/wifi` 菜单）的设备，请参阅 [WiFi CAPsMAN](/docs/wireless/abgn/capsman)。二者相互独立：WiFi CAP 只能加入 WiFi CAPsMAN，旧版 CAP 只能加入旧版 CAPsMAN。
:::

本节介绍 CAPsMAN 无线控制器的文档。可用于为受支持的 RouterOS 无线设备配置集中式接入点管理。

<DocCardList />

## CAPsMAN AAA

用于配置 CAPsMAN AAA 功能的设置位于 `/caps-man/aaa` 菜单中：

| Property | Description |
| :-- | :-- |
| **mac-format** (*string*; Default: **XX:XX:XX:XX:XX:XX**) | Controls how the MAC address of the client is encoded by Access Point in the User-Name attribute of the MAC authentication and MAC accounting RADIUS requests. |
| **mac-mode** (*as-username \| as-username-and-password*; Default: **as-username**) | By default, the Access Point uses an empty password, when sending Access-Request during MAC authentication. When this property is set to as-username-and-password, Access Point will use the same value for the User-Password attribute as for the User-Name attribute. |
| **mac-caching** (*disabled \| time-interval*; Default: **disabled**) | If this value is set to a time interval, the Access Point will cache RADIUS MAC authentication responses for a specified time, and will not contact the RADIUS server if a matching cache entry already exists. The value disabled will disable the cache. The Access Point will always contact the RADIUS server. |
| **interim-update** (*disabled \| time-interval*; Default: **disabled**) | When RADIUS accounting is used, the Access Point periodically sends accounting information updates to the RADIUS server. This property specifies the default update interval that can be overridden by the RADIUS server using the [Acct-Interim-Interval](#capsman-aaa) attribute. |
| **called-format** (*mac \| mac:ssid \| ssid*; Default: **mac:ssid**) | Format of how the "called-id" identifier will be passed to RADIUS. When configuring radius server clients, you can specify "called-id" in order to separate multiple entries. |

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

## CAPsMAN Access-list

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

## CAPsMAN configuration

配置模板允许将预定义的“顶层”主设置应用到正在配置的 CAP 无线设备上。

配置模板在 `/caps-man/configuration` 菜单中配置：

| Property | Description |
| :-- | :-- |
| **channel** (*list*; Default: ) | 从 Channel 名称（`/caps-man/channels`）中获取的用户自定义列表 |
| **channel.band** (*2ghz-b \| 2ghz-b/g \| 2ghz-b/g/n \| 2ghz-onlyg \| 2ghz-onlyn \| 5ghz-a \| 5ghz-a/n \| 5ghz-onlyn \| 5ghz-a/n/ac \| 5ghz-only-ac*; Default: ) | 定义所使用的信道集合。 |
| **channel.control-channel-width** (*40mhz-turbo \| 20mhz \| 10mhz \| 5mhz*; Default: ) | 定义所使用的信道宽度集合。 |
| **channel.extension-channel** (*Ce \| Ceee \| eC \| eCee \| eeCe \| eeeC \| xx \| xxxx \| disabled*; Default: ) | 扩展信道配置。（例如 Ce = 扩展信道位于控制信道之上，eC = 扩展信道位于控制信道之下） |
| **channel.frequency** (*integer [0..4294967295]*; Default: ) | AP 工作信道的频率值，单位为 MHz。如果留空，CAPsMAN 将自动确定占用最少的最佳频率。 |
| **channel.reselect-interval** (*time [00:00:00]; [00:00:00..00:00:00]*; Default: ) | 选择占用最少频率的时间间隔，可定义为随机间隔，例如 "30m..60m"。仅在 **channel.frequency** 留空时生效。 |
| **channel.save-selected** (*yes \| no*; Default: **no**) | 如果信道频率是自动选择的并且使用了 **channel.reselect-interval**，则保存最后选定的频率。 |
| **channel.secondary-frequency** (*integer [0..4294967295]*; Default: **auto**) | 指定用于 80+80MHz 配置的第二个频率。将其设置为 **Disabled** 可禁用 80+80MHz 能力。 |
| **channel.skip-dfs-channels** (*yes \| no*; Default: **no**) | 如果 **channel.frequency** 留空，选择时将跳过 DFS 信道 |
| **channel.tx-power** (*integer [-30..40]*; Default: ) | CAP 接口的发射功率（针对整个接口而非单条链），单位为 dBm。无法设置高于国家法规或接口所允许的值。默认使用国家或接口允许的最大值。 |
| **channel.width** (; Default: ) | 以 MHz 为单位设置信道宽度。 |
| **comment** (*string*; Default: ) | 配置模板的简短描述 |
| **country** (*name of the country \| no\_country\_set*; Default: **no\_country\_set**) | 限制可用的频段、频率以及每个频率的最大发射功率。同时指定 **scan-list** 的默认值。值 *no\_country\_set* 是符合 FCC 规范的信道集合。 |
| **datapath** (*list*; Default: ) | 从 Datapath 名称（`/caps-man/datapath`）中获取的用户自定义列表 |
| **datapath.bridge** (*list*; Default: ) | 将特定接口自动添加为端口的网桥。仅在未使用 local-forwarding 时需要。 |
| **datapath.bridge-cost** (*integer [1..*200000000*]*; Default: ) | 作为网桥端口添加时使用的网桥端口开销 |
| **datapath.bridge-horizon** (*integer [0..4294967295]*; Default: ) | 作为网桥端口添加时使用的网桥 horizon |
| **datapath.client-to-client-forwarding** (*yes \| no*; Default: **no**) | 控制是否允许连接到该接口的无线客户端之间进行客户端到客户端转发；在本地转发模式下该功能由 CAP 执行，否则由 CAPsMAN 执行 |
| **datapath.interface-list** (; Default: ) |  |
| **datapath.l2mtu** (; Default: ) | 设置二层 MTU 大小 |
| **datapath.local-forwarding** (*yes \| no*; Default: **no**) | 控制转发模式。如果禁用，所有二层和三层数据都将转发到 CAPsMAN，之后才进行进一步的转发决策。**注意**，如果禁用，请确保参与同一广播域的每个 CAP 接口 MAC 地址都是唯一的（包括本地 MAC，例如 Bridge-MAC）。 |
| **datapath.mtu** (; Default: ) | 设置 MTU 大小 |
| **datapath.openflow-switch** (; Default: ) | 要将接口添加到的 OpenFlow 交换机端口（启用时） |
| **datapath.vlan-id** (*integer [1..4095]*; Default: ) | 如果 vlan-mode 启用了 VLAN 标记，则分配给接口的 VLAN ID |
| **datapath.vlan-mode** (*use-service-tag \| use-tag*; Default: ) | 启用并指定要分配给接口的 VLAN 标记类型（使所有接收到的数据都打上 VLAN 标记，并允许接口仅发送带有指定标记的数据） |
| **disconnect-timeout** (; Default: ) |  |
| **distance** (; Default: ) |  |
| **frame-lifetime** (; Default: ) |  |
| **guard-interval** (*any \| long*; Default: **any**) | 是否允许使用短保护间隔（请参阅 802.11n MCS 规范，了解这可能对吞吐量产生的影响）。“any” 将根据数据速率使用短或长保护间隔，“long” 仅使用长保护间隔。 |
| **hide-ssid** (*yes \| no*; Default: ) | <ul><li><em>yes</em> - AP 不在 beacon 帧中包含 SSID，也不回复具有广播 SSID 的探测请求。</li><li><em>no</em> - AP 在 beacon 帧中包含 SSID，并回复具有广播 SSID 的探测请求。</li></ul>此属性仅在 AP 模式下生效。将其设置为 <em>yes</em> 可能会使该网络从某些客户端软件显示的无线网络列表中移除。更改此设置不会提高无线网络的安全性，因为 AP 发送的其他帧中仍包含 SSID。 |
| **hw-protection-mode** (; Default: ) |  |
| **hw-retries** (; Default: ) |  |
| **installation** (*any \| indoor \| outdoor*; Default: **any**) |  |
| **keepalive-frames** (*enabled \| disabled*; Default: **enabled**) |  |
| **load-balancing-group** (*string*; Default: ) | 将接口标记到负载均衡组。为了让客户端连接到该组中的接口，该接口已连接的客户端数量应与其他所有组内接口相同或更少。在 CAP 覆盖范围大多重叠的场景中很有用。 |
| **max-sta-count** (*integer [1..2007]*; Default: ) | 最大关联客户端数。 |
| **mode** (; Default: **ap**) | 设置运行模式。目前仅支持 ap。 |
| **multicast-helper** (*default \| disabled \| full*; Default: **default**) | 当设置为 full 时，组播数据包将以单播目标 MAC 地址发送，从而解决无线链路上的组播问题。此选项应仅在接入点上启用，客户端应配置为 <strong>station-bridge</strong> 模式。<ul><li>disabled - 禁用该辅助功能，并使用组播目标 MAC 地址发送组播数据包</li><li>full - 在发送前将所有组播数据包 MAC 地址更改为单播 MAC 地址</li><li>default - 默认选项，当前设置为 <em>disabled</em>。该值可能会在将来的版本中更改。</li></ul> |
| **name** (*string*; Default: ) | 配置模板的描述性名称 |
| **rates** (; Default: ) | 从 Rates 名称（`/caps-man/rates`）中获取的用户自定义列表 |
| **rates.basic** (*1Mbps \| 2Mbps \| 5.5Mbps \| 6Mbps \| 9Mbps \| 11Mbps \| 12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps*; Default: ) |  |
| **rates.supported** (*1Mbps \| 2Mbps \| 5.5Mbps \| 6Mbps \| 9Mbps \| 11Mbps \| 12Mbps \| 18Mbps \| 24Mbps \| 36Mbps \| 48Mbps \| 54Mbps*; Default: ) |  |
| **rates.ht-basic-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7**) | 每个连接的客户端都必须支持的[调制与编码策略](http://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates)。MCS 规范请参阅 802.11n。 |
| **rates.ht-supported-mcs** (*list of (mcs-0 \| mcs-1 \| mcs-2 \| mcs-3 \| mcs-4 \| mcs-5 \| mcs-6 \| mcs-7 \| mcs-8 \| mcs-9 \| mcs-10 \| mcs-11 \| mcs-12 \| mcs-13 \| mcs-14 \| mcs-15 \| mcs-16 \| mcs-17 \| mcs-18 \| mcs-19 \| mcs-20 \| mcs-21 \| mcs-22 \| mcs-23)*; Default: **mcs-0; mcs-1; mcs-2; mcs-3; mcs-4; mcs-5; mcs-6; mcs-7; mcs-8; mcs-9; mcs-10; mcs-11; mcs-12; mcs-13; mcs-14; mcs-15; mcs-16; mcs-17; mcs-18; mcs-19; mcs-20; mcs-21; mcs-22; mcs-23**) | 该设备声明支持的[调制与编码策略](http://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates)。MCS 规范请参阅 802.11n。 |
| **rates.vht-basic-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **none**) | 每个连接的客户端都必须支持的<a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">调制与编码策略</a>。MCS 规范请参阅 802.11ac。可以为每个空间流设置 MCS 区间 <br/><ul><li><em>none</em> - 不使用所选空间流</li><li><em>MCS 0-7</em> - 客户端必须支持 MCS-0 至 MCS-7</li><li><em>MCS 0-8</em> - 客户端必须支持 MCS-0 至 MCS-8</li><li><em>MCS 0-9</em> - 客户端必须支持 MCS-0 至 MCS-9</li></ul> |
| **rates.vht-supported-mcs** (*none \| MCS 0-7 \| MCS 0-8 \| MCS 0-9*; Default: **none**) | 该设备声明支持的<a href="https://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed" target="_blank" rel="noopener noreferrer">调制与编码策略</a>。MCS 规范请参阅 802.11ac。可以为每个空间流设置 MCS 区间 <br/><ul><li><em>none</em> - 不使用所选空间流</li><li><em>MCS 0-7</em> - 设备将声明支持 MCS-0 至 MCS-7</li><li><em>MCS 0-8</em> - 设备将声明支持 MCS-0 至 MCS-8</li><li><em>MCS 0-9</em> - 设备将声明支持 MCS-0 至 MCS-9</li></ul> |
| **rx-chains** (*list of integer [0..3]*; Default: **0**) | 用于接收的天线。 |
| **security** (*string*; Default: **none**) | 来自 `/caps-man/security` 的安全配置名称 |
| **security.authentication-types** (*list of string*; Default: **none**) | 从 **wpa-psk**、**wpa2-psk**、**wpa-eap** 或 **wpa2-eap** 中指定认证类型 |
| **security.disable-pmkid** (; Default: ) |  |
| **security.eap-methods** (*eap-tls \| passthrough*; Default: **none**) | <ul><li>eap-tls - 使用内置的 EAP TLS 认证。</li><li>passthrough - 接入点会将认证过程转发到 RADIUS 服务器。</li></ul> |
| **security.eap-radius-accounting** (; Default: ) | 指定当为该客户端执行 RADIUS 认证时是否应使用 RADIUS 流量计费 |
| **security.encryption** (*aes-ccm \| tkip*; Default: ) | 设置所使用的单播加密算法类型 |
| **security.group-encryption** (*aes-ccm \| tkip*; Default: **aes-ccm**) | 接入点会通告这些密码算法之一，可以选择多个值。接入点使用它来加密所有广播和组播帧。客户端只会尝试连接到使用指定组密码算法之一的接入点。<ul><li>tkip - Temporal Key Integrity Protocol - 加密协议，与旧版 WEP 设备兼容，但经过增强以修正 WEP 的一些缺陷。</li><li>aes-ccm - 更安全的 WPA 加密协议，基于可靠的 AES（高级加密标准）。不涉及 WEP 遗留问题的网络应仅使用此密码算法。</li></ul> |
| **security.group-key-update** (*time: 30s..1h*; Default: **5m**) | 控制接入点更新组密钥的频率。该密钥用于加密所有广播和组播帧。此属性仅对接入点有效。 |
| **security.passphrase** (*string*; Default: ) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | WPA 或 WPA2 预共享密钥 |
| **security.tls-certificate** (*none \| name*; Default: ) | 当 **security.tls-mode** 设置为 **no-certificates** 以外的值时，接入点始终需要证书。 |
| **security.tls-mode** (*verify-certificate \| dont-verify-certificate \| no-certificates \| verify-certificate-with-crl*; Default: ) | 此属性仅在 <strong>security.eap-methods</strong> 包含 <em>eap-tls</em> 时生效。<ul><li>verify-certificate - 要求远程设备具有有效证书。检查该证书是否由已知证书颁发机构签名。不进行额外的身份验证。证书可能包含其有效期信息。如果路由器的时间与日期不正确，可能会拒绝有效证书，因为路由器的时钟不在该有效期内。另请参阅 <a href="/docs/authentication-authorization-accounting/certificates">Certificates</a> 配置。</li><li>dont-verify-certificate - 不检查远程设备的证书。接入点不会要求客户端提供证书。</li><li>no-certificates - 不使用证书。TLS 会话使用 2048 位匿名 Diffie-Hellman 密钥交换建立。</li><li>verify-certificate-with-crl - 与 verify-certificate 相同，但还会通过检查证书吊销列表来验证证书是否有效。</li></ul> |
| **ssid** (*string (0..32 chars)*; Default: ) | SSID（服务集标识符）是在 beacon 中广播的名称，用于标识无线网络。 |
| **tx-chains** (*list of integer [0..3]*; Default: **0**) | 用于发送的天线。 |

## CAPsMAN datapath

Datapath 设置控制与数据转发相关的方面。在 CAPsMAN 中，datapath 设置在 datapath 模板菜单 `/caps-man/datapath` 中配置，或直接在配置模板或接口菜单中作为带有 **datapath.** 前缀的设置进行配置。

主要的转发模式有 2 种：

- 本地转发模式：CAP 在本地转发往来于无线接口的数据。
- 管理器转发模式：CAP 将通过无线接收的所有数据发送给 CAPsMAN，并且只发送从 CAPsMAN 收到的无线数据。在此模式下，即使是客户端到客户端之间的转发，也由 CAPsMAN 控制和执行。

转发模式按接口分别配置，因此如果一个 CAP 提供 2 个射频接口，可以将其中一个配置为以本地转发模式运行，另一个配置为管理器转发模式。Virtual-AP 接口也同样如此，每个接口的转发模式都可以与主接口或其他 Virtual-AP 接口不同。

大多数 datapath 设置仅在管理器转发模式下使用，因为在本地转发模式下，CAPsMAN 无法控制数据转发。

数据路径设置如下：

- bridge -- 启用时，将接口作为网桥端口添加到其中的网桥接口。
- bridge-cost -- 作为网桥端口添加时使用的网桥端口开销。
- bridge-horizon -- 作为网桥端口添加时使用的网桥水平值。
- client-to-client-forwarding -- 控制是否允许连接到该接口的无线客户端之间进行客户端到客户端转发；在本地转发模式下，此功能由 CAP 执行，否则由 CAPsMAN 执行。
- local-forwarding -- 控制转发模式。
- openflow-switch -- 启用时，将接口作为端口添加到其中的 OpenFlow 交换机。
- vlan-id -- 如果 vlan-mode 启用 VLAN 标记，则要分配给接口的 VLAN ID。
- vlan-mode -- VLAN 标记模式指定是否应为接口分配 VLAN 标记（使所有接收到的数据打上 VLAN 标记，并允许接口仅发送带有给定标记的数据）。

## CAPsMAN interface

CAPsMAN 接口在 `/caps-man/interface` 菜单中管理：

```ros
[admin@CM] > /caps-man/interface/print 
Flags: M - master, D - dynamic, B - bound, X - disabled, I - inactive, R - running 
# NAME RADIO-MAC MASTER-INTERFACE 
0 M BR cap2 00:0C:42:1B:4E:F5 none 
1 B cap3 00:00:00:00:00:00 cap2
```

## CAPsMAN manager

| 属性 | 描述 |
| :-- | :-- |
| **enabled**（*yes \| no*；默认：**no**） | 禁用或启用 CAPsMAN 功能 |
| **certificate**（*auto \| certificate name \| none*；默认：**none**） | 设备证书 |
| **ca-certificate**（*auto \| certificate name \| none*；默认：**none**） | 设备 CA 证书 |
| **require-peer-certificate**（*yes \| no*；默认：**no**） | 要求所有连接的 CAP 都具有有效证书 |
| **package-path**（*string \|*；默认：） | RouterOS 软件包的文件夹位置。例如，使用“/upgrade”指定文件部分中的 upgrade 文件夹。如果设置为空字符串，CAPsMAN 可以使用内置的 RouterOS 软件包；请注意，在这种情况下，只有与 CAPsMAN 架构相同的 CAP 才会被升级。 |
| **upgrade-policy**（*none \| require-same-version \| suggest-same-version*；默认：**none**） | CAPsMAN 可以向 CAP 设备发送 NPK 软件包以升级这些设备。这会绕过 CAP 设备可能具有的任何升级通道偏好，并通过简单的版本号比较来工作。如果 CAPsMAN 上安装了较新版本，无论通道如何，它都会发送软件包并升级设备。 <br/><ul><li>none - 不执行升级</li><li>require-same-version - CAPsMAN 建议升级 CAP 的 RouterOS 版本，如果失败，则不会对该 CAP 进行配置。（仍可手动配置）</li><li>suggest-same-version - CAPsMAN 建议升级 CAP 的 RouterOS 版本，如果失败，仍会对其进行配置</li></ul> |

## CAPsMAN provisioning

CAPsMAN 根据 common-name 标识符区分 CAP。该标识符按以下规则生成：

- 如果 CAP 提供证书，则将标识符设置为证书中的 Common Name 字段。
- 否则，标识符基于 CAP 提供的 Base-MAC，形式为：“[XX:XX:XX:XX:XX:XX]”。

当与 CAP 的 DTLS 连接成功建立（这意味着 CAP 标识符已知且有效）时，CAPsMAN 确保不存在使用相同标识符的残留 CAP 连接。当前已连接的 CAP 列在 `/caps-man/remote-cap` 菜单中：

```ros
[admin@CM] /caps-man> remote-cap print 
# ADDRESS IDENT STATE RADIOS
0 00:0C:42:00:C0:32/27044 MT-000C4200C032 Run 1
```

CAPsMAN 根据内置 MAC 地址（radio-mac）区分实际无线接口（radio）。这意味着无法在同一个 CAPsMAN 上管理两个具有相同 MAC 地址的无线接口。当前由 CAPsMAN 管理的无线接口（由已连接的 CAP 提供）列在 `/caps-man/radio` 菜单中：

```ros
[admin@CM] /caps-man> radio print 
Flags: L - local, P - provisioned 
# RADIO-MAC INTERFACE REMOTE-AP-IDENT 
0 P 00:03:7F:48:CC:07 cap1 MT-000C4200C032
```

当 CAP 连接时，CAPsMAN 首先尝试根据 radio-mac 将每个 CAP 的无线接口绑定到 CAPsMAN 主接口。如果找到合适的接口，则依据主接口的配置以及引用该特定主接口的从接口的配置来设置该无线接口。此时，这些接口（主接口和从接口）被视为已绑定到该无线接口，并且该无线接口被视为已完成配置。

如果未找到与 radio 匹配的主接口（master interface），CAPsMAN 将执行“provisioning rules”。Provisioning rules 是一个有序的规则列表，其中包含用于指定匹配哪个 radio 的设置，以及指定 radio 匹配后执行何种操作的设置。

匹配 radio 的 provisioning 规则在 `/caps-man/provisioning` 菜单中配置：

| 属性 | 说明 |
| :-- | :-- |
| **action** (*create-disabled \| create-enabled \| create-dynamic-enabled \| none*；默认值：**none**) | 规则匹配时执行的操作，由以下设置指定：<ul><li><strong>create-disabled</strong> - 为 radio 创建禁用的静态接口。即接口将绑定到 radio，但在手动启用接口之前 radio 不会工作；</li><li><strong>create-enabled</strong> - 创建已启用的静态接口。即接口将绑定到 radio，并且 radio 将正常工作；</li><li><strong>create-dynamic-enabled</strong> - 创建已启用的动态接口。即接口将绑定到 radio，并且 radio 将正常工作；</li><li><strong>none</strong> - 不执行任何操作，使 radio 保持未 provisioning 状态；</li></ul> |
| **comment** (*string*；默认值：) | Provisioning 规则的简短说明 |
| **common-name-regexp** (*string*；默认值：) | 用于按通用名称匹配 radio 的正则表达式。每个 CAP 的通用名称标识符可在 `/caps-man/radio` 下作为 "REMOTE-CAP-NAME" 值找到 |
| **hw-supported-modes** (*a\|a-turbo\|ac\|an\|b\|g\|g-turbo\|gn*；默认值：) | 按支持的无线模式匹配 radio |
| **identity-regexp** (*string*；默认值：) | 用于按路由器 identity 匹配 radio 的正则表达式 |
| **ip-address-ranges** (*IpAddressRange[,IpAddressRanges] max 100x*；默认值：**""**) | 匹配 IP 位于所配置地址范围内的 CAP。 |
| **master-configuration** (*string*；默认值：) | 如果 **action** 设置为创建接口，则将创建新的 master 接口，其配置设置为此配置模板 |
| **name-format** (*cap \| identity \| prefix \| prefix-identity*；默认值：**cap**) | 指定 CAP 接口名称创建的语法<ul><li>cap - 默认名称</li><li>identity - CAP 板的系统 identity 名称</li><li>prefix - 来自 name-prefix 值的名称</li><li>prefix-identity - 由 name-prefix 值和 CAP 板的系统 identity 名称组成的名称</li></ul> |
| **name-prefix** (*string*；默认值：) | 可在 name-format 中用于创建 CAP 接口名称的名称前缀 |
| **radio-mac** (*MAC address*；默认值：**00:00:00:00:00:00**) | 要匹配的 radio 的 MAC 地址，空 MAC（00:00:00:00:00:00）表示匹配所有 MAC 地址 |
| **slave-configurations** (*string*；默认值：) | 如果 **action** 设置为创建接口，则为该列表中的每个配置模板创建一个新的 slave 接口。 |

:::warning
如果没有规则匹配 radio，则执行带有 **create-enabled** 操作且未设置任何配置的隐式默认规则。
:::

要获取活动的配置匹配器：

```ros
[admin@CM] /caps-man/provisioning> print 
Flags: X - disabled 
0 radio-mac=00:00:00:00:00:00 action=create-enabled master-configuration=main-cfg 
slave-configurations=virtual-ap-cfg name-prefix=""
```

为方便用户，提供了一些命令，可用于对某个 AP 提供的部分或全部无线接口重新执行 provisioning 流程：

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

Registration table 包含已连接到由 CAPsMAN 控制的无线接口的客户端列表，可在 `/caps-man/registration-table` 菜单中查看：

```ros
[admin@CM] /caps-man> registration-table print
# INTERFACE MAC-ADDRESS UPTIME RX-SIGNAL
0 cap1 00:03:7F:48:CC:0B 1h38m9s210ms -36
```

### CAPsMAN remote-cap

[See `/caps-man/provisioning`](#capsman-provisioning)

### CAPsMAN security

假设其余设置均已配置完成，仅剩“Security”部分尚未设置。

**使用单台服务器的 RADIUS 认证**

1. 创建 CAPsMAN 安全配置。

2. 配置 RADIUS 服务器客户端。

3. 将该配置分配到主配置文件（或直接分配到 CAP 本身）。

```ros
/caps-man/security/add authentication-types=wpa2-eap eap-methods=passthrough encryption=aes-ccm group-encryption=aes-ccm name=radius 
/radius/add address=x.x.x.x secret=SecretUserPass service=wireless 
/caps-man/configuration/set security=radius
```

**为每个 SSID 使用不同 RADIUS 服务器的 RADIUS 认证**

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
