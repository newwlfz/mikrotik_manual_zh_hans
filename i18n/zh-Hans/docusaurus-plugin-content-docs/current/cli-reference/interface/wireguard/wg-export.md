---
sidebar_key: "cli-reference/interface/wireguard/wg-export"
sidebar_position: 2
title: "wg-export"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireguard/wg-export
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## interface/wireguard/wg-export 
**类型：** 命令

以标准 WireGuard 配置格式导出所选的 WireGuard 接口及其对等节点。使用 `[find name=...]` 选择接口。导出内容不包含接口 IP 地址、路由或防火墙规则。如需生成可执行的 RouterOS 脚本，请使用常规的 `/interface/wireguard/export` 命令。详见 [WireGuard](../../../virtual-private-networks.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file" typ="file">用于将所选 WireGuard 接口及其对等体导出到的文件名。该文件包含 `[Interface]` 和 `[Peer]` 部分以及私钥；请妥善保管。</ArgTableRow>
</ArgTable>
