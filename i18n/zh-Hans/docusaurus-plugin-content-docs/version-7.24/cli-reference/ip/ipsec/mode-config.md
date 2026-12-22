---
title: "mode-config"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/ip/ipsec/mode-config
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/ipsec/mode-config 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">default</ArgTableRow>
<ArgTableRow arg="R" typ="responder">responder</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1"></ArgTableRow>
<ArgTableRow arg="responder" typ="bool">对端应请求或发送配置</ArgTableRow>
<ArgTableRow arg="system-dns" typ="bool">向对端发送系统 DNS 服务器</ArgTableRow>
<ArgTableRow arg="static-dns" typ="object { address: alt { address4: ipAddr
 }
 }">发送给对端的 DNS 服务器，与 `system-dns` 互斥</ArgTableRow>
<ArgTableRow arg="address" typ="ipAddr"></ArgTableRow>
<ArgTableRow arg="address-pool" typ="enum (none) { none:-1 }">从此地址池中为对端分配一个地址</ArgTableRow>
<ArgTableRow arg="address-prefix-length" typ="num">分配的地址子网掩码</ArgTableRow>
<ArgTableRow arg="split-include" typ="object { subnet: alt { subnet4: ipPrefix
 }
 }">其他受保护的子网</ArgTableRow>
<ArgTableRow arg="split-dns" typ="multi { array-id, dns: string
 }">使用内部服务器解析的 DNS 名称</ArgTableRow>
<ArgTableRow arg="src-address-list" typ="enum ()">要为发起方添加到 srcnat 链的地址列表名称</ArgTableRow>
<ArgTableRow arg="connection-mark" typ="enum ()">为发起方添加到 srcnat 链的 conection-mark</ArgTableRow>
<ArgTableRow arg="use-responder-dns" typ="enum (no | yes | exclusively)">如果发送的 DNS 服务器应由发起方使用</ArgTableRow>
</ArgTable>
