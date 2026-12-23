---
sidebar_key: "cli-reference/interface/wifi"
title: "wifi"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi 
**类型：** Directory

Wi-Fi 接口：每个射频对应一个接口（主接口），虚拟接口建立在其上。设置来自接口所使用的配置文件（`configuration`、`security`、`channel` 等），或来自内联参数（如 `configuration.ssid`）；接口上的值优先于配置文件中的值。[network](/docs/cli-reference/interface/wifi/network) 的接口是动态的，无法在此处更改。详情请参阅 [WiFi](/docs/cli-reference/interface/wifi)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="M" typ="master">主接口：此路由器的无线接口，或此 CAPsMAN 管理的 CAP 的无线接口。虚拟接口没有主接口。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">动态接口，由 RouterOS 创建，例如用于[网络](/docs/cli-reference/interface/wifi/network)。网络的接口显示 D：N 标志与 D 共用 `print` 列。</ArgTableRow>
<ArgTableRow arg="N" typ="network">该接口属于某个[网络](/docs/cli-reference/interface/wifi/network)。在 `print` 中，它与 D 共用列，网络接口显示 D。</ArgTableRow>
<ArgTableRow arg="B" typ="bound">绑定：Wi-Fi 管理器可使用的主接口，或其主接口已绑定的虚拟接口，且二者均未禁用。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">接口已禁用。</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">Inactive：配置尚未应用。AP 在选择信道后会清除该状态，station 在连接到匹配的 AP 后会清除该状态。</ArgTableRow>
<ArgTableRow arg="R" typ="running">Running：接口已与其他设备建立链路。启用 `disable-running-check=yes` 时，只要接口未禁用，该状态就会置位。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="configuration" typ="enum" unset="1">接口的[配置配置文件](/docs/cli-reference/interface/wifi/configuration)。</ArgTableRow>
<ArgTableRow arg="security" typ="enum" unset="1">[接口的安全配置](/docs/cli-reference/interface/wifi/security)。</ArgTableRow>
<ArgTableRow arg="interworking" typ="enum" unset="1">[接口的互通配置](/docs/cli-reference/interface/wifi/interworking)。</ArgTableRow>
<ArgTableRow arg="datapath" typ="enum" unset="1">[接口的数据路径配置](/docs/cli-reference/interface/wifi/datapath)。</ArgTableRow>
<ArgTableRow arg="channel" typ="enum" unset="1">[接口的信道配置](/docs/cli-reference/interface/wifi/channel)。</ArgTableRow>
<ArgTableRow arg="aaa" typ="enum" unset="1">接口的 [AAA profile](/docs/cli-reference/interface/wifi/aaa)。</ArgTableRow>
<ArgTableRow arg="steering" typ="enum" unset="1">接口的 [Steering profile](/docs/cli-reference/interface/wifi/steering)。</ArgTableRow>
<ArgTableRow arg="name" typ="string">接口名称。默认：`wifiN`，其中 N 为尚未使用的最小数字。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num" unset="1">三层 MTU，32..2290。默认：1500。</ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num" unset="1">第 2 层 MTU，范围 32..2290。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">接口的 MAC 地址（BSSID）。主接口默认使用射频的 MAC 地址。虚拟接口默认使用主接口的 MAC 地址，并设置本地管理位（第一个八位字节的次最低有效位），必要时增加最后一个八位字节以避免与另一个接口的地址冲突。</ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp)" unset="1">
地址解析协议模式。
- `enabled`（默认）- 接口使用 ARP。
- `disabled` - 接口不使用 ARP。
- `proxy-arp` - 路由器在接口上代为应答针对其他接口地址的 ARP 请求。
- `local-proxy-arp` - 路由器在接口上代为应答针对同一接口地址的 ARP 请求。
- `reply-only` - 接口仅应答与静态 ARP 条目匹配的请求，不添加动态条目。
</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">动态 ARP 条目在其 IP 地址的最后一个数据包之后保持有效的时间。`auto` 使用 `/ip/settings` 的 `arp-timeout`，其默认值为 30s。默认值：auto。</ArgTableRow>
<ArgTableRow arg="disable-running-check" typ="bool" unset="1">
`running` 标志的设置方式。
- `yes` - 接口未禁用时始终运行。
- `no`（默认）- 仅当接口与其他设备建立链路时运行。
</ArgTableRow>
<ArgTableRow arg="radio-mac" typ="macAddr" unset="1">射频的 MAC 地址。主接口通过此 MAC 地址绑定到射频。</ArgTableRow>
<ArgTableRow arg="master-interface" typ="iface_enum" unset="1">此虚拟接口所在射频的主接口。一个射频可运行多个接口，其主接口决定射频状态（启用、频率等）。虚拟接口绑定到主接口。默认：无。</ArgTableRow>
<ArgTableRow arg="mld-name" typ="string" unset="1">此接口的 MLD（multi-link device，多链路设备）唯一名称；带有 `mld-name` 的接口是 MLD 接口，各射频的接口通过 `mld-interface` 加入该 MLD。详情请参阅[多链路操作](/docs/wireless/wifi/multi-link-operation)。</ArgTableRow>
<ArgTableRow arg="mld-interface" typ="iface_enum" unset="1">此射频接口作为链路成员所属的 MLD 接口。其 SSID 和安全性必须与 MLD 接口一致。</ArgTableRow>
<ArgTableRow arg="test.dfs.ignore-radar" typ="bool" unset="1" syscap="dfstest"></ArgTableRow>
<ArgTableRow arg="test.dfs.ignore-cac" typ="bool" unset="1" syscap="dfstest"></ArgTableRow>
<ArgTableRow arg="test.dfs.duty-cycle" typ="bool" unset="1" syscap="dfstest"></ArgTableRow>
<ArgTableRow arg="configuration.mode" typ="enum (ap)" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.ssid" typ="string" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.hide-ssid" typ="bool" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.max-sta-count" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.multicast-helper" typ="enum (default | disabled | full | dhcp) { default:0, disabled:1, full:2, dhcp:3 }" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.tx-chains" typ="ubit (0, 1, 2, 3)" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.rx-chains" typ="ubit (0, 1, 2, 3)" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.guard-interval" typ="enum (any | long) { any:0, long:1 }" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.country" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.installation" typ="enum (any | indoor | outdoor)" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.load-balancing-group" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.distance" typ="enum (indoors | dynamic) { indoors:0, dynamic:0xffffffff }" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.hw-retries" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.hw-protection-mode" typ="enum (none | rts-cts | cts-to-self) { none:0, rts-cts:1, cts-to-self:2 }" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.hw-protection-threshold" typ="num" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.frame-lifetime" typ="time" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.disconnect-timeout" typ="time" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.keepalive-frames" typ="enum (enabled | disabled)" unset="1"></ArgTableRow>
<ArgTableRow arg="configuration.ssid" typ="string" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `ssid`。</ArgTableRow>
<ArgTableRow arg="configuration.mode" typ="enum (ap | station | station-bridge | station-pseudobridge)" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `mode`。</ArgTableRow>
<ArgTableRow arg="configuration.hide-ssid" typ="bool" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `hide-ssid`。</ArgTableRow>
<ArgTableRow arg="configuration.beacon-interval" typ="time" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `beacon-interval`。</ArgTableRow>
<ArgTableRow arg="configuration.dtim-period" typ="num" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `dtim-period`。</ArgTableRow>
<ArgTableRow arg="configuration.multicast-enhance" typ="enum (disabled | enabled) { disabled:0, enabled:1 }" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `multicast-enhance`。</ArgTableRow>
<ArgTableRow arg="configuration.qos-classifier" typ="enum (priority | dscp-high-3-bits) { priority:0, dscp-high-3-bits:1 }" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `qos-classifier`。</ArgTableRow>
<ArgTableRow arg="configuration.station-roaming" typ="bool" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `station-roaming`。</ArgTableRow>
<ArgTableRow arg="configuration.max-clients" typ="num" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `max-clients`。</ArgTableRow>
<ArgTableRow arg="configuration.hw-protection-mode" typ="enum (none | rts-cts | cts-to-self)" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `hw-protection-mode`。</ArgTableRow>
<ArgTableRow arg="configuration.country" typ="enum" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `country`。</ArgTableRow>
<ArgTableRow arg="configuration.chains" typ="ubit (0, 1, 2, 3, 4, 5, 6, 7)" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `chains`。</ArgTableRow>
<ArgTableRow arg="configuration.tx-chains" typ="ubit ()" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `tx-chains`。</ArgTableRow>
<ArgTableRow arg="configuration.tx-power" typ="num" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `tx-power`。</ArgTableRow>
<ArgTableRow arg="configuration.antenna-gain" typ="num" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `antenna-gain`。</ArgTableRow>
<ArgTableRow arg="configuration.distance" typ="num" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `distance`。</ArgTableRow>
<ArgTableRow arg="configuration.installation" typ="enum (outdoor | indoor)" unset="1">直接在此接口上设置[配置配置文件](/docs/cli-reference/interface/wifi/configuration)的 `installation`。</ArgTableRow>
<ArgTableRow arg="security.encryption" typ="ubit (tkip, ccmp, gcmp, ccmp-256, gcmp-256)" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `encryption`。</ArgTableRow>
<ArgTableRow arg="security.group-encryption" typ="enum (tkip | ccmp | gcmp | ccmp-256 | gcmp-256)" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `group-encryption`。</ArgTableRow>
<ArgTableRow arg="security.group-key-update" typ="time" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `group-key-update`。</ArgTableRow>
<ArgTableRow arg="security.passphrase" typ="string" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `passphrase`。</ArgTableRow>
<ArgTableRow arg="security.multi-passphrase-group" typ="enum" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `multi-passphrase-group`。</ArgTableRow>
<ArgTableRow arg="security.disable-pmkid" typ="bool" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `disable-pmkid`。</ArgTableRow>
<ArgTableRow arg="security.management-protection" typ="enum (disabled | allowed | required)" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `management-protection`。</ArgTableRow>
<ArgTableRow arg="security.beacon-protection" typ="enum (disabled | enabled)" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `beacon-protection`。</ArgTableRow>
<ArgTableRow arg="security.management-encryption" typ="enum (cmac | gmac | cmac-256 | gmac-256)" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `management-encryption`。</ArgTableRow>
<ArgTableRow arg="security.wps" typ="enum (disable | push-button)" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `wps`。</ArgTableRow>
<ArgTableRow arg="security.dh-groups" typ="ubit (19, 20, 21)" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `dh-groups`。</ArgTableRow>
<ArgTableRow arg="security.sae-anti-clogging-threshold" typ="num" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `sae-anti-clogging-threshold`。</ArgTableRow>
<ArgTableRow arg="security.sae-max-failure-rate" typ="num" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `sae-max-failure-rate`。</ArgTableRow>
<ArgTableRow arg="security.sae-pwe" typ="enum (hunting-and-pecking | hash-to-element | both)" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `sae-pwe`。</ArgTableRow>
<ArgTableRow arg="security.owe-transition-interface" typ="iface_enum { auto }" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `owe-transition-interface`。</ArgTableRow>
<ArgTableRow arg="security.eap-methods" typ="multi { array-id, method: enum (tls | ttls | peap) { tls:13, ttls:21, peap:25 }
 }" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-methods`。</ArgTableRow>
<ArgTableRow arg="security.eap-certificate-mode" typ="enum (verify-certificate | dont-verify-certificate | no-certificates | verify-certificate-with-crl)" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-certificate-mode`。</ArgTableRow>
<ArgTableRow arg="security.eap-tls-certificate" typ="enum" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-tls-certificate`。</ArgTableRow>
<ArgTableRow arg="security.eap-username" typ="string" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-username`。</ArgTableRow>
<ArgTableRow arg="security.eap-anonymous-identity" typ="string" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-anonymous-identity`。</ArgTableRow>
<ArgTableRow arg="security.eap-password" typ="string" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-password`。</ArgTableRow>
<ArgTableRow arg="security.eap-accounting" typ="bool" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `eap-accounting`。</ArgTableRow>
<ArgTableRow arg="security.ft" typ="bool" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft`。</ArgTableRow>
<ArgTableRow arg="security.ft-mobility-domain" typ="num" unset="1">直接在该接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-mobility-domain`。</ArgTableRow>
<ArgTableRow arg="security.ft-over-ds" typ="bool" unset="1">直接在该接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-over-ds`。</ArgTableRow>
<ArgTableRow arg="security.ft-reassociation-deadline" typ="time" unset="1">直接在该接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-reassociation-deadline`。</ArgTableRow>
<ArgTableRow arg="security.ft-nas-identifier" typ="string" unset="1">直接在该接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-nas-identifier`。</ArgTableRow>
<ArgTableRow arg="security.ft-r0-key-lifetime" typ="time" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-r0-key-lifetime`。</ArgTableRow>
<ArgTableRow arg="security.ft-preserve-vlanid" typ="bool" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `ft-preserve-vlanid`。</ArgTableRow>
<ArgTableRow arg="security.connect-group" typ="string" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `connect-group`。</ArgTableRow>
<ArgTableRow arg="security.connect-priority" typ="super { connect-accept-priority: num
, [connect-hold-priority] /num
 }" unset="1">直接在此接口上设置[安全配置文件](/docs/cli-reference/interface/wifi/security)的 `connect-priority`。</ArgTableRow>
<ArgTableRow arg="security.authentication-types" typ="ubit (wpa-psk, wpa2-psk, wpa2-psk-sha2, wpa-eap, wpa2-eap, wpa3-psk, wpa3-psk-gd, owe, wpa3-eap, wpa3-eap-192)" unset="1">直接在此接口上设置 [安全配置文件](/docs/cli-reference/interface/wifi/security) 的 `authentication-types`。</ArgTableRow>
<ArgTableRow arg="interworking.network-type" typ="enum (private | private-with-guest | public-chargeable | public-free | personal-device | emergency-only | test | wildcard) { private:0, private-with-guest:1, public-chargeable:2, public-free:3, personal-device:4, emergency-only:5, test:14, wildcard:15 }" unset="1">直接在此接口上设置 [互通配置文件](/docs/cli-reference/interface/wifi/interworking) 的 `network-type`。</ArgTableRow>
<ArgTableRow arg="interworking.internet" typ="bool" unset="1">直接在此接口上设置 [互通配置文件](/docs/cli-reference/interface/wifi/interworking) 的 `internet`。</ArgTableRow>
<ArgTableRow arg="interworking.esr" typ="bool" unset="1">直接在此接口上设置 [互通配置文件](/docs/cli-reference/interface/wifi/interworking) 的 `esr`。</ArgTableRow>
<ArgTableRow arg="interworking.uesa" typ="bool" unset="1">直接在此接口上设置 [interworking 配置文件](/docs/cli-reference/interface/wifi/interworking) 的 `uesa`。</ArgTableRow>
<ArgTableRow arg="interworking.venue" typ="enum (unspecified | disabled) { unspecified:0, disabled:0xffffffff }" unset="1">直接在此接口上设置 [interworking 配置文件](/docs/cli-reference/interface/wifi/interworking) 的 `venue`。</ArgTableRow>
<ArgTableRow arg="interworking.hessid" typ="macAddr" unset="1">直接在此接口上设置 [interworking 配置文件](/docs/cli-reference/interface/wifi/interworking) 的 `hessid`。</ArgTableRow>
<ArgTableRow arg="interworking.hotspot20" typ="bool" unset="1">直接在此接口上设置 [interworking 配置文件](/docs/cli-reference/interface/wifi/interworking) 的 `hotspot20`。</ArgTableRow>
<ArgTableRow arg="interworking.hotspot20-dgaf" typ="bool" unset="1">直接在此接口上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `hotspot20-dgaf`。</ArgTableRow>
<ArgTableRow arg="interworking.roaming-ois" typ="multi { array-id, roaming-oi: string
 }" unset="1">直接在此接口上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `roaming-ois`。</ArgTableRow>
<ArgTableRow arg="interworking.venue-names" typ="object { venue-name: composite { venue-name-name: string
, venue-name-lang: string
 }
 }" unset="1">直接在此接口上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `venue-names`。</ArgTableRow>
<ArgTableRow arg="interworking.authentication-types" typ="object { authentication-type: composite { authentication-type-indicator: enum (terms-and-conditions | online-enrollment | https-redirection | dns-redirection) { terms-and-conditions:0, online-enrollment:1, https-redirection:2, dns-redirection:3 }
, authentication-type-url: string
 }
 }" unset="1">直接在此接口上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `authentication-types`。</ArgTableRow>
<ArgTableRow arg="interworking.ipv4-availability" typ="enum (not-available | public | port-restricted | single-nated | double-nated | port-restricted-single-nated | port-restricted-double-nated | unknown) { not-available:0, public:1, port-restricted:2, single-nated:3, double-nated:4, port-restricted-single-nated:5, port-restricted-double-nated:6, unknown:7 }" unset="1">直接在此接口上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `ipv4-availability`。</ArgTableRow>
<ArgTableRow arg="interworking.ipv6-availability" typ="enum (not-available | available | unknown) { not-available:0, available:1, unknown:2 }" unset="1">直接在此接口上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `ipv6-availability`。</ArgTableRow>
<ArgTableRow arg="interworking.realms" typ="object { realm: composite { realm-name: string
, realm-auth: enum (not-specified | eap-sim | eap-tls | eap-aka)
 }
 }" unset="1">直接在此接口上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `realms`。</ArgTableRow>
<ArgTableRow arg="interworking.realms-raw" typ="multi { array-id, realm-raw: string
 }" unset="1">直接在此接口上设置 [interworking profile](/docs/cli-reference/interface/wifi/interworking) 的 `realms-raw`。</ArgTableRow>
<ArgTableRow arg="interworking.3gpp-info" typ="object { 3gpp: composite { 3gpp-mcc: string
, 3gpp-mnc: string
 }
 }" unset="1">直接在此接口上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `3gpp-info`。</ArgTableRow>
<ArgTableRow arg="interworking.3gpp-info-raw" typ="string" unset="1">直接在此接口上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `3gpp-info-raw`。</ArgTableRow>
<ArgTableRow arg="interworking.domain-names" typ="multi { array-id, domain-name: string
 }" unset="1">直接在此接口上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `domain-names`。</ArgTableRow>
<ArgTableRow arg="interworking.operator-names" typ="object { operator-name: composite { operator-name-name: string
, operator-name-lang: string
 }
 }" unset="1">直接在此接口上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `operator-names`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-status" typ="enum (reserved | up | down | test) { reserved:0, up:1, down:2, test:3 }" unset="1">直接在此接口上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `wan-status`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-symmetric" typ="bool" unset="1">直接在此接口上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `wan-symmetric`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-at-capacity" typ="bool" unset="1">直接在此接口上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `wan-at-capacity`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-downlink" typ="num" unset="1">直接在此接口上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `wan-downlink`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-uplink" typ="num" unset="1">直接在该接口上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `wan-uplink`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-downlink-load" typ="num" unset="1">直接在该接口上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `wan-downlink-load`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-uplink-load" typ="num" unset="1">直接在该接口上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `wan-uplink-load`。</ArgTableRow>
<ArgTableRow arg="interworking.wan-measurement-duration" typ="num" unset="1">直接在该接口上设置 [互通配置](/docs/cli-reference/interface/wifi/interworking) 的 `wan-measurement-duration`。</ArgTableRow>
<ArgTableRow arg="interworking.connection-capabilities" typ="object { connection-cap: composite { protocol: num
, connection-cap2: composite { port: num
, status: enum (closed | open | unknown) { closed:0, open:1, unknown:2 }
 }
 }
 }" unset="1">直接在此接口上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `connection-capabilities`。</ArgTableRow>
<ArgTableRow arg="interworking.operational-classes" typ="multi { array-id, operational-class: num
 }" unset="1">直接在此接口上设置[互通配置文件](/docs/cli-reference/interface/wifi/interworking)的 `operational-classes`。</ArgTableRow>
<ArgTableRow arg="datapath.bridge" typ="iface_enum { none }" unset="1">直接在此接口上设置[数据路径配置文件](/docs/cli-reference/interface/wifi/datapath)的 `bridge`。</ArgTableRow>
<ArgTableRow arg="datapath.bridge-cost" typ="num" unset="1">直接在此接口上设置[数据路径配置文件](/docs/cli-reference/interface/wifi/datapath)的 `bridge-cost`。</ArgTableRow>
<ArgTableRow arg="datapath.bridge-horizon" typ="num" unset="1">直接在此接口上设置 [datapath profile](/docs/cli-reference/interface/wifi/datapath) 的 `bridge-horizon`。</ArgTableRow>
<ArgTableRow arg="datapath.openflow-switch" typ="enum" unset="1" syscap="openflow">直接在此接口上设置 [datapath profile](/docs/cli-reference/interface/wifi/datapath) 的 `openflow-switch`。</ArgTableRow>
<ArgTableRow arg="datapath.client-isolation" typ="bool" unset="1">直接在此接口上设置 [datapath profile](/docs/cli-reference/interface/wifi/datapath) 的 `client-isolation`。</ArgTableRow>
<ArgTableRow arg="datapath.traffic-processing" typ="enum (on-cap | on-capsman | on-capsman-secure)" unset="1">直接在此接口上设置 [datapath profile](/docs/cli-reference/interface/wifi/datapath) 的 `traffic-processing`。</ArgTableRow>
<ArgTableRow arg="datapath.vlan-id" typ="num" unset="1">直接在该接口上设置 [datapath 配置文件](/docs/cli-reference/interface/wifi/datapath) 的 `vlan-id`。</ArgTableRow>
<ArgTableRow arg="datapath.interface-list" typ="enum" unset="1">直接在该接口上设置 [datapath 配置文件](/docs/cli-reference/interface/wifi/datapath) 的 `interface-list`。</ArgTableRow>
<ArgTableRow arg="datapath.batman-adv" typ="iface_enum { none }" unset="1">直接在该接口上设置 [datapath 配置文件](/docs/cli-reference/interface/wifi/datapath) 的 `batman-adv`。</ArgTableRow>
<ArgTableRow arg="channel.frequency" typ="object" unset="1">直接在该接口上设置 [信道配置文件](/docs/cli-reference/interface/wifi/channel) 的 `frequency`。</ArgTableRow>
<ArgTableRow arg="channel.secondary-frequency" typ="multi { array-id, secondary-frequency: alt { secondary-frequency-disable: enum (disabled)
, secondary-frequency-num: num
 }
 }" unset="1">直接在此接口上设置 [channel profile](/docs/cli-reference/interface/wifi/channel) 的 `secondary-frequency`。</ArgTableRow>
<ArgTableRow arg="channel.band" typ="enum (60ghz-ad | 5ghz-a | 5ghz-n | 5ghz-ac | 5ghz-ax | 5ghz-be | 2ghz-g | 2ghz-n | 2ghz-ax | 2ghz-be | s1ghz-ah | 6ghz-ax | 6ghz-be)" unset="1">直接在此接口上设置 [channel profile](/docs/cli-reference/interface/wifi/channel) 的 `band`。</ArgTableRow>
<ArgTableRow arg="channel.width" typ="enum (20mhz | 20/40mhz | 20/40mhz-Ce | 20/40mhz-eC | 20/40/80mhz | 20/40/80+80mhz | 20/40/80/160mhz | 20/40/80/160/320mhz | 1mhz | 1/2mhz | 1/2/4mhz | 1/2/4/8mhz | 1080mhz | 2160mhz)" unset="1">直接在此接口上设置 [channel profile](/docs/cli-reference/interface/wifi/channel) 的 `width`。</ArgTableRow>
<ArgTableRow arg="channel.skip-dfs-channels" typ="enum (disabled | all | 10min-cac)" unset="1">直接在此接口上设置 [channel profile](/docs/cli-reference/interface/wifi/channel) 的 `skip-dfs-channels`。</ArgTableRow>
<ArgTableRow arg="channel.deprioritize-unii-3-4" typ="bool" unset="1">直接在此接口上设置[信道配置文件](/docs/cli-reference/interface/wifi/channel)的 `deprioritize-unii-3-4`。</ArgTableRow>
<ArgTableRow arg="channel.reselect-interval" typ="super { reselect-interval-min: time [1 .. 60*60*24*300]
, [reselect-interval-max] ..time [1 .. 60*60*24*300]
 }" unset="1">直接在此接口上设置[信道配置文件](/docs/cli-reference/interface/wifi/channel)的 `reselect-interval`。</ArgTableRow>
<ArgTableRow arg="channel.reselect-time" typ="super { reselect-time-min: date
, [reselect-time-max] ..date
 }" unset="1">直接在此接口上设置[信道配置文件](/docs/cli-reference/interface/wifi/channel)的 `reselect-time`。</ArgTableRow>
<ArgTableRow arg="channel.preamble-puncturing" typ="alt { preamble-puncturing: enum (yes | no) { yes:-1, no:0 }
 }" unset="1">直接在此接口上设置[信道配置文件](/docs/cli-reference/interface/wifi/channel)的 `preamble-puncturing`。</ArgTableRow>
<ArgTableRow arg="channel.afc" typ="bool" unset="1">直接在此接口上设置[信道配置文件](/docs/cli-reference/interface/wifi/channel)的 `afc`。</ArgTableRow>
<ArgTableRow arg="aaa.username-format" typ="string" unset="1">直接在此接口上设置 [AAA 配置文件](/docs/cli-reference/interface/wifi/aaa)的 `username-format`。</ArgTableRow>
<ArgTableRow arg="aaa.password-format" typ="string" unset="1">直接在此接口上设置 [AAA 配置文件](/docs/cli-reference/interface/wifi/aaa)的 `password-format`。</ArgTableRow>
<ArgTableRow arg="aaa.called-format" typ="string" unset="1">直接在此接口上设置 [AAA 配置文件](/docs/cli-reference/interface/wifi/aaa)的 `called-format`。</ArgTableRow>
<ArgTableRow arg="aaa.calling-format" typ="string" unset="1">直接在此接口上设置 [AAA profile](/docs/cli-reference/interface/wifi/aaa) 的 `calling-format`。</ArgTableRow>
<ArgTableRow arg="aaa.mac-caching" typ="alt { mac-caching-disable: enum (disabled) { disabled:0 }
, mac-caching-time: time
 }" unset="1">直接在此接口上设置 [AAA profile](/docs/cli-reference/interface/wifi/aaa) 的 `mac-caching`。</ArgTableRow>
<ArgTableRow arg="aaa.interim-update" typ="alt { interim-update-disable: enum (disabled) { disabled:0 }
, interim-update-time: time [1 .. ]
 }" unset="1">直接在此接口上设置 [AAA profile](/docs/cli-reference/interface/wifi/aaa) 的 `interim-update`。</ArgTableRow>
<ArgTableRow arg="aaa.nas-identifier" typ="string" unset="1">直接在此接口上设置 [AAA profile](/docs/cli-reference/interface/wifi/aaa) 的 `nas-identifier`。</ArgTableRow>
<ArgTableRow arg="steering.neighbor-group" typ="multi { array-id, neighbor-group: string
 }" unset="1">直接在此接口上设置[引导配置文件](/docs/cli-reference/interface/wifi/steering)的 `neighbor-group`。</ArgTableRow>
<ArgTableRow arg="steering.rrm" typ="bool" unset="1">直接在此接口上设置[引导配置文件](/docs/cli-reference/interface/wifi/steering)的 `rrm`。</ArgTableRow>
<ArgTableRow arg="steering.wnm" typ="bool" unset="1">直接在此接口上设置[引导配置文件](/docs/cli-reference/interface/wifi/steering)的 `wnm`。</ArgTableRow>
<ArgTableRow arg="steering.2g-probe-delay" typ="bool" unset="1">直接在此接口上设置[引导配置文件](/docs/cli-reference/interface/wifi/steering)的 `2g-probe-delay`。</ArgTableRow>
<ArgTableRow arg="steering.transition-threshold" typ="num" unset="1">直接在此接口上设置 [steering profile](/docs/cli-reference/interface/wifi/steering) 的 `transition-threshold`。</ArgTableRow>
<ArgTableRow arg="steering.transition-threshold-time" typ="time" unset="1">直接在此接口上设置 [steering profile](/docs/cli-reference/interface/wifi/steering) 的 `transition-threshold-time`。</ArgTableRow>
<ArgTableRow arg="steering.transition-request-period" typ="time" unset="1">直接在此接口上设置 [steering profile](/docs/cli-reference/interface/wifi/steering) 的 `transition-request-period`。</ArgTableRow>
<ArgTableRow arg="steering.transition-request-count" typ="num" unset="1">直接在此接口上设置 [steering profile](/docs/cli-reference/interface/wifi/steering) 的 `transition-request-count`。</ArgTableRow>
<ArgTableRow arg="steering.transition-time" typ="alt { value: enum (unlimited | immediate) { unlimited:-1, immediate:0 }
, time: time
 }" unset="1">直接在此接口上设置[引导配置文件](/docs/cli-reference/interface/wifi/steering)的 `transition-time`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-name" typ="string">接口的默认名称。</ArgTableRow>
<ArgTableRow arg="cap" typ="string">在 CAPsMAN 上，当该接口不属于本路由器时，此接口所属的 CAP。</ArgTableRow>
</ArgTable>
