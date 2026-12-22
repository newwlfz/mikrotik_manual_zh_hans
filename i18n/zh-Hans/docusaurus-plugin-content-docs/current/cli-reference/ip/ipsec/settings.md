---
sidebar_key: "cli-reference/ip/ipsec/settings"
sidebar_position: 10
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ipsec/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/ipsec/settings
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="xauth-use-radius" typ="bool">是否对 XAuth 用户使用 RADIUS 客户端。该属性仅适用于使用 IKEv1 交换模式的对等体。</ArgTableRow>
<ArgTableRow arg="accounting" typ="bool">是否向 RADIUS 服务器发送 RADIUS 计费请求。使用 EAP Radius（auth-method=eap-radius）或带 XAuth 身份验证方法的预共享密钥（auth-method=pre-shared-key-xauth）时适用。</ArgTableRow>
<ArgTableRow arg="interim-update" typ="time">连续两次 RADIUS 计费 Interim 更新之间的间隔。必须启用计费。</ArgTableRow>
<ArgTableRow arg="ddos-cookie-threshold" typ="num">DDOS cookie 激活阈值。</ArgTableRow>
</ArgTable>
