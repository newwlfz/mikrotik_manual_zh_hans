---
sidebar_key: "cli-reference/interface/wifi/network"
title: "network"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/network
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/network 
**类型：** Directory

网络：一个 SSID 及其设置，RouterOS 会在每个与 `labels` 匹配的射频上将其转换为动态接口，并在适用多链路操作时额外创建一个 MLD 接口。更改会立即应用到接口，无需预配。诸如 country 之类的每个射频的设置请前往 [network radio](/docs/cli-reference/interface/wifi/network/radio)。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="Y" typ="managed">managed</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">网络已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="mlo" typ="bool" unset="1">网络是否使用 Multi-Link Operation：其在同一 `ml-group` 的射频上的接口会加入到一个 MLD 接口中。更改该选项会断开该网络的客户端连接。详情请参阅 [Multi-Link Operation](/docs/wireless/wifi/multi-link-operation)。默认：是。</ArgTableRow>
<ArgTableRow arg="labels" typ="object" unset="1">运行该网络的射频：当射频具有其中一个标签时即匹配。每个射频都有其频段（`2ghz`、`5ghz`、`6ghz`）和 MAC 地址的标签；标签前的 `-` 用于排除具有该标签的射频。默认：全部。</ArgTableRow>
<ArgTableRow arg="ssid" typ="string" unset="1">Wi-Fi 网络名称。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (ap | station | station-bridge | station-pseudobridge)" unset="1">
接口的工作模式。
- `ap`（默认）- 接入点。
- `station` - 连接到广播所配置 SSID 的 AP 的客户端。
- `station-bridge` - 使用 4 地址帧格式的客户端，因此该接口可作为网桥端口。不适用于运行旧版 wireless 软件包的 AP。
- `station-pseudobridge` - 跟踪出站 IP 连接并转换 MAC 地址的客户端，类似于 IP 伪装。
</ArgTableRow>
<ArgTableRow arg="hide-ssid" typ="bool" unset="1">
AP 是否隐藏其 SSID。
- `yes` - AP 在信标中不包含 SSID，并且不响应使用广播 SSID 的探测请求。
- `no`（默认）- AP 在信标中包含 SSID，并响应使用广播 SSID 的探测请求。
</ArgTableRow>
<ArgTableRow arg="beacon-interval" typ="time" unset="1">AP 信标之间的间隔，100ms..1s。同一射频上的所有 AP（主接口及其虚拟接口）必须使用相同的间隔。默认：100ms。</ArgTableRow>
<ArgTableRow arg="dtim-period" typ="num" unset="1">当连接了处于省电模式的客户端时，AP 发送缓冲的组播和广播流量的频率，以 `beacon-interval` 的倍数表示，1..255。当 `dtim-period=1` 且 `beacon-interval=100ms` 时，每 100 ms 发送一次。值越高，客户端越省电，但会增加延迟。默认：1。</ArgTableRow>
<ArgTableRow arg="multicast-enhance" typ="enum (disabled | enabled) { disabled:0, enabled:1 }" unset="1">
AP 是否将组播 IP 和 IPv6 数据包转换为面向每个已连接客户端的单播帧。客户端会确认单播帧，AP 以更高的数据速率发送这些帧，从而可提高吞吐量和可靠性。
- `disabled`（默认）：以组播方式发送组播。
- `enabled`：将组播转换为单播。
</ArgTableRow>
<ArgTableRow arg="qos-classifier" typ="enum (priority | dscp-high-3-bits) { priority:0, dscp-high-3-bits:1 }" unset="1">
接口用于数据包的 WMM 优先级。WMM 将优先级 1 和 2 映射为背景，0 和 3 映射为尽力而为，4 和 5 映射为视频，6 和 7 映射为语音。接入类别越高，越早获得介质访问权。
- `priority`（默认）：由 IP 防火墙或网桥过滤器设置的优先级。
- `dscp-high-3-bits`：IP DSCP 字段的最高 3 位。802.11ac 芯片组不支持该方式，请对这些芯片组使用[根据 DSCP 设置优先级](/docs/bridging-and-switching/user-guides/wmm-and-vlan-priority#set-vlan-or-wmm-priority-from-dscp)。
</ArgTableRow>
<ArgTableRow arg="station-roaming" typ="bool" unset="1">处于 station 或 station-bridge 模式的接口是否扫描更优的 AP 并漫游到信号更强的 AP。当前 AP 的信号越弱，扫描越频繁。漫游支持 FT；启用 `steering.wnm` 时，station 会响应 BSS 转换请求。默认：否。</ArgTableRow>
<ArgTableRow arg="max-clients" typ="num" unset="1">关联客户端的最大数量，1..1000。默认：1000。</ArgTableRow>
<ArgTableRow arg="hw-protection-mode" typ="enum (none | rts-cts | cts-to-self)" unset="1">
减少冲突的帧保护。
- `cts-to-self`：在每个 MPDU 之前向自身地址发送 CTS 帧，使附近设备推迟发送。
- `rts-cts`：在每个 MPDU 之前发送 RTS 帧。接收方以 CTS 应答，两个帧都会使其他设备推迟发送。
- `none`：无保护。
未设置（默认）时，接口在重传的 MPDU 之前发送 RTS 帧。
</ArgTableRow>
<ArgTableRow arg="security.encryption" typ="ubit (tkip, ccmp, gcmp, ccmp-256, gcmp-256)" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `encryption`。</ArgTableRow>
<ArgTableRow arg="security.group-encryption" typ="enum (tkip | ccmp | gcmp | ccmp-256 | gcmp-256)" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `group-encryption`。</ArgTableRow>
<ArgTableRow arg="security.group-key-update" typ="time" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `group-key-update`。</ArgTableRow>
<ArgTableRow arg="security.passphrase" typ="string" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `passphrase`。</ArgTableRow>
<ArgTableRow arg="security.multi-passphrase-group" typ="enum" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `multi-passphrase-group`。</ArgTableRow>
<ArgTableRow arg="security.disable-pmkid" typ="bool" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `disable-pmkid`。</ArgTableRow>
<ArgTableRow arg="security.management-protection" typ="enum (disabled | allowed | required)" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `management-protection`。</ArgTableRow>
<ArgTableRow arg="security.beacon-protection" typ="enum (disabled | enabled)" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `beacon-protection`。</ArgTableRow>
<ArgTableRow arg="security.management-encryption" typ="enum (cmac | gmac | cmac-256 | gmac-256)" unset="1">直接在此网络上设置 [安全配置文件](/docs/cli-reference/interface/wifi/security) 的 `management-encryption`。</ArgTableRow>
<ArgTableRow arg="security.wps" typ="enum (disable | push-button)" unset="1">直接在此网络上设置 [安全配置文件](/docs/cli-reference/interface/wifi/security) 的 `wps`。</ArgTableRow>
<ArgTableRow arg="security.dh-groups" typ="ubit (19, 20, 21)" unset="1">直接在此网络上设置 [安全配置文件](/docs/cli-reference/interface/wifi/security) 的 `dh-groups`。</ArgTableRow>
<ArgTableRow arg="security.sae-anti-clogging-threshold" typ="num" unset="1">直接在此网络上设置 [安全配置文件](/docs/cli-reference/interface/wifi/security) 的 `sae-anti-clogging-threshold`。</ArgTableRow>
<ArgTableRow arg="security.sae-max-failure-rate" typ="num" unset="1">直接在此网络上设置 [安全配置文件](/docs/cli-reference/interface/wifi/security) 的 `sae-max-failure-rate`。</ArgTableRow>
<ArgTableRow arg="security.sae-pwe" typ="enum (hunting-and-pecking | hash-to-element | both)" unset="1">直接在此网络上设置 [安全配置文件](/docs/cli-reference/interface/wifi/security) 的 `sae-pwe`。</ArgTableRow>
<ArgTableRow arg="security.owe-transition-interface" typ="iface_enum { auto }" unset="1">直接在此网络上设置 [安全配置文件](/docs/cli-reference/interface/wifi/security) 的 `owe-transition-interface`。</ArgTableRow>
<ArgTableRow arg="security.eap-methods" typ="multi { array-id, method: enum (tls | ttls | peap) { tls:13, ttls:21, peap:25 }
 }" unset="1">直接在此网络上设置 [安全配置文件](/docs/cli-reference/interface/wifi/security) 的 `eap-methods`。</ArgTableRow>
<ArgTableRow arg="security.eap-certificate-mode" typ="enum (verify-certificate | dont-verify-certificate | no-certificates | verify-certificate-with-crl)" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-certificate-mode`。</ArgTableRow>
<ArgTableRow arg="security.eap-tls-certificate" typ="enum" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-tls-certificate`。</ArgTableRow>
<ArgTableRow arg="security.eap-username" typ="string" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-username`。</ArgTableRow>
<ArgTableRow arg="security.eap-anonymous-identity" typ="string" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-anonymous-identity`。</ArgTableRow>
<ArgTableRow arg="security.eap-password" typ="string" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-password`。</ArgTableRow>
<ArgTableRow arg="security.eap-accounting" typ="bool" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-accounting`。</ArgTableRow>
<ArgTableRow arg="security.ft" typ="bool" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft`。</ArgTableRow>
<ArgTableRow arg="security.ft-mobility-domain" typ="num" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-mobility-domain`。</ArgTableRow>
<ArgTableRow arg="security.ft-over-ds" typ="bool" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-over-ds`。</ArgTableRow>
<ArgTableRow arg="security.ft-reassociation-deadline" typ="time" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-reassociation-deadline`。</ArgTableRow>
<ArgTableRow arg="security.ft-nas-identifier" typ="string" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-nas-identifier`。</ArgTableRow>
<ArgTableRow arg="security.ft-r0-key-lifetime" typ="time" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-r0-key-lifetime`。</ArgTableRow>
<ArgTableRow arg="security.ft-preserve-vlanid" typ="bool" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-preserve-vlanid`。</ArgTableRow>
<ArgTableRow arg="security.connect-group" typ="string" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `connect-group`。</ArgTableRow>
<ArgTableRow arg="security.connect-priority" typ="super { connect-accept-priority: num
, [connect-hold-priority] /num
 }" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `connect-priority`。</ArgTableRow>
<ArgTableRow arg="security.authentication-types" typ="ubit (wpa-psk, wpa2-psk, wpa2-psk-sha2, wpa-eap, wpa2-eap, wpa3-psk, wpa3-psk-gd, owe, wpa3-eap, wpa3-eap-192)" unset="1">直接在此网络上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `authentication-types`。</ArgTableRow>
<ArgTableRow arg="datapath.bridge" typ="iface_enum { none }" unset="1">在此网络上直接设置[数据通路配置文件](/docs/cli-reference/interface/wifi/datapath)的 `bridge`。</ArgTableRow>
<ArgTableRow arg="datapath.bridge-cost" typ="num" unset="1">在此网络上直接设置[数据通路配置文件](/docs/cli-reference/interface/wifi/datapath)的 `bridge-cost`。</ArgTableRow>
<ArgTableRow arg="datapath.bridge-horizon" typ="num" unset="1">在此网络上直接设置[数据通路配置文件](/docs/cli-reference/interface/wifi/datapath)的 `bridge-horizon`。</ArgTableRow>
<ArgTableRow arg="datapath.openflow-switch" typ="enum" unset="1" syscap="openflow">在此网络上直接设置[数据通路配置文件](/docs/cli-reference/interface/wifi/datapath)的 `openflow-switch`。</ArgTableRow>
<ArgTableRow arg="datapath.client-isolation" typ="bool" unset="1">直接在此网络上设置[数据路径配置文件](/docs/cli-reference/interface/wifi/datapath)的 `client-isolation`。</ArgTableRow>
<ArgTableRow arg="datapath.traffic-processing" typ="enum (on-cap | on-capsman | on-capsman-secure)" unset="1">直接在此网络上设置[数据路径配置文件](/docs/cli-reference/interface/wifi/datapath)的 `traffic-processing`。</ArgTableRow>
<ArgTableRow arg="datapath.vlan-id" typ="num" unset="1">直接在此网络上设置[数据路径配置文件](/docs/cli-reference/interface/wifi/datapath)的 `vlan-id`。</ArgTableRow>
<ArgTableRow arg="datapath.interface-list" typ="enum" unset="1">直接在此网络上设置[数据路径配置文件](/docs/cli-reference/interface/wifi/datapath)的 `interface-list`。</ArgTableRow>
<ArgTableRow arg="datapath.batman-adv" typ="iface_enum { none }" unset="1">直接在该网络上设置[数据路径配置文件](/docs/cli-reference/interface/wifi/datapath)的 `batman-adv`。</ArgTableRow>
<ArgTableRow arg="interworking.network-type" typ="enum (private | private-with-guest | public-chargeable | public-free | personal-device | emergency-only | test | wildcard) { private:0, private-with-guest:1, public-chargeable:2, public-free:3, personal-device:4, emergency-only:5, test:14, wildcard:15 }" unset="1">直接在该网络上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `network-type`。</ArgTableRow>
<ArgTableRow arg="interworking.internet" typ="bool" unset="1">直接在该网络上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `internet`。</ArgTableRow>
<ArgTableRow arg="interworking.esr" typ="bool" unset="1">直接在该网络上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `esr`。</ArgTableRow>
<ArgTableRow arg="interworking.uesa" typ="bool" unset="1">直接在此网络上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `uesa`。</ArgTableRow>
<ArgTableRow arg="interworking.venue" typ="enum (unspecified | disabled) { unspecified:0, disabled:0xffffffff }" unset="1">直接在此网络上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `venue`。</ArgTableRow>
<ArgTableRow arg="interworking.hessid" typ="macAddr" unset="1">直接在此网络上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `hessid`。</ArgTableRow>
<ArgTableRow arg="interworking.hotspot20" typ="bool" unset="1">直接在此网络上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `hotspot20`。</ArgTableRow>
<ArgTableRow arg="interworking.hotspot20-dgaf" typ="bool" unset="1">直接在此网络上设置 [interworking 配置文件](/docs/cli-reference/interface/wifi/interworking) 的 `hotspot20-dgaf`。</ArgTableRow>
<ArgTableRow arg="interworking.roaming-ois" typ="multi { array-id, roaming-oi: string
 }" unset="1">直接在此网络上设置 [interworking 配置文件](/docs/cli-reference/interface/wifi/interworking) 的 `roaming-ois`。</ArgTableRow>
<ArgTableRow arg="interworking.venue-names" typ="object { venue-name: composite { venue-name-name: string
, venue-name-lang: string
 }
 }" unset="1">直接在此网络上设置 [interworking 配置文件](/docs/cli-reference/interface/wifi/interworking) 的 `venue-names`。</ArgTableRow>
<ArgTableRow arg="interworking.authentication-types" typ="object { authentication-type: composite { authentication-type-indicator: enum (terms-and-conditions | online-enrollment | https-redirection | dns-redirection) { terms-and-conditions:0, online-enrollment:1, https-redirection:2, dns-redirection:3 }
, authentication-type-url: string
 }
 }" unset="1">直接在此网络上设置 [interworking 配置文件](/docs/cli-reference/interface/wifi/interworking) 的 `authentication-types`。</ArgTableRow>
<ArgTableRow arg="interworking.ipv4-availability" typ="enum (not-available | public | port-restricted | single-nated | double-nated | port-restricted-single-nated | port-restricted-double-nated | unknown) { not-available:0, public:1, port-restricted:2, single-nated:3, double-nated:4, port-restricted-single-nated:5, port-restricted-double-nated:6, unknown:7 }" unset="1">直接在此网络上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `ipv4-availability`。</ArgTableRow>
<ArgTableRow arg="interworking.ipv6-availability" typ="enum (not-available | available | unknown) { not-available:0, available:1, unknown:2 }" unset="1">直接在此网络上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `ipv6-availability`。</ArgTableRow>
<ArgTableRow arg="interworking.realms" typ="object { realm: composite { realm-name: string
, realm-auth: enum (not-specified | eap-sim | eap-tls | eap-aka)
 }
 }" unset="1">直接在此网络上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `realms`。</ArgTableRow>
<ArgTableRow arg="interworking.realms-raw" typ="multi { array-id, realm-raw: string
 }" unset="1">直接在此网络上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `realms-raw`。</ArgTableRow>
<ArgTableRow arg="interworking.3gpp-info" typ="object { 3gpp: composite { 3gpp-mcc: string
, 3gpp-mnc: string
 }
 }" unset="1">直接在此网络上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `3gpp-info`。</ArgTableRow>
<ArgTableRow arg="interworking.3gpp-info-raw" typ="string" unset="1">直接在此网络上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `3gpp-info-raw`。</ArgTableRow>
<ArgTableRow arg="interworking.domain-names" typ="multi { array-id, domain-name: string
 }" unset="1">直接在此网络上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `domain-names`。</ArgTableRow>
<ArgTableRow arg="interworking.operator-names" typ="object { operator-name: composite { operator-name-name: string
, operator-name-lang: string
 }
 }" unset="1">直接在此网络上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `operator-names`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-status" typ="enum (reserved | up | down | test) { reserved:0, up:1, down:2, test:3 }" unset="1">直接在此网络上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `wan-status`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-symmetric" typ="bool" unset="1">直接在此网络上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `wan-symmetric`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-at-capacity" typ="bool" unset="1">直接在此网络上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `wan-at-capacity`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-downlink" typ="num" unset="1">直接在此网络上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `wan-downlink`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-uplink" typ="num" unset="1">直接在此网络上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `wan-uplink`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-downlink-load" typ="num" unset="1">直接在此网络上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `wan-downlink-load`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-uplink-load" typ="num" unset="1">直接在此网络上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `wan-uplink-load`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-measurement-duration" typ="num" unset="1">直接在此网络上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `wan-measurement-duration`。</ArgTableRow>
<ArgTableRow arg="interworking.connection-capabilities" typ="object { connection-cap: composite { protocol: num
, connection-cap2: composite { port: num
, status: enum (closed | open | unknown) { closed:0, open:1, unknown:2 }
 }
 }
 }" unset="1">直接在此网络上设置[互通配置](/docs/cli-reference/interface/wifi/interworking)的 `connection-capabilities`。</ArgTableRow>
<ArgTableRow arg="interworking.operational-classes" typ="multi { array-id, operational-class: num
 }" unset="1">直接在此网络上设置[互通配置](/docs/cli-reference/interface/wifi/interworking)的 `operational-classes`。</ArgTableRow>
<ArgTableRow arg="steering.neighbor-group" typ="multi { array-id, neighbor-group: string
 }" unset="1">直接在此网络上设置[引导配置](/docs/cli-reference/interface/wifi/steering)的 `neighbor-group`。</ArgTableRow>
<ArgTableRow arg="steering.rrm" typ="bool" unset="1">直接在此网络上设置[引导配置](/docs/cli-reference/interface/wifi/steering)的 `rrm`。</ArgTableRow>
<ArgTableRow arg="steering.wnm" typ="bool" unset="1">直接在此网络上设置[引导配置文件](/docs/cli-reference/interface/wifi/steering)的 `wnm`。</ArgTableRow>
<ArgTableRow arg="steering.2g-probe-delay" typ="bool" unset="1">直接在此网络上设置[引导配置文件](/docs/cli-reference/interface/wifi/steering)的 `2g-probe-delay`。</ArgTableRow>
<ArgTableRow arg="steering.transition-threshold" typ="num" unset="1">直接在此网络上设置[引导配置文件](/docs/cli-reference/interface/wifi/steering)的 `transition-threshold`。</ArgTableRow>
<ArgTableRow arg="steering.transition-threshold-time" typ="time" unset="1">直接在此网络上设置[引导配置文件](/docs/cli-reference/interface/wifi/steering)的 `transition-threshold-time`。</ArgTableRow>
<ArgTableRow arg="steering.transition-request-period" typ="time" unset="1">直接在此网络上设置 [steering profile](/docs/cli-reference/interface/wifi/steering) 的 `transition-request-period`。</ArgTableRow>
<ArgTableRow arg="steering.transition-request-count" typ="num" unset="1">直接在此网络上设置 [steering profile](/docs/cli-reference/interface/wifi/steering) 的 `transition-request-count`。</ArgTableRow>
<ArgTableRow arg="steering.transition-time" typ="alt { value: enum (unlimited | immediate) { unlimited:-1, immediate:0 }
, time: time
 }" unset="1">直接在此网络上设置 [steering profile](/docs/cli-reference/interface/wifi/steering) 的 `transition-time`。</ArgTableRow>
<ArgTableRow arg="aaa.username-format" typ="string" unset="1">直接在此网络上设置 [AAA profile](/docs/cli-reference/interface/wifi/aaa) 的 `username-format`。</ArgTableRow>
<ArgTableRow arg="aaa.password-format" typ="string" unset="1">直接在此网络上设置 [AAA 配置文件](/docs/cli-reference/interface/wifi/aaa) 的 `password-format`。</ArgTableRow>
<ArgTableRow arg="aaa.called-format" typ="string" unset="1">直接在此网络上设置 [AAA 配置文件](/docs/cli-reference/interface/wifi/aaa) 的 `called-format`。</ArgTableRow>
<ArgTableRow arg="aaa.calling-format" typ="string" unset="1">直接在此网络上设置 [AAA 配置文件](/docs/cli-reference/interface/wifi/aaa) 的 `calling-format`。</ArgTableRow>
<ArgTableRow arg="aaa.mac-caching" typ="alt { mac-caching-disable: enum (disabled) { disabled:0 }
, mac-caching-time: time
 }" unset="1">直接在此网络上设置 [AAA 配置文件](/docs/cli-reference/interface/wifi/aaa) 的 `mac-caching`。</ArgTableRow>
<ArgTableRow arg="aaa.interim-update" typ="alt { interim-update-disable: enum (disabled) { disabled:0 }
, interim-update-time: time [1 .. ]
 }" unset="1">直接在此网络上设置 [AAA 配置文件](/docs/cli-reference/interface/wifi/aaa) 的 `interim-update`。</ArgTableRow>
<ArgTableRow arg="aaa.nas-identifier" typ="string" unset="1">直接在此网络上设置 [AAA 配置文件](/docs/cli-reference/interface/wifi/aaa) 的 `nas-identifier`。</ArgTableRow>
</ArgTable>
