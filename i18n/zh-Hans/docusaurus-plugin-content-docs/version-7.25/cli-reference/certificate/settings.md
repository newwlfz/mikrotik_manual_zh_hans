---
title: "settings"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/certificate/settings
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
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
<ArgTableRow arg="current-defaults" typ="ubit (ipsec, wpa-eap, capsman, fetch, sstp, ovpn, mqtt, email, netwatch, radius, container, userman, lora, wiliot, openflow, tr069, dot1x, dns, www, api, reverse-proxy, logging)"></ArgTableRow>
<ArgTableRow arg="crl-download" typ="bool">自动下载和更新 CRL</ArgTableRow>
<ArgTableRow arg="crl-use" typ="bool">在验证信任链时执行 CRL 检查</ArgTableRow>
<ArgTableRow arg="crl-store" typ="enum (system | ram)">CRL 存储位置</ArgTableRow>
</ArgTable>
