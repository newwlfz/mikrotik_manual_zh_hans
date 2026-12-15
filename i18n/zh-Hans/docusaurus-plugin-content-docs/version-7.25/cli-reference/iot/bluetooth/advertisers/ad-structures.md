---
title: "ad-structures"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/iot/bluetooth/advertisers/ad-structures
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T09:49:17.261Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
---

-----------

## iot/bluetooth/advertisers/ad-structures 
**软件包：** iot
**类型：** 目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1"></ArgTableRow>
<ArgTableRow arg="type" typ="enum (short-local-name | complete-local-name | service-data | manufacturer-data) { short-local-name:8, complete-local-name:9, service-data:22, manufacturer-data:255 }" mandatory="1"></ArgTableRow>
<ArgTableRow arg="data" typ="string" mandatory="1"></ArgTableRow>
</ArgTable>
