---
sidebar_key: "cli-reference/interface/wireless/interworking-profiles"
sidebar_position: 8
title: "interworking-profiles"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/interworking-profiles
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wireless/interworking-profiles 
**软件包：** wireless-rep
**类型：** Directory

接入点所通告的 IEEE 802.11u 互通（interworking）和 Hotspot 2.0 信息。请参阅[互通配置文件](/docs/cli-reference/interface/wireless/interworking-profiles)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">Interworking 配置文件名称。</ArgTableRow>
<ArgTableRow arg="network-type" typ="enum (private | private-with-guest | public-chargeable | public-free | personal-device | emergency-only | test | wildcard) { private:0, private-with-guest:1, public-chargeable:2, public-free:3, personal-device:4, emergency-only:5, test:14, wildcard:15 }">
有关网络接入类型的信息。客户端发送探测请求帧，并将 network-type 设置为感兴趣的值。它只会收到具有相同值的接入点的回复（`wildcard` 情况除外）。
- `emergency-only` - 专用于且仅限于访问紧急服务的网络。
- `personal-device` - 个人设备网络。此类网络的示例是连接到打印机的摄像头，从而形成用于打印图片的网络。
- `private` - 面向拥有用户账户的用户的网络。通常用于企业中的员工，而非访客。
- `private-with-guest` - 与 private 相同，但可使用访客账户。
- `public-chargeable` - 向任何愿意付费的人开放的网络。例如，订阅 Hotspot 2.0 服务或酒店内的客房互联网接入。
- `public-free` - 免费向任何人开放的网络。例如，城市中的市政网络或机场 Hotspot。
- `test` - 用于测试和实验用途的网络。不用于生产环境。
- `wildcard`（默认）- 用于无线客户端。发送 network-type 值为 wildcard 的探测请求会使所有 Interworking 接入点作出响应，无论其实际的 network-type 设置如何。
</ArgTableRow>
<ArgTableRow arg="internet" typ="bool">通过此连接是否可访问互联网。此信息包含在 Interworking 元素中。默认：`yes`。</ArgTableRow>
<ArgTableRow arg="asra" typ="bool">访问所需的额外步骤。如果用户需要采取额外步骤才能访问互联网，例如通过 walled garden，请设置为 `yes`。默认：`no`。</ArgTableRow>
<ArgTableRow arg="esr" typ="bool">紧急服务可达 (ESR)。设置为 `yes` 以表示紧急服务可通过该接入点访问。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="uesa" typ="bool">
未认证紧急服务可访问 (UESA)。
- `no`（默认）- 表示无法通过此接入点访问任何未认证紧急服务；
- `yes` - 表示可通过此接入点访问更高层的未认证紧急服务。
</ArgTableRow>
<ArgTableRow arg="venue" typ="enum (unspecified | disabled) { unspecified:0, disabled:0xffffffff }"></ArgTableRow>
<ArgTableRow arg="hessid" typ="macAddr">同质扩展服务集标识符 (HESSID)。提供对相同外部网络访问的设备属于同一个同质扩展服务集。该服务集可通过 HESSID 标识，该服务集中所有接入点上的 HESSID 相同。HESSID 的 6 字节值表示为 MAC 地址。它应全局唯一，因此建议使用该服务集中某个接入点的 MAC 地址之一。默认值：`00:00:00:00:00:00`。</ArgTableRow>
<ArgTableRow arg="hotspot20" typ="bool">表示接入点的 Hotspot 2.0 能力。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="hotspot20-dgaf" typ="bool">
下游组寻址转发（DGAF）。设置 DGAF 位的值，以指示发往客户端的组播帧和广播帧是禁用还是启用。要禁用组播帧和广播帧，请设置 `multicast-helper=full`。
- `yes`（默认）- 启用发往客户端的组播帧和广播帧；
- `no` - 禁用发往客户端的组播帧和广播帧。
</ArgTableRow>
<ArgTableRow arg="roaming-ois" typ="multi { array-id, roaming-oi: string
 }"></ArgTableRow>
<ArgTableRow arg="venue-names" typ="object { venue-name: composite { venue-name-name: string
, venue-name-lang: string
 }
 }">场所名称可用于提供有关场所的附加信息，帮助客户端选择合适的接入点。venue-names 参数由零个或多个二元组组成，每个二元组包含场所名称和语言代码：`venue-names=CoffeeShop:eng,TiendaDeCafe:es`。Language Code 字段的值为从 ISO-639 中选择的两位或三位字符语言代码。</ArgTableRow>
<ArgTableRow arg="authentication-types" typ="object { authentication-type: composite { authentication-type-indicator: enum (terms-and-conditions | online-enrollment | https-redirection | dns-redirection) { terms-and-conditions:0, online-enrollment:1, https-redirection:2, dns-redirection:3 }
, authentication-type-url: string
 }
 }">仅当 asra 设置为 `yes` 时，该属性才生效。`url` 的值是可选的；如果选择了 `dns-redirection` 或 `online-enrollment`，则无需设置。要将 `url` 的值设为空字符串，请使用双引号。例如：`authentication-types=online-enrollment:""`。</ArgTableRow>
<ArgTableRow arg="ipv4-availability" typ="enum (not-available | public | port-restricted | single-nated | double-nated | port-restricted-single-nated | port-restricted-double-nated | unknown) { not-available:0, public:1, port-restricted:2, single-nated:3, double-nated:4, port-restricted-single-nated:5, port-restricted-double-nated:6, unknown:7 }">
有关可用的 IPv4 地址及访问方式的信息。
- `not-available`（默认）- 地址类型不可用；
- `public` - 有可用的公共 IPv4 地址；
- `port-restricted` - 有可用的端口受限 IPv4 地址；
- `single-nated` - 有可用的单重 NAT 私有 IPv4 地址；
- `double-nated` - 有可用的双重 NAT 私有 IPv4 地址；
- `port-restricted-single-nated` - 有可用的端口受限 IPv4 地址和单重 NAT IPv4 地址；
- `port-restricted-double-nated` - 有可用的端口受限 IPv4 地址和双重 NAT IPv4 地址；
- `unknown` - 地址类型的可用性未知。
</ArgTableRow>
<ArgTableRow arg="ipv6-availability" typ="enum (not-available | available | unknown) { not-available:0, available:1, unknown:2 }">
有关可用的 IPv6 地址和访问方式的信息。
- `not-available`（默认）- 地址类型不可用；
- `available` - 地址类型可用；
- `unknown` - 地址类型的可用性未知。
</ArgTableRow>
<ArgTableRow arg="realms" typ="object { realm: composite { realm-name: string
, realm-authentication: enum (not-specified | eap-sim | eap-tls | eap-aka)
 }
 }">有关受支持的 realm 及对应 EAP 方法的信息。`realms=example.com:eap-tls,foo.ba:not-specified`。</ArgTableRow>
<ArgTableRow arg="realms-raw" typ="multi { array-id, realm-raw: string
 }">手动设置 NAI Realm ANQP-element。默认：`""`。</ArgTableRow>
<ArgTableRow arg="3gpp-raw" typ="string">蜂窝网络通告信息——国家和网络代码。这有助于 Hotspot 2.0 客户端选择接入点以访问 3GPP 网络。该字段的格式请参阅 3GPP TS 24.302（附录 H）。查询时会发送该值作为 ANQP 响应。默认：`""`。</ArgTableRow>
<ArgTableRow arg="3gpp-info" typ="object { 3gpp: composite { 3gpp-mcc: string
, 3gpp-mnc: string
 }
 }">蜂窝网络通告信息——国家代码和网络代码。该信息帮助 Hotspot 2.0 客户端选择接入点以接入 3GPP 网络。格式为“mcc/mnc”。用法与“3gpp-raw”相同，但不使用十六进制。可以定义多个 mcc/mnc 对，用逗号分隔。</ArgTableRow>
<ArgTableRow arg="domain-names" typ="multi { array-id, domain-name: string
 }">零个或多个完全限定域名（FQDN），用于指明运营 Hotspot 的实体。连接到接入点的站点可以请求此 ANQP 属性，并检查其拥有凭据的任一域名是否存在后缀匹配。默认值：`""`。</ArgTableRow>
<ArgTableRow arg="operator-names" typ="object { operator-name: composite { operator-name-name: string
, operator-name-lang: string
 }
 }">设置运营商名称。每个运营商名称条目都必须指定语言。`operator-names` 参数由零个或多个包含运营商名称和语言代码的数对组成：`operator-names=BestOperator:eng,MejorOperador:es`。语言代码字段的值为从 ISO-639 中选择的两字符或三字符语言代码。</ArgTableRow>
<ArgTableRow arg="wan-status" typ="enum (reserved | up | down | test) { reserved:0, up:1, down:2, test:3 }">有关接入点 WAN 连接状态的信息。值 `reserved` 表示不通告状态。默认值：`reserved`。</ArgTableRow>
<ArgTableRow arg="wan-symmetric" typ="bool">WAN 链路是否对称（上传和下载速度相同）。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="wan-at-capacity" typ="bool">Access Point 或网络是否已达到最大容量。设置为 `yes` 时，不允许其他移动设备关联到该 AP。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="wan-downlink" typ="num">WAN 连接的下行速度，单位为 kbps。如果下行速度未知，请设置为 0。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="wan-uplink" typ="num">WAN 连接的上行速度，单位为 kbps。如果上行速度未知，请设置为 0。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="wan-downlink-load" typ="num">
WAN 连接的下行负载，在 `wan-measurement-duration` 时间内测得。取值范围为 0 到 255。
- `0`（默认）- 未知；。
- `255` - 100%。
</ArgTableRow>
<ArgTableRow arg="wan-uplink-load" typ="num">
WAN 连接的上行负载，在 wan-measurement-duration 时间内测得。取值范围为 0 到 255。
- `0`（默认）- 未知；。
- `255` - 100%。
</ArgTableRow>
<ArgTableRow arg="wan-measurement-duration" typ="num">
测量 wan-downlink-load 和 `wan-uplink-load` 所持续的时长。取值为 0 到 65535 的数字，表示十分之一秒。
- `0`（默认）- 不测量；。
- `10` - 1 秒；。
- `65535` - 1 小时 49 分钟或更长。
</ArgTableRow>
<ArgTableRow arg="connection-capabilities" typ="object { connection-cap: composite { protocol: num
, connection-cap2: composite { port: num
, status: enum (closed | open | unknown) { closed:0, open:1, unknown:2 }
 }
 }
 }">
该选项用于提供允许的 IP 协议和端口信息。这些信息可在 ANQP 响应中提供。第一个数字表示 IP 协议号，第二个数字表示端口号。示例：`connection-capabilities=6:80:open,17:5060:closed`。在接入点上设置该值时，会告知正在连接该接入点的无线客户端：允许 HTTP（6 - TCP，80 - HTTP），不允许 VoIP（17 - UDP；5060 - VoIP）。该属性不会限制或允许使用这些协议和端口，只是向正在连接接入点的站点设备提供信息。
- `closed` - 协议和端口组合不被允许时设置；。
- `open` - 协议和端口组合被允许时设置；。
- `unknown` - 协议和端口组合为允许或不允许时设置。
</ArgTableRow>
<ArgTableRow arg="operational-classes" typ="multi { array-id, operational-class: num
 }">同一 ESS 的其他可用频段信息。默认值：`""`。</ArgTableRow>
</ArgTable>
