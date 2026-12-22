---
sidebar_key: "cli-reference/user-manager/user/group"
sidebar_position: 3
title: "group"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/user/group
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/user/group 
**软件包：** userman-5
**类型：** 目录

用户组。组用于设置允许的认证方法及其用户的属性。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">内置组。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">组的名称。</ArgTableRow>
<ArgTableRow arg="allowed-auth-methods" typ="ubit (pap, chap, mschap1, mschap2, eap-tls, eap-mschap2, eap-ttls-pap, eap-ttls-chap, eap-ttls-mschap1, eap-ttls-mschap2, eap-peap-mschap2)"></ArgTableRow>
<ArgTableRow arg="offered-eap-methods" typ="ubit (tls, ttls, peap, mschap2)"></ArgTableRow>
<ArgTableRow arg="outer-auths" typ="ubit (pap, chap, mschap1, mschap2, eap-tls, eap-ttls, eap-peap, eap-mschap2)" deprecated="1">允许的认证方法：`pap`、`chap`、`mschap1`、`mschap2`、`eap-tls`、`eap-ttls`、`eap-peap`、`eap-mschap2`。新组不包含任何方法，在设置方法之前，其用户无法登录。</ArgTableRow>
<ArgTableRow arg="inner-auths" typ="ubit (ttls-pap, ttls-chap, ttls-mschap1, ttls-mschap2, peap-mschap2)" deprecated="1">EAP-TTLS 或 EAP-PEAP 隧道内允许的方法：`ttls-pap`、`ttls-chap`、`ttls-mschap1`、`ttls-mschap2`、`peap-mschap2`。</ArgTableRow>
<ArgTableRow arg="attributes" typ="object { attribute-value: super { attribute: enum
, [value] :string
 }
 }">在 Access-Accept 中为该组用户发送的属性，格式为 `Name:value`，以逗号分隔。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-name" typ="string">内置组的原始名称。</ArgTableRow>
</ArgTable>
