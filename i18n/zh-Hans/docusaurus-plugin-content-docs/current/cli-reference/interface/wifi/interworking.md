---
sidebar_key: "cli-reference/interface/wifi/interworking"
sidebar_position: 13
title: "interworking"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/interworking
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/interworking 
**类型：** Directory

Interworking 配置文件：AP 通告的 IEEE 802.11u Interworking 和 Hotspot 2.0（Release 1）信息。Beacon 帧和 Probe Response 帧携带 Interworking 元素（`network-type`、`internet`、`esr`、`uesa`、`venue`、`hessid`）、Roaming Consortium 元素以及 Hotspot 2.0 Indication。其余参数为 ANQP 元素，客户端会在关联前查询这些元素。在接口或配置配置文件上使用 `interworking=` 分配配置文件，或将参数以内联方式设置为 `interworking.<parameter>`。请参阅 [Interworking for WiFi6](/docs/wireless/wifi/interworking-for-wifi6)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该配置文件已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="network-type" typ="enum (private | private-with-guest | public-chargeable | public-free | personal-device | emergency-only | test | wildcard) { private:0, private-with-guest:1, public-chargeable:2, public-free:3, personal-device:4, emergency-only:5, test:14, wildcard:15 }" unset="1">
AP 在 Interworking 元素中通告的接入网络类型。客户端发送携带所需类型的探测请求，并且只接收来自该类型 AP 的响应，除非请求 `wildcard`。
- `private` - 面向拥有账户的用户的网络，例如公司员工。
- `private-with-guest` - 同上，但包含访客账户。
- `public-chargeable` - 对任何付费者开放，例如 Hotspot 2.0 订阅或酒店互联网接入。
- `public-free` - 对任何人免费开放，例如城市或机场热点。
- `personal-device` - 个人设备网络，例如连接到打印机的摄像头。
- `emergency-only` - 仅限于紧急服务。
- `test` - 用于测试和实验，不用于生产环境。
- `wildcard`（默认）- 对于客户端：使用 `wildcard` 的探测请求会收到所有支持 Interworking 的 AP 的响应。
</ArgTableRow>
<ArgTableRow arg="internet" typ="bool" unset="1">是否可通过 AP 访问互联网。该信息由 Interworking 元素携带。默认：是。</ArgTableRow>
<ArgTableRow arg="esr" typ="bool" unset="1">紧急服务可达（ESR）：是否可通过 AP 到达紧急服务。`esr=yes` 会在 Interworking 元素中设置 ESR 位。默认：否。</ArgTableRow>
<ArgTableRow arg="uesa" typ="bool" unset="1">
未认证紧急服务可访问（UESA）。
- `yes` - 高层未认证紧急服务可通过 AP 到达。
- `no`（默认）- 无法通过 AP 到达任何未认证紧急服务。
</ArgTableRow>
<ArgTableRow arg="venue" typ="enum (unspecified | disabled) { unspecified:0, disabled:0xffffffff }" unset="1">AP 的场所（Venue），以 Interworking 元素中的组和类型表示，例如 `business-bank`、`mercantile-shopping-mall` 或 `educational-university-or-college`（组 3，类型 3）。默认：未指定。</ArgTableRow>
<ArgTableRow arg="hessid" typ="macAddr" unset="1">同构扩展服务集标识符（HESSID），以 MAC 地址表示。所有提供相同外部网络访问的 AP 共享该值。它应全局唯一，因此可使用其中一个 AP 的 MAC 地址。设置后，Interworking 元素会携带该值。</ArgTableRow>
<ArgTableRow arg="hotspot20" typ="bool" unset="1">AP 是否通告 Hotspot 2.0 能力。`no` 会从信标中移除 Hotspot 2.0 Indication 元素。默认：yes。</ArgTableRow>
<ArgTableRow arg="hotspot20-dgaf" typ="bool" unset="1">
下游组寻址转发（DGAF）。
- `yes`（默认）- AP 通告已启用向客户端转发组播和广播帧。
- `no` - AP 通告已禁用向客户端转发组播和广播帧。Hotspot 2.0 Indication 显示“DGAF Disabled: 1”。
</ArgTableRow>
<ArgTableRow arg="roaming-ois" typ="multi { array-id, roaming-oi: string
 }" unset="1">可通过 AP 访问其网络的订阅服务提供商的组织标识符（OI），以逗号分隔的十六进制字符串表示，例如 `roaming-ois=f4f5e8f5f4,baa2D00100,baa2d00000`。OI 通常为 24 位 OUI 或公司标识符，有时更长（OUI-36）。信标在 Roaming Consortium 元素中携带这些标识符。</ArgTableRow>
<ArgTableRow arg="venue-names" typ="object { venue-name: composite { venue-name-name: string
, venue-name-lang: string
 }
 }" unset="1">场所名称，带有两字母或三字母 ISO-639 语言代码，以 `name:lang` 对表示，例如 `venue-names=CoffeeShop:eng,TiendaDeCafe:es`。客户端可使用这些名称选择 AP。ANQP 元素。</ArgTableRow>
<ArgTableRow arg="authentication-types" typ="object { authentication-type: composite { authentication-type-indicator: enum (terms-and-conditions | online-enrollment | https-redirection | dns-redirection) { terms-and-conditions:0, online-enrollment:1, https-redirection:2, dns-redirection:3 }
, authentication-type-url: string
 }
 }" unset="1">网络认证类型，以 `type:url` 对表示：`terms-and-conditions`、`online-enrollment`、`https-redirection` 或 `dns-redirection`。URL 为可选项，`dns-redirection` 或 `online-enrollment` 不需要 URL。空 URL 使用双引号表示：`authentication-types=online-enrollment:""`。</ArgTableRow>
<ArgTableRow arg="ipv4-availability" typ="enum (not-available | public | port-restricted | single-nated | double-nated | port-restricted-single-nated | port-restricted-double-nated | unknown) { not-available:0, public:1, port-restricted:2, single-nated:3, double-nated:4, port-restricted-single-nated:5, port-restricted-double-nated:6, unknown:7 }" unset="1">
可通过 AP 获取的 IPv4 地址类型。ANQP 元素。
- `not-available`（默认）- 无 IPv4 地址。
- `public` - 公共 IPv4 地址。
- `port-restricted` - 端口受限 IPv4 地址。
- `single-nated` - 位于一个 NAT 后的私有 IPv4 地址。
- `double-nated` - 位于两个 NAT 后的私有 IPv4 地址。
- `port-restricted-single-nated` - 端口受限且单 NAT 的 IPv4 地址。
- `port-restricted-double-nated` - 端口受限且双 NAT 的 IPv4 地址。
- `unknown` - 未知。
</ArgTableRow>
<ArgTableRow arg="ipv6-availability" typ="enum (not-available | available | unknown) { not-available:0, available:1, unknown:2 }" unset="1">
AP 提供的 IPv6 地址类型。ANQP 元素。
- `not-available`（默认）- 无 IPv6 地址。
- `available` - IPv6 地址可用。
- `unknown` - 未知。
</ArgTableRow>
<ArgTableRow arg="realms" typ="object { realm: composite { realm-name: string
, realm-auth: enum (not-specified | eap-sim | eap-tls | eap-aka)
 }
 }" unset="1">NAI 域及其 EAP 方法，以 `realm:method` 对的形式表示，可使用 `eap-sim`、`eap-aka`、`eap-tls` 或 `not-specified`，例如 `realms=example.com:eap-tls,foo.ba:not-specified`。ANQP 元素。</ArgTableRow>
<ArgTableRow arg="realms-raw" typ="multi { array-id, realm-raw: string
 }" unset="1">手动设置的 NAI Realm ANQP 元素，采用十六进制字符串。每个字符串是一个不含 NAI Realm Data Field Length 的 NAI Realm Tuple：NAI Realm Encoding（1 字节）、NAI Realm Length（1 字节）、NAI Realm、EAP Method Count（1 字节）和 EAP Method Tuples。`realms-raw=00045465737401020d00` 通告的内容与 `realms=Test:eap-tls` 相同。参见 802.11-2016 第 9.4.5.10 节。</ArgTableRow>
<ArgTableRow arg="3gpp-info" typ="object { 3gpp: composite { 3gpp-mcc: string
, 3gpp-mnc: string
 }
 }" unset="1">蜂窝网络信息，以 `mcc/mnc` 对（国家代码和网络代码）表示，用逗号分隔。该信息帮助 Hotspot 2.0 客户端选择可接入 3GPP 网络的 AP。ANQP 元素。</ArgTableRow>
<ArgTableRow arg="3gpp-info-raw" typ="string" unset="1">蜂窝网络信息，以十六进制八位组字符串表示，格式遵循 3GPP TS 24.302 附录 H。AP 在 ANQP 应答中发送该信息。</ArgTableRow>
<ArgTableRow arg="domain-names" typ="multi { array-id, domain-name: string
 }" unset="1">热点运营商的完全限定域名。客户端可将其与自身拥有凭据的域名进行后缀匹配检查。这是一个 ANQP 元素。</ArgTableRow>
<ArgTableRow arg="operator-names" typ="object { operator-name: composite { operator-name-name: string
, operator-name-lang: string
 }
 }" unset="1">带两字母或三字母 ISO-639 语言代码的运营商名称，以 `name:lang` 对的形式给出，例如 `operator-names=BestOperator:eng,MejorOperador:es`。这是一个 Hotspot 2.0 ANQP 元素。</ArgTableRow>
<ArgTableRow arg="wan-status" typ="enum (reserved | up | down | test) { reserved:0, up:1, down:2, test:3 }" unset="1">
AP 的 WAN 连接状态，位于 Hotspot 2.0 WAN Metrics 元素中。
- `reserved`（默认）- 未使用。
- `up` - WAN 链路已连接。
- `down` - WAN 链路已断开。
- `test` - WAN 链路处于测试状态。
</ArgTableRow>
<ArgTableRow arg="wan-symmetric" typ="bool" unset="1">WAN 链路的上传和下载速度是否相同。默认：否。</ArgTableRow>
<ArgTableRow arg="wan-at-capacity" typ="bool" unset="1">AP 或网络是否已满容量。设为 `yes` 时，不再有移动设备可以关联到该 AP。默认：否。</ArgTableRow>
<ArgTableRow arg="wan-downlink" typ="num" unset="1">WAN 连接的下行速度，单位为 kbps。未知时使用 0。默认：0。</ArgTableRow>
<ArgTableRow arg="wan-uplink" typ="num" unset="1">WAN 连接的上行速度，单位为 kbps。未知时使用 0。默认：0。</ArgTableRow>
<ArgTableRow arg="wan-downlink-load" typ="num" unset="1">WAN 连接在 `wan-measurement-duration` 内的下行负载，0..255：0 表示未知，255 表示 100%。默认值：0。</ArgTableRow>
<ArgTableRow arg="wan-uplink-load" typ="num" unset="1">WAN 连接在 `wan-measurement-duration` 内的上行负载，0..255：0 表示未知，255 表示 100%。默认值：0。</ArgTableRow>
<ArgTableRow arg="wan-measurement-duration" typ="num" unset="1">测量 `wan-downlink-load` 和 `wan-uplink-load` 的周期，单位为十分之一秒，0..65535：0 表示不测量，10 表示 1 秒，65535 表示 1 小时 49 分钟或更长。默认值：0。</ArgTableRow>
<ArgTableRow arg="connection-capabilities" typ="object { connection-cap: composite { protocol: num
, connection-cap2: composite { port: num
, status: enum (closed | open | unknown) { closed:0, open:1, unknown:2 }
 }
 }
 }" unset="1">允许的 IP 协议和端口，以 `protocol:port:status` 条目表示，状态为 `open`、`closed` 或 `unknown`。`connection-capabilities=6:80:open,17:5060:closed` 告知客户端允许 HTTP 而不允许 SIP。该参数仅向客户端提供信息，不过滤流量。Hotspot 2.0 ANQP 元素。</ArgTableRow>
<ArgTableRow arg="operational-classes" typ="multi { array-id, operational-class: num
 }" unset="1">同一 ESS 中可用的其他频段，以 operating class 编号表示。Hotspot 2.0 ANQP 元素。</ArgTableRow>
</ArgTable>
