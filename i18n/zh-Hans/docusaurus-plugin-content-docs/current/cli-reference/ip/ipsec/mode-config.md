---
sidebar_key: "cli-reference/ip/ipsec/mode-config"
sidebar_position: 5
title: "mode-config"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ipsec/mode-config
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/ipsec/mode-config 
**类型：** 目录

ISAKMP 和 IKEv2 的配置属性在此菜单中配置。

:::note
并非所有 IKE 实现都支持 `split-include` 选项所提供的多个分离网络。
:::

:::note
若 RouterOS 客户端为发起方，则始终发送 CISCO UNITY 扩展，且 RouterOS 仅支持该扩展中的 split-include。
:::

:::note
Cisco Unity Split DNS 属性（属性类型 28675）和 RFC8598 属性（属性类型 25）均受支持。ROS 仅在作为响应方时响应这些属性。
:::

:::note
不能同时使用 `system-dns` 和 `static-dns`；ROS 仅可使用一个 DNS。
:::

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">是否为默认项。</ArgTableRow>
<ArgTableRow arg="R" typ="responder">该项是否作为响应方。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">mode-config 条目名称。</ArgTableRow>
<ArgTableRow arg="responder" typ="bool">指定该配置作为发起方（客户端）还是响应方（服务器）工作。发起方会向响应方请求 mode-config 参数。</ArgTableRow>
<ArgTableRow arg="system-dns" typ="bool">启用该选项后，DNS 地址将取自 /ip/dns。</ArgTableRow>
<ArgTableRow arg="static-dns" typ="object { address: alt { address4: ipAddr
, address6: ip6Addr
 }
 }">手动指定的 DNS 服务器 IP 地址，用于发送给客户端。</ArgTableRow>
<ArgTableRow arg="address" typ="ipAddr">要分配给对端的地址。</ArgTableRow>
<ArgTableRow arg="address-pool" typ="enum (none) { none:-1 }">从此地址池中为对端分配一个地址</ArgTableRow>
<ArgTableRow arg="address-prefix-length" typ="num">分配的地址子网掩码</ArgTableRow>
<ArgTableRow arg="address6" typ="ip6Prefix">分配给对端的 IPv6 地址</ArgTableRow>
<ArgTableRow arg="address6-pool" typ="enum (none) { none:-1 }">从该地址池中为对端分配一个 IPv6 地址</ArgTableRow>
<ArgTableRow arg="split-include" typ="object { subnet: alt { subnet4: ipPrefix
, subnet6: ip6Prefix
 }
 }">以 CIDR 格式表示的子网列表，这些子网将通过隧道传输。子网会使用 CISCO UNITY 扩展发送到对端。远程对端将创建特定的动态策略。</ArgTableRow>
<ArgTableRow arg="split-dns" typ="multi { array-id, dns: string
 }">将使用 system-dns=yes 或 static-dns= 设置解析的 DNS 名称列表。</ArgTableRow>
<ArgTableRow arg="src-address-list" typ="enum ()">指定地址列表将生成动态源 NAT 规则。该参数仅在 responder=no 时可用。带 NAT 的 roadWarrior 客户端</ArgTableRow>
<ArgTableRow arg="connection-mark" typ="enum ()">为发起方添加到 srcnat 链的 conection-mark</ArgTableRow>
<ArgTableRow arg="use-responder-dns" typ="enum (no | yes | exclusively)">如果发送的 DNS 服务器应由发起方使用</ArgTableRow>
</ArgTable>
