---
sidebar_key: "cli-reference/caps-man/security"
sidebar_position: 14
title: "security"
source: https://manual.mikrotik.com/docs/cli-reference/caps-man/security
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## caps-man/security
**软件包：** wireless-rep
**类型：** 目录

CAP 接口的安全配置文件。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="authentication-types" typ="ubit (wpa-psk, wpa2-psk, wpa-eap, wpa2-eap)" unset="1">允许的认证类型：`wpa-psk`、`wpa2-psk`、`wpa-eap`、`wpa2-eap`。</ArgTableRow>
<ArgTableRow arg="encryption" typ="ubit (aes-ccm, tkip)" unset="1">单播加密算法：`aes-ccm`、`tkip`。</ArgTableRow>
<ArgTableRow arg="group-encryption" typ="enum (aes-ccm | tkip)" unset="1">广播和组播帧的加密算法：`aes-ccm`、`tkip`。默认：aes-ccm。</ArgTableRow>
<ArgTableRow arg="group-key-update" typ="time">接入点更改组密钥的频率，范围为 30 s 至 1 h。默认：5m。</ArgTableRow>
<ArgTableRow arg="passphrase" typ="string" unset="1">WPA 或 WPA2 预共享密钥。</ArgTableRow>
<ArgTableRow arg="eap-methods" typ="multi { array-id, method: enum (eap-tls | passthrough) { eap-tls:13, passthrough:0xffffffff }
 }" unset="1">
EAP 方法。
- `passthrough`：接入点将认证转发至 RADIUS 服务器。
- `eap-tls`：内置 EAP-TLS。
</ArgTableRow>
<ArgTableRow arg="eap-radius-accounting" typ="bool" unset="1">是否为 EAP 客户端使用 RADIUS 计费。</ArgTableRow>
<ArgTableRow arg="tls-mode" typ="enum (verify-certificate | dont-verify-certificate | no-certificates | verify-certificate-with-crl)">`eap-tls` 的证书检查：`verify-certificate`、`dont-verify-certificate`、`no-certificates`、`verify-certificate-with-crl`。</ArgTableRow>
<ArgTableRow arg="tls-certificate" typ="enum (none) { none:0xffffffff }">当 `tls-mode` 不是 `no-certificates` 时，`eap-tls` 使用的接入点证书。</ArgTableRow>
<ArgTableRow arg="disable-pmkid" typ="bool" unset="1">接入点是否将 PMKID 排除在第一条 EAPOL 消息之外。</ArgTableRow>
</ArgTable>
