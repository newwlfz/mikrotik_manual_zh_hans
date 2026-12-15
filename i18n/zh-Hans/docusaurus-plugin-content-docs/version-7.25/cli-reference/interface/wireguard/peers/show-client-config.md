---
title: "show-client-config"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/wireguard/peers/show-client-config
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T07:19:47.410Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## interface/wireguard/peers/show-client-config 
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file" typ="file">Name of the file to save the client configuration to.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="conf" typ="string">The client configuration text.</ArgTableRow>
<ArgTableRow arg="qr" typ="pic">QR code generated from the client configuration for easier peer setup on a mobile device.</ArgTableRow>
</ArgTable>
