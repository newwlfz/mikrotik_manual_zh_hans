---
sidebar_key: "cli-reference/mpls/ldp"
title: "ldp"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/ldp
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## mpls/ldp 
**条件：** !smips
**类型：** 目录

LDP 实例。实例用于设置 LSR ID、传输地址和地址族。请参阅 [LDP](./ldp.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="lsr-id" typ="ipAddr" unset="1">唯一标签交换路由器的 ID。</ArgTableRow>
<ArgTableRow arg="path-vector-limit" typ="num" unset="1">用于环路检测的最大路径向量限制。与 `loop-detect` 属性配合使用。</ArgTableRow>
<ArgTableRow arg="hop-limit" typ="num" unset="1">用于环路检测的最大跳数限制。与 `loop-detect` 属性配合使用。</ArgTableRow>
<ArgTableRow arg="loop-detect" typ="bool" unset="1">定义是否运行 LSP 环路检测。如果未在所有 LSR 上启用，则无法正常工作。仅应在非 TTL 网络（如 ATM）上使用。</ArgTableRow>
<ArgTableRow arg="use-explicit-null" typ="bool" unset="1">是否为路由器自身的网络分发显式空标签绑定，而不是隐式空标签：IPv4 网络使用标签 0（`expl-null`），IPv6 网络使用标签 2（`expl-null6`）。设置为 `yes` 时，上一跳路由器会保留标签直至到达本路由器（不执行倒数第二跳弹出）。更改后需重启 LDP 实例。</ArgTableRow>
<ArgTableRow arg="distribute-for-default" typ="bool" unset="1">定义是否为默认路由映射标签。</ArgTableRow>
<ArgTableRow arg="transport-addresses" typ="multi { array-id, transport-address: address (flags=46)
 }" unset="1">指定 LDP 会话连接源地址，并将这些地址作为传输地址通告给 LDP 邻居。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum" unset="1">此实例将运行的 VRF 表名称。</ArgTableRow>
<ArgTableRow arg="afi" typ="ubit (ip, ipv6)" unset="1">实例支持的地址族。使用 `ip,ipv6` 和 IPv6 传输地址时，两个均优先使用 IPv6 的邻居将使用 IPv6 会话，并交换 IPv4 和 IPv6 标签。</ArgTableRow>
<ArgTableRow arg="preferred-afi" typ="enum (ip | ipv6)" unset="1">确定优先使用哪种地址族。如果使用了双栈元素，也会在其中设置该值。</ArgTableRow>
<ArgTableRow arg="tcp-md5-key" typ="string" unset="1">用于对实例所有 LDP 会话的 TCP 连接进行身份验证的密钥，采用 [RFC 2385](https://www.rfc-editor.org/rfc/rfc2385) 中所述的 TCP MD5 签名。在 [`/mpls/ldp/neighbor`](./ldp/neighbor.md) 条目上设置的密钥对该邻居优先。会话两端必须使用相同的密钥。留空以禁用身份验证。最多 80 个字符。更改密钥会重启 LDP 实例。密钥属于敏感信息：`print` 会将其隐藏，`/export` 也不会将其导出，除非指定 `show-sensitive`。</ArgTableRow>
</ArgTable>
