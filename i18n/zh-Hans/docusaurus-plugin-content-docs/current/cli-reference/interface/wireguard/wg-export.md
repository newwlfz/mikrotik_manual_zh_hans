---
sidebar_key: "cli-reference/interface/wireguard/wg-export"
sidebar_position: 2
title: "wg-export"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireguard/wg-export
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T03:18:34.417Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wireguard/wg-export 
**类型：** 命令

以标准 WireGuard 配置格式导出所选的 WireGuard 接口及其对等节点。使用 `[find name=...]` 选择接口。导出内容不包含接口 IP 地址、路由或防火墙规则。如需生成可执行的 RouterOS 脚本，请使用常规的 `/interface/wireguard/export` 命令。详见 [WireGuard](/docs/virtual-private-networks)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file" typ="file">Name of the file to export the selected WireGuard interface and its peers to. The file contains `[Interface]` and `[Peer]` sections and the private key; store it securely.</ArgTableRow>
</ArgTable>
