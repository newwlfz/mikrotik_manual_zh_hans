---
sidebar_key: "cli-reference/mpls/ldp/neighbor"
sidebar_position: 5
title: "neighbor"
source: https://manual.mikrotik.com/docs/cli-reference/mpls/ldp/neighbor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## mpls/ldp/neighbor
**条件：** !smips
**类型：** 目录

已发现和静态配置的 LDP 邻居。动态邻居无法删除：要重启其会话，请禁用并启用 LDP 实例。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
<ArgTableRow arg="O" typ="operational">指示对端是否正常运行。</ArgTableRow>
<ArgTableRow arg="C" typ="active-connect">指示已选择主动角色，且路由器正在尝试建立会话。</ArgTableRow>
<ArgTableRow arg="W" typ="passive-wait">指示对端是否处于被动角色并正在等待会话初始化。</ArgTableRow>
<ArgTableRow arg="T" typ="throttled">指示会话是否处于节流状态。会话在初始化失败后会被节流，最长节流时间为 120s。</ArgTableRow>
<ArgTableRow arg="t" typ="sending-targeted-hello">是否正在向邻居发送定向 hello 报文。</ArgTableRow>
<ArgTableRow arg="v" typ="vpls">邻居是否用于 LDP 信令的 VPLS 隧道。</ArgTableRow>
<ArgTableRow arg="p" typ="passive">该路由器相对邻居处于被动角色：邻居具有更高的传输地址，并主动发起 TCP 连接。</ArgTableRow>
<ArgTableRow arg="d" typ="on-demand">下游按需标签分发。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="transport" typ="address (flags=46vi)" mandatory="1">远端传输地址。</ArgTableRow>
<ArgTableRow arg="send-targeted" typ="bool" unset="1">指定是否尝试发送定向 hello，用于定向（非直连）LDP 会话。</ArgTableRow>
<ArgTableRow arg="tcp-md5-key" typ="string" unset="1">用于以 [RFC 2385](https://www.rfc-editor.org/rfc/rfc2385) 中所述的 TCP MD5 签名认证与该邻居的 LDP 会话的 TCP 连接的密钥。对于该邻居，此密钥会覆盖 LDP 实例的 [`tcp-md5-key`](/docs/cli-reference/mpls/ldp/docs/cli-reference/mpls/ldp#tcp-md5-key)。会话两端必须使用相同的密钥。留空则使用实例密钥。更改密钥会终止与该邻居的会话。最多 80 个字符。密钥属于敏感信息：`print` 会将其隐藏，`/export` 也不会将其包含在内，除非指定 `show-sensitive`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="peer" typ="object { peer-id: composite { id: ipAddr
, namespace: num
 }
 }">邻居的 LSR-ID 和标签空间。</ArgTableRow>
<ArgTableRow arg="local-transport" typ="address (flags=46)">选定的本地传输地址。</ArgTableRow>
<ArgTableRow arg="addresses" typ="multi { array-id, address: address (flags=46)
 }">邻居上发现的地址列表。</ArgTableRow>
<ArgTableRow arg="path-vector-limit" typ="num"></ArgTableRow>
<ArgTableRow arg="on-demand" typ="bool">下游按需标签分发。</ArgTableRow>
<ArgTableRow arg="used-afi" typ="ubit (ip, ipv6)">使用的传输 AFI。</ArgTableRow>
</ArgTable>
