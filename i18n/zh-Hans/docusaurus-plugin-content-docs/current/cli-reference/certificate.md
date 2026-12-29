---
sidebar_key: "cli-reference/certificate"
title: "certificate"
source: https://manual.mikrotik.com/docs/cli-reference/certificate
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

-----------

## certificate
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="K" typ="private-key">private-key</ArgTableRow>
<ArgTableRow arg="L" typ="crl">crl</ArgTableRow>
<ArgTableRow arg="C" typ="smart-card-key">smart-card-key</ArgTableRow>
<ArgTableRow arg="A" typ="authority">authority</ArgTableRow>
<ArgTableRow arg="I" typ="issued">issued</ArgTableRow>
<ArgTableRow arg="R" typ="revoked">revoked</ArgTableRow>
<ArgTableRow arg="E" typ="expired">expired</ArgTableRow>
<ArgTableRow arg="T" typ="trusted">trusted</ArgTableRow>
<ArgTableRow arg="a" typ="acme-managed">acme-managed</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="active" typ="switch"></ArgTableRow>
<ArgTableRow arg="inactive" typ="switch"></ArgTableRow>
<ArgTableRow arg="name" typ="string">存储中证书或模板的名称。</ArgTableRow>
<ArgTableRow arg="pem" typ="string">从粘贴的 PEM 字符串导入证书或未加密私钥</ArgTableRow>
<ArgTableRow arg="trust-store" typ="alt { all: enum (all)
, component: ubit (ipsec, wpa-eap, capsman, fetch, sstp, ovpn, mqtt, email, netwatch, radius, container, userman, lora, wiliot, openflow, tr069, dot1x, dns, www, api, reverse-proxy, logging)
 }">将证书用作受信任机构的服务。默认：`all`。</ArgTableRow>
<ArgTableRow arg="digest-algorithm" typ="enum (md5 | sha1 | sha256 | sha384 | sha512)">证书签名的哈希算法。默认：`sha256`。</ArgTableRow>
<ArgTableRow arg="trusted" typ="bool">服务是否将该证书作为权威机构信任。在路由器上创建的自签名权威机构和导入的证书默认受信任。由路由器上的权威机构签发的证书则不受信任。</ArgTableRow>
<ArgTableRow arg="common-name" typ="string">主题的通用名称（CN）。</ArgTableRow>
<ArgTableRow arg="organization" typ="string">主题的组织（O）。</ArgTableRow>
<ArgTableRow arg="unit" typ="string">主题的组织单位（OU）。</ArgTableRow>
<ArgTableRow arg="locality" typ="string">主题的所在地（L），例如城市。</ArgTableRow>
<ArgTableRow arg="state" typ="string">主题的州或省（ST）。</ArgTableRow>
<ArgTableRow arg="country" typ="string">主题的国家（C），例如 `LV` 这样的两字母代码。</ArgTableRow>
<ArgTableRow arg="subject-alt-name" typ="object { alt-name: composite { type: enum (IP | DNS | email)
, value: alt { ip: alt { ipv6: ip6Addr
, ip: ipAddr
 }
, string: string
 }
 }
 }">主题备用名称，以 `DNS:`、`IP:` 和 `email:` 条目列表表示，例如 `DNS:router.example.com,IP:192.168.88.1`。</ArgTableRow>
<ArgTableRow arg="key-size" typ="enum (secp256r1 | prime256v1 | secp384r1 | secp521r1 | 1024 | 1536 | 2048 | 4096 | 8192) { 1024:1024, 1536:1536, 2048:2048, 4096:4096, 8192:8192 }">RSA 密钥长度（以位为单位），或 EC 密钥的椭圆曲线名称。默认值：`2048`。</ArgTableRow>
<ArgTableRow arg="key-usage" typ="ubit (digital-signature, content-commitment, key-encipherment, data-encipherment, key-agreement, key-cert-sign, crl-sign, encipher-only, decipher-only, tls-server, tls-client, code-sign, email-protect, timestamp, ocsp-sign, dvcs)">密钥的允许用途。默认：`digital-signature,key-encipherment,data-encipherment,key-cert-sign,crl-sign,tls-server,tls-client`。</ArgTableRow>
<ArgTableRow arg="days-valid" typ="num">证书自签发之时起的有效天数。默认：`365`。</ArgTableRow>
</ArgTable>

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="ca-crl-host" typ="string">该机构发布其证书吊销列表的主机。</ArgTableRow>
<ArgTableRow arg="ca" typ="enum">在此路由器上签发该证书的机构。</ArgTableRow>
<ArgTableRow arg="scep-url" typ="string">证书注册来源 SCEP 服务器的 URL。</ArgTableRow>
<ArgTableRow arg="fingerprint" typ="string">证书的 SHA-256 指纹。</ArgTableRow>
<ArgTableRow arg="req-fingerprint" typ="string">SCEP 客户端发送的证书请求的指纹。SCEP 服务器在 `/certificate/scep-server/requests` 中显示相同的值。</ArgTableRow>
<ArgTableRow arg="ca-fingerprint" typ="string">从 SCEP 服务器接收的 CA 证书的指纹。</ArgTableRow>
<ArgTableRow arg="expires-after" typ="time">证书到期前的剩余时间。</ArgTableRow>
<ArgTableRow arg="challenge-password" typ="string">SCEP 服务器的质询密码。</ArgTableRow>
<ArgTableRow arg="domain-names" typ="string">ACME 证书的域名。</ArgTableRow>
<ArgTableRow arg="directory-url" typ="string">ACME 机构的目录 URL。</ArgTableRow>
<ArgTableRow arg="acme-status" typ="string">ACME 客户端的状态。对于已签发的证书，表示下次续期的时间。</ArgTableRow>
<ArgTableRow arg="revoked" typ="date">证书被吊销的时间。</ArgTableRow>
<ArgTableRow arg="status" typ="string">SCEP 客户端的状态。</ArgTableRow>
<ArgTableRow arg="issuer" typ="multi { array-id, issuer: string
 }">签发该证书的颁发机构的主题。</ArgTableRow>
<ArgTableRow arg="key-type" typ="enum (rsa | dsa | ec)">密钥类型。</ArgTableRow>
<ArgTableRow arg="invalid-before" typ="date">有效期开始时间。</ArgTableRow>
<ArgTableRow arg="invalid-after" typ="date">有效期结束时间。</ArgTableRow>
<ArgTableRow arg="serial-number" typ="string">证书的序列号。</ArgTableRow>
<ArgTableRow arg="akid" typ="string">授权密钥标识符：颁发者的主体密钥标识符。</ArgTableRow>
<ArgTableRow arg="skid" typ="string">主体密钥标识符。</ArgTableRow>
</ArgTable>
