---
sidebar_key: "cli-reference/interface/wireless/security-profiles"
sidebar_position: 17
title: "security-profiles"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/security-profiles
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wireless/security-profiles 
**软件包：** wireless-rep
**类型：** Directory

无线接口和 connect list 规则按名称引用的安全设置。请参阅[安全配置文件](/docs/wireless/abgn/wireless-interface)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">安全配置文件的名称。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (none | static-keys-optional | static-keys-required | dynamic-keys) { none:0, static-keys-optional:1, static-keys-required:2, dynamic-keys:3 }">
安全配置文件的加密模式。
- `none`（默认）：不使用加密。不接受加密帧。
- `static-keys-required`：WEP 模式。不接受也不发送未加密帧。处于 *static-keys-required* 模式的站点不会连接到处于 *static-keys-optional* 模式的接入点。
- `static-keys-optional`：WEP 模式。支持加密和解密，但也允许接收和发送未加密帧。如果加密算法指定为 *none*，设备将发送未加密帧。处于 *static-keys-optional* 模式的站点不会连接到处于 *static-keys-required* 模式的接入点。另请参阅：static-sta-private-algo、static-transmit-key。
- `dynamic-keys`：WPA 模式。
</ArgTableRow>
<ArgTableRow arg="authentication-types" typ="ubit (wpa-psk, wpa2-psk, wpa-eap, wpa2-eap)">支持的认证类型集合，可选择多个值。接入点将通告其支持的认证类型，客户端仅在支持任一通告的认证类型时才会连接到接入点。默认：`""`。</ArgTableRow>
<ArgTableRow arg="unicast-ciphers" typ="ubit (tkip, aes-ccm)">接入点通告其支持指定的加密算法，可选择多个值。客户端仅尝试连接到至少支持一种指定加密算法的接入点。其中一个加密算法将用于加密在接入点和站点之间发送的单播帧。默认：`aes-ccm`。</ArgTableRow>
<ArgTableRow arg="group-ciphers" typ="ubit (tkip, aes-ccm)">
接入点通告其中一种加密算法，可选择多个值。接入点使用该算法加密所有广播帧和组播帧。客户端仅尝试连接使用指定组加密算法之一的接入点。
- `tkip` - 临时密钥完整性协议（Temporal Key Integrity Protocol），一种加密协议，兼容旧版 WEP 设备，并经过增强以修正部分 WEP 缺陷。
- `aes-ccm`（默认）- 更安全的 WPA 加密协议，基于可靠的 AES（Advanced Encryption Standard）。不涉及 WEP 旧式设备的网络应仅使用此加密算法。
</ArgTableRow>
<ArgTableRow arg="wpa-pre-shared-key" typ="string">WPA 预共享密钥模式要求 BSS 中的所有设备拥有相同的密钥。该密钥的值可以是任意文本，通常称为 WPA 模式的网络密码。仅当 **authentication-types** 中添加了 *wpa-psk* 时，该属性才生效。</ArgTableRow>
<ArgTableRow arg="wpa2-pre-shared-key" typ="string">WPA2 预共享密钥模式要求 BSS 中的所有设备拥有相同的密钥。该密钥的值可以是任意文本，通常称为 WPA2 模式的网络密码。仅当 **authentication-types** 中添加了 *wpa2-psk* 时，该属性才生效。</ArgTableRow>
<ArgTableRow arg="supplicant-identity" typ="string">客户端在 EAP 认证开始时发送的 EAP 身份标识。该值用作 RADIUS EAP 计费和 RADIUS EAP 直通认证所发送的 RADIUS 消息中 User-Name 属性的值。默认值：`MikroTik`。</ArgTableRow>
<ArgTableRow arg="eap-methods" typ="multi { array-id, method: enum (eap-tls | eap-ttls-mschapv2 | peap | passthrough) { eap-tls:13, eap-ttls-mschapv2:21, peap:25, passthrough:0xffffffff }
 }">
允许的认证方法类型，可选择多个值。该属性仅对接入点生效。
- `eap-tls` - 使用内置 EAP TLS 认证。支持客户端和服务器证书。请参阅 **tls-mode** 和 **tls-certificate** 属性的说明。
- `eap-ttls-mschapv2` - 使用 EAP-TTLS 和 MS-CHAPv2 认证。
- `passthrough`（默认）- 接入点会将认证过程转发至 RADIUS 服务器。
- `peap` - 使用受保护的 EAP 认证。
</ArgTableRow>
<ArgTableRow arg="tls-mode" typ="enum (verify-certificate | dont-verify-certificate | no-certificates | verify-certificate-with-crl) { verify-certificate:0, dont-verify-certificate:1, no-certificates:2 }">
仅当 **eap-methods** 包含 *eap-tls* 时，该属性才生效。
- `verify-certificate` - 要求远程设备具有有效证书。检查该证书是否由已知证书颁发机构签名。不进行额外的身份验证。证书可能包含有效期信息。如果路由器的日期和时间不正确，可能会拒绝有效证书，因为路由器的时钟不在该有效期内。另请参阅 Certificates 配置。
- `dont-verify-certificate` - 不检查远程设备的证书。接入点不会要求客户端提供证书。
- `no-certificates`（默认）- 不使用证书。TLS 会话使用 2048 位匿名 Diffie-Hellman 密钥交换建立。
- `verify-certificate-with-crl` - 与 *verify-certificate* 相同，但还会通过检查证书吊销列表来验证证书是否有效。
</ArgTableRow>
<ArgTableRow arg="tls-certificate" typ="enum (none) { none:0xffffffff }">当接入点已配置且 **tls-mode** 设置为 *verify-certificate* 或 *dont-verify-certificate* 时，接入点始终需要证书。仅当接入点的 **tls-mode** 设置为 *verify-certificate* 时，客户端才需要证书。在这种情况下，客户端需要由接入点已知的 CA 签名的有效证书。仅当 **tls-mode** 未设置为 *no-certificates* 且 **eap-methods** 包含 *eap-tls* 时，该属性才生效。默认：`none`。</ArgTableRow>
<ArgTableRow arg="mschapv2-username" typ="string">使用 *eap-ttls-mschapv2* 或 *peap* 认证方法时用于认证的用户名。该属性仅对站点生效。默认：`""`。</ArgTableRow>
<ArgTableRow arg="mschapv2-password" typ="string">当使用 *eap-ttls-mschapv2* 或 *peap* 认证方法时用于认证的密码。该属性仅对 Station 生效。</ArgTableRow>
<ArgTableRow arg="disable-pmkid" typ="bool">
是否将 PMKID 包含在 Access Point 发送的 EAPOL 帧中。禁用 PMKID 可能导致使用 PMKID 连接 Access Point 的设备出现兼容性问题。该属性仅对 Access Point 生效。
- `yes` - 从 EAPOL 帧中移除 PMKID（提高安全性，降低兼容性）。
- `no`（默认）- 将 PMKID 包含在 EAPOL 帧中（降低安全性，提高兼容性）。
</ArgTableRow>
<ArgTableRow arg="static-algo-0" typ="enum ()">与相应密钥配合使用的加密算法。默认：`none`。</ArgTableRow>
<ArgTableRow arg="static-key-0" typ="string">密钥的十六进制表示。密钥长度必须与所选算法相匹配。请参阅“静态配置的 WEP 密钥”一节。</ArgTableRow>
<ArgTableRow arg="static-algo-1" typ="enum ()">与相应密钥配合使用的加密算法。默认：`none`。</ArgTableRow>
<ArgTableRow arg="static-key-1" typ="string">密钥的十六进制表示。密钥长度必须与所选算法相匹配。请参阅“静态配置的 WEP 密钥”一节。</ArgTableRow>
<ArgTableRow arg="static-algo-2" typ="enum ()">与相应密钥配合使用的加密算法。默认：`none`。</ArgTableRow>
<ArgTableRow arg="static-key-2" typ="string">密钥的十六进制表示。密钥长度必须与所选算法相匹配。请参阅“静态配置的 WEP 密钥”一节。</ArgTableRow>
<ArgTableRow arg="static-algo-3" typ="enum ()">与相应密钥配合使用的加密算法。默认：`none`。</ArgTableRow>
<ArgTableRow arg="static-key-3" typ="string">密钥的十六进制表示。密钥长度必须与所选算法相匹配。请参阅“静态配置的 WEP 密钥”一节。</ArgTableRow>
<ArgTableRow arg="static-transmit-key" typ="enum (key-0 | key-1 | key-2 | key-3) { key-0:0, key-1:1, key-2:2, key-3:3 }">接入点将使用指定密钥为不使用私有密钥的客户端加密帧。接入点还将使用此密钥加密广播帧和组播帧。如果 **static-sta-private-algo** 设置为 *none*，客户端将使用指定密钥加密帧。如果相应的 **static-algo-N** 属性的值为 *none*，则该帧将不加密发送（当 **mode** 设置为 *static-keys-optional* 时），或者完全不发送（当 **mode** 设置为 *static-keys-required* 时）。默认：`key-0`。</ArgTableRow>
<ArgTableRow arg="static-sta-private-algo" typ="enum ()">与站点私有密钥配合使用的加密算法。值 *none* 禁用私有密钥。此属性仅在站点上使用。接入点必须从 private-algo 属性或从 Mikrotik-Wireless-Enc-Algo 属性获取相应的值。站点私有密钥替换单播帧的密钥 0。站点不会使用私有密钥解密广播帧。默认：`none`。</ArgTableRow>
<ArgTableRow arg="static-sta-private-key" typ="string">密钥长度必须与所选算法匹配，详情请参阅“静态配置的 WEP 密钥”一节。该属性仅用于 Station。Access Point 使用 `private-key` 属性中的对应密钥，或使用 Mikrotik-Wireless-Enc-Key 属性中的对应密钥。</ArgTableRow>
<ArgTableRow arg="radius-mac-authentication" typ="bool">
该属性影响 Access Point 处理 Access List 中未找到的客户端的方式。
- `no`（默认）- 根据无线接口的 `default-authentication` 属性值允许或拒绝客户端认证。
- `yes` - 使用客户端的 MAC 地址作为用户名查询 RADIUS 服务器。使用该设置时，`default-authentication` 的值不起作用。
</ArgTableRow>
<ArgTableRow arg="radius-mac-accounting" typ="bool">Default: `no`.</ArgTableRow>
<ArgTableRow arg="radius-eap-accounting" typ="bool">Default: `no`.</ArgTableRow>
<ArgTableRow arg="interim-update" typ="time">使用 RADIUS 计费时，Access Point 会定期向 RADIUS 服务器发送计费信息更新。该属性指定默认更新间隔，RADIUS 服务器可通过 Acct-Interim-Interval 属性覆盖该间隔。默认值：`0s`。</ArgTableRow>
<ArgTableRow arg="radius-mac-format" typ="enum (XX:XX:XX:XX:XX:XX | XXXX:XXXX:XXXX | XXXXXX:XXXXXX | XX-XX-XX-XX-XX-XX | XXXXXX-XXXXXX | XXXXXXXXXXXX | XX XX XX XX XX XX | xx:xx:xx:xx:xx:xx | xxxx:xxxx:xxxx | xxxxxx:xxxxxx | xx-xx-xx-xx-xx-xx | xxxxxx-xxxxxx | xxxxxxxxxxxx | xx xx xx xx xx xx) { XX:XX:XX:XX:XX:XX:0, XXXX:XXXX:XXXX:1, XXXXXX:XXXXXX:2, XX-XX-XX-XX-XX-XX:3, XXXXXX-XXXXXX:4, XXXXXXXXXXXX:5, XX XX XX XX XX XX:6, xx:xx:xx:xx:xx:xx:7, xxxx:xxxx:xxxx:8, xxxxxx:xxxxxx:9, xx-xx-xx-xx-xx-xx:10, xxxxxx-xxxxxx:11, xxxxxxxxxxxx:12, xx xx xx xx xx xx:13 }">控制 Access Point 在 MAC 认证和 MAC 计费 RADIUS 请求的 User-Name 属性中编码客户端 MAC 地址的方式。默认值：`XX:XX:XX:XX:XX:XX`。</ArgTableRow>
<ArgTableRow arg="radius-mac-mode" typ="enum (as-username | as-username-and-password) { as-username:0, as-username-and-password:1 }">默认情况下，接入点在 MAC 认证期间发送 Access-Request 时使用空密码。当该属性设置为 *as-username-and-password* 时，接入点将把 User-Name 属性的值同时用于 User-Password 属性。默认值：`as-username`。</ArgTableRow>
<ArgTableRow arg="radius-called-format" typ="enum (mac:ssid | mac | ssid)">Default: `mac:ssid`.</ArgTableRow>
<ArgTableRow arg="radius-mac-caching" typ="alt { radius-mac-caching-disable: enum (disabled) { disabled:0 }
, radius-mac-caching-time: time
 }">如果将该值设置为时间间隔，接入点将在指定时间内缓存 RADIUS MAC 认证响应，并且如果已存在匹配的缓存条目，则不会联系 RADIUS 服务器。值 *disabled* 将禁用缓存，接入点将始终联系 RADIUS 服务器。默认值：`disabled`。</ArgTableRow>
<ArgTableRow arg="group-key-update" typ="time">控制接入点更新组密钥的频率。该密钥用于加密所有广播帧和组播帧。该属性仅对接入点生效。默认值：`5m`。</ArgTableRow>
<ArgTableRow arg="management-protection" typ="enum (allowed | required | disabled) { allowed:0, required:1, disabled:2 }"></ArgTableRow>
<ArgTableRow arg="management-protection-key" typ="string"></ArgTableRow>
</ArgTable>
