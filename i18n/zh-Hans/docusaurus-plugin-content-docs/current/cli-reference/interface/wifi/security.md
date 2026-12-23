---
sidebar_key: "cli-reference/interface/wifi/security"
title: "security"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/security
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wifi/security 
**类型：** Directory

安全配置文件：接口的身份验证、加密和快速切换设置。在接口或配置模板上使用 `security=` 分配配置文件，或使用 `security.<parameter>` 内联设置其参数。请参阅 [WiFi](/docs/cli-reference/interface/wireless)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">该配置文件已禁用。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="authentication-types" typ="ubit (wpa-psk, wpa2-psk, wpa2-psk-sha2, wpa-eap, wpa2-eap, wpa3-psk, wpa3-psk-gd, owe, wpa3-eap, wpa3-eap-192)" unset="1">接口提供的认证类型。未设置密码短语时，默认为空列表，即开放网络。设置密码短语后，默认值取决于标准、频段和模式：6 GHz 频段的 AP 为 `wpa3-psk,wpa3-psk-gd`，2.4 和 5 GHz 频段的 Wi-Fi 7 AP 为 `wpa2-psk,wpa3-psk,wpa3-psk-gd`，2.4 和 5 GHz 频段的 Wi-Fi 5 和 6 AP 为 `wpa2-psk`，站点为 `wpa-psk,wpa2-psk`。配置了 `eap-username` 和 `eap-password` 的站点默认为 `wpa-eap,wpa2-eap`。</ArgTableRow>
<ArgTableRow arg="encryption" typ="ubit (tkip, ccmp, gcmp, ccmp-256, gcmp-256)" unset="1">单播流量的加密算法。所有客户端都必须支持 AP 的组加密算法，并且当列表包含某些客户端（例如 Intel 8260）不支持的加密算法时，这些客户端也无法连接。默认：ccmp。</ArgTableRow>
<ArgTableRow arg="group-encryption" typ="enum (tkip | ccmp | gcmp | ccmp-256 | gcmp-256)" unset="1">组播流量的加密算法。默认：ccmp。</ArgTableRow>
<ArgTableRow arg="group-key-update" typ="time" unset="1">AP 更新组密钥（用于广播流量的密钥）的时间间隔，取值为 30s 或更长。默认：24h。</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string" unset="1">用于 PSK 认证类型的密码短语，最多 63 个字符。WPA-PSK 和 WPA2-PSK 至少需要 8 个字符，WPA3-PSK 没有最小长度限制。默认：空。</ArgTableRow>
<ArgTableRow arg="multi-passphrase-group" typ="enum" unset="1">接口所接受的密码短语所在的 [Multi-passphrase](/docs/cli-reference/interface/wifi/security/multi-passphrase) 组。一个安全配置文件使用一个组。</ArgTableRow>
<ArgTableRow arg="disable-pmkid" typ="bool" unset="1">
对于处于 AP 模式的接口，指定 AP 是否在 EAPOL 帧中省略 PMKID。某些使用 PMKID 的客户端在缺少 PMKID 时会出现问题。
- `yes` - 省略 PMKID。
- `no`（默认） - 包含 PMKID。
</ArgTableRow>
<ArgTableRow arg="management-protection" typ="enum (disabled | allowed | required)" unset="1">
802.11w 管理帧保护。
- `disabled` - 不使用。
- `allowed` - 对支持该功能的客户端使用。
- `required` - 客户端必须使用。
默认值取决于认证类型：WPA2 允许使用，WPA3 要求使用。
</ArgTableRow>
<ArgTableRow arg="beacon-protection" typ="enum (disabled | enabled)" unset="1">是否启用信标完整性保护。无线电必须支持 `beacon-protection` 功能。默认：对 802.11be 接口启用。</ArgTableRow>
<ArgTableRow arg="management-encryption" typ="enum (cmac | gmac | cmac-256 | gmac-256)" unset="1">受保护管理帧的加密算法。默认：cmac。</ArgTableRow>
<ArgTableRow arg="wps" typ="enum (disable | push-button)" unset="1">
AP 上的 WPS。
- `push-button`（默认）：执行 `/interface/wifi/wps-push-button` 命令后，AP 在 2 分钟内接受 WPS 认证。
- `disable`：AP 不接受 WPS 认证。
</ArgTableRow>
<ArgTableRow arg="dh-groups" typ="ubit (19, 20, 21)" unset="1">[椭圆曲线组](https://www.iana.org/assignments/ipsec-registry/ipsec-registry.xhtml#ipsec-registry-10)，用于 SAE（WPA3）认证。</ArgTableRow>
<ArgTableRow arg="sae-anti-clogging-threshold" typ="num" unset="1">SAE（WPA3）进行中的认证数量达到该值时，AP 开始要求使用绑定到客户端 MAC 地址的 cookie，并且只处理带有有效 cookie 的请求。这可保护 CPU 免受大量伪造认证请求的冲击。可填数字或 `disabled`。默认值：5。</ArgTableRow>
<ArgTableRow arg="sae-max-failure-rate" typ="num" unset="1">每分钟失败的 SAE（WPA3）关联速率达到该值时，AP 停止处理新的关联请求。可填数字或 `disabled`。默认值：40。</ArgTableRow>
<ArgTableRow arg="sae-pwe" typ="enum (hunting-and-pecking | hash-to-element | both)" unset="1">
用于派生 SAE 密码元素的方法。
- `both`（默认）- Hunting-and-pecking 和 hash-to-element。
- `hash-to-element` - 仅使用 hash-to-element。
- `hunting-and-pecking` - 仅使用 hunting-and-pecking。
</ArgTableRow>
<ArgTableRow arg="owe-transition-interface" typ="iface_enum { auto }" unset="1">用于 OWE 过渡模式：该 AP 将其 MAC 地址和 SSID 作为匹配的开放 AP 或 OWE AP 进行通告的接口。`auto` 使 RouterOS 在同一射频上匹配开放 AP 和 OWE AP。适用于提供 OWE 且仍需兼容旧客户端的开放 AP。</ArgTableRow>
<ArgTableRow arg="eap-methods" typ="multi { array-id, method: enum (tls | ttls | peap) { tls:13, ttls:21, peap:25 }
 }" unset="1">站点在认证时考虑的 EAP 方法。默认：所有支持的方法。</ArgTableRow>
<ArgTableRow arg="eap-certificate-mode" typ="enum (verify-certificate | dont-verify-certificate | no-certificates | verify-certificate-with-crl)" unset="1">
站点如何处理 RADIUS 服务器的 TLS 证书。
- `dont-verify-certificate`（默认）：不进行任何检查。
- `verify-certificate`：服务器需要具有由受信任证书颁发机构签发的有效证书。
- `verify-certificate-with-crl`：同上，并且证书不得位于证书吊销列表中。
- `no-certificates`：使用匿名 Diffie-Hellman 密钥交换建立 TLS 隧道，适用于没有证书的服务器。
</ArgTableRow>
<ArgTableRow arg="eap-tls-certificate" typ="enum" unset="1">站点在 EAP 方法需要证书时从证书存储中使用的证书。默认：无。</ArgTableRow>
<ArgTableRow arg="eap-username" typ="string" unset="1">站点在 EAP 方法需要用户名时使用的用户名。默认：无。</ArgTableRow>
<ArgTableRow arg="eap-anonymous-identity" typ="string" unset="1">站点用于外部 EAP 认证的匿名标识。EAP 参数仅适用于站点：AP 将 EAP 认证传递给 RADIUS 服务器。默认：无。</ArgTableRow>
<ArgTableRow arg="eap-password" typ="string" unset="1">当 EAP 方法需要时，站点的密码。默认：无。</ArgTableRow>
<ArgTableRow arg="eap-accounting" typ="bool" unset="1">AP 是否为通过 EAP 认证的客户端向 RADIUS 服务器发送计费信息。默认：否。</ArgTableRow>
<ArgTableRow arg="ft" typ="bool" unset="1">是否启用 802.11r 快速 BSS 转换（漫游）。仅当同一 RouterOS 实例管理两个 AP 时，客户端才能使用 FT 在它们之间漫游，例如 [CAPsMAN](/docs/cli-reference/interface/wifi/capsman)。默认：否。</ArgTableRow>
<ArgTableRow arg="ft-mobility-domain" typ="num" unset="1">快速 BSS 转换移动域 ID，取值范围 0..65535。默认：44484（0xADC4）。</ArgTableRow>
<ArgTableRow arg="ft-over-ds" typ="bool" unset="1">是否允许通过分布系统（DS）进行快速 BSS 转换。默认：no。</ArgTableRow>
<ArgTableRow arg="ft-reassociation-deadline" typ="time" unset="1">快速 BSS 转换重新关联截止时间，最长 70s。默认：20s。</ArgTableRow>
<ArgTableRow arg="ft-nas-identifier" typ="string" unset="1">快速 BSS 转换 PMK-R0 密钥持有者标识符，由 2..96 个十六进制字符组成的字符串。默认：接口的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="ft-r0-key-lifetime" typ="time" unset="1">快速 BSS 转换 PMK-R0 密钥的生存时间，最长 6w3d12h15m。默认值：600000s（约 7 天）。</ArgTableRow>
<ArgTableRow arg="ft-preserve-vlanid" typ="bool" unset="1">
通过 802.11r 快速 BSS 转换接入的客户端的 VLAN ID。
- `yes`（默认）- 客户端保留其初始认证时的 VLAN ID。这对来自 RADIUS 的 VLAN ID 很重要，因为只有初始认证时才会查询 RADIUS。
- `no` - 客户端从访问列表和接口设置中获取 VLAN ID。
wifi-qcom-ac 驱动程序不支持该功能。
</ArgTableRow>
<ArgTableRow arg="connect-group" typ="string" unset="1">同一连接组中的 AP 不允许存在两个 MAC 地址相同的客户端。这可防止授权用户拦截他人的流量（MacStealer 攻击），或通过伪造受害者的 MAC 地址断开其连接。`connect-priority` 决定保留哪个连接。默认值：所有 AP 共享一个连接组。</ArgTableRow>
<ArgTableRow arg="connect-priority" typ="super { connect-accept-priority: num
, [connect-hold-priority] /num
 }" unset="1">当具有相同 MAC 地址的客户端在连接组中的另一台 AP 上处于活动状态时，连接的处理方式以 `accept-priority/hold-priority` 表示。当 AP2 的 accept-priority 低于 AP1 的 hold-priority 时，连接到 AP2 会将客户端从 AP1 断开。当二者相等时，仅当无法再通过 AP1 访问该 MAC 地址时，AP2 才接受连接。当其更高时，AP2 拒绝该连接。如果未设置 hold-priority，则其等于 accept-priority。默认情况下，对用户进行认证的 AP 比开放 AP 具有更高的优先级（数字更小）。</ArgTableRow>
</ArgTable>
