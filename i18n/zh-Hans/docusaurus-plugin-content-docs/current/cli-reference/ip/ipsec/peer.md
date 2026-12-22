---
sidebar_key: "cli-reference/ip/ipsec/peer"
sidebar_position: 6
title: "peer"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ipsec/peer
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/ipsec/peer
**类型：** 目录

对等体配置设置用于在 IKE 守护进程之间建立连接。此连接随后用于协商 SA 的密钥和算法。交换模式是两个对等体之间的唯一标识符，即只要使用不同的 exchange-mode，就可存在多个具有相同 remote-address 的对等体配置。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">该项是否为动态创建。</ArgTableRow>
<ArgTableRow arg="R" typ="responder">该对等端是否仅作为响应方（侦听传入请求）而不发起连接。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">对等体名称。</ArgTableRow>
<ArgTableRow arg="address" typ="alt { prefix6: ip6Prefix
, prefix4: ipPrefix
, dns: string
 }">对等端的远程地址。如果远程对等端的地址与该前缀匹配，则使用该对等端配置进行身份验证和 Phase 1 建立。如果多个对等端地址与多个配置条目匹配，则将使用最具体的一个（即网络掩码最大的那个）。</ArgTableRow>
<ArgTableRow arg="local-address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }">用于连接的本地地址。</ArgTableRow>
<ArgTableRow arg="passive" typ="bool">被动对端不会发起连接。启用被动模式还表示对端是 xauth 响应方，禁用被动模式则表示对端是 xauth 发起方。</ArgTableRow>
<ArgTableRow arg="port" typ="num">当远程对端使用非默认端口时，用于（路由器作为发起方时）连接到远程对端的通信端口。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">要使用的 IPsec 配置文件。</ArgTableRow>
<ArgTableRow arg="exchange-mode" typ="enum (main | aggressive | ike2)">ISAKMP 阶段 1 交换模式依据 [RFC 2408](https://datatracker.ietf.org/doc/html/rfc2408#section-4.1)。`main` 模式放宽了 [rfc2409 第 5.4 节](https://datatracker.ietf.org/doc/html/rfc2409#section-5.4)，允许在 `main` 模式下使用预共享密钥认证。`ike2` 模式启用 Ikev2 [RFC 7296](https://datatracker.ietf.org/doc/html/rfc7296)。
IKEv2 忽略的参数：`proposal-check`、`compatibility-options`、`lifebytes`、`dpd-maximum-failures`、`nat-traversal`。</ArgTableRow>
<ArgTableRow arg="send-initial-contact" typ="bool">指定是发送“初始联系”IKE 数据包，还是等待对端；该数据包应触发删除当前源地址的旧对端 SA。通常在 road warrior 部署中，客户端是发起方，因此该参数应设置为 no。若 ikev1 启用了 modecfg 或 xauth，则不发送初始联系。</ArgTableRow>
<ArgTableRow arg="ppk-secret" typ="string">当此对等端没有一次性密钥/psk 时使用的静态 PPK 密钥，其 ID 为 "static-ppk-secret"；请确保该密钥具有 256 位熵。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="current-address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }">对端的当前远程地址。</ArgTableRow>
</ArgTable>
