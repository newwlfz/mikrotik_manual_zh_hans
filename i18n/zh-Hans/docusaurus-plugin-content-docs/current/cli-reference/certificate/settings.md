---
sidebar_key: "cli-reference/certificate/settings"
sidebar_position: 15
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## certificate/settings
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="builtin-trust-store" typ="alt { all-none: enum (default | all | untrusted)
, component: ubit (ipsec, wpa-eap, capsman, fetch, sstp, ovpn, mqtt, email, netwatch, radius, container, userman, lora, wiliot, openflow, tr069, dot1x, dns, www, api, reverse-proxy, logging)
 }">RouterOS 提供的 CA 证书</ArgTableRow>
<ArgTableRow arg="current-defaults" typ="ubit (ipsec, wpa-eap, capsman, fetch, sstp, ovpn, mqtt, email, netwatch, radius, container, userman, lora, wiliot, openflow, tr069, dot1x, dns, www, api, reverse-proxy, logging)">当 `builtin-trust-store=default` 时使用内置证书颁发机构的服务。</ArgTableRow>
<ArgTableRow arg="crl-download" typ="bool">自动下载和更新 CRL</ArgTableRow>
<ArgTableRow arg="crl-use" typ="bool">验证信任链时执行 CRL 检查</ArgTableRow>
<ArgTableRow arg="crl-store" typ="enum (system | ram)">CRL 存储位置</ArgTableRow>
</ArgTable>
