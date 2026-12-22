---
sidebar_key: "cli-reference/interface/wireguard/peers/show-client-config"
sidebar_position: 1
title: "show-client-config"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireguard/peers/show-client-config
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/wireguard/peers/show-client-config

**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file" typ="file">用于保存客户端配置的文件名。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="conf" typ="string">客户端配置文本。</ArgTableRow>
<ArgTableRow arg="qr" typ="pic">根据客户端配置生成的二维码，便于在移动设备上设置对等端。</ArgTableRow>
</ArgTable>
