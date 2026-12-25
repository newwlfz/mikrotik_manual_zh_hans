---
title: "provisioning"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/wifi/provisioning
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## interface/wifi/provisioning
**类型：** 目录

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="radio-mac" typ="macAddr" unset="1"></ArgTableRow>
<ArgTableRow arg="identity-regexp" typ="string" unset="1"></ArgTableRow>
<ArgTableRow arg="common-name-regexp" typ="string" unset="1"></ArgTableRow>
<ArgTableRow arg="address-ranges" typ="object { address-range: super { address-range-start: address (flags=46)
, [address-range-end] -address (flags=46)
 }
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="supported-bands" typ="multi { array-id, supported-band: enum ()
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="supported-hw-caps" typ="multi { array-id, supported-hw-cap: enum ()
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="action" typ="enum (none | create-enabled | create-disabled | create-dynamic-enabled | use-network-config)" mandatory="1"></ArgTableRow>
<ArgTableRow arg="master-configuration" typ="enum" unset="1"></ArgTableRow>
<ArgTableRow arg="slave-configurations" typ="multi { array-id, slave-configuration: enum
 }" unset="1"></ArgTableRow>
<ArgTableRow arg="multi-link-mode" typ="enum (auto | disabled | master | all)" unset="1"></ArgTableRow>
<ArgTableRow arg="name-format" typ="string"></ArgTableRow>
<ArgTableRow arg="slave-name-format" typ="string"></ArgTableRow>
</ArgTable>
