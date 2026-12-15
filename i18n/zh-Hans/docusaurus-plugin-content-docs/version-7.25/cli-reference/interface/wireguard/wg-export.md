---
title: "wg-export"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/wireguard/wg-export
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T07:19:47.410Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## interface/wireguard/wg-export 
**类型：** 命令

以标准 WireGuard 配置格式导出所选的 WireGuard 接口及其对等节点。使用 `[find name=...]` 选择接口。导出内容不包含接口 IP 地址、路由或防火墙规则。如需生成可执行的 RouterOS 脚本，请使用常规的 `/interface/wireguard/export` 命令。详见 [WireGuard](/docs/virtual-private-networks/wireguard)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file" typ="file">Name of the file to export the selected WireGuard interface and its peers to. The file contains `[Interface]` and `[Peer]` sections and the private key; store it securely.</ArgTableRow>
</ArgTable>
