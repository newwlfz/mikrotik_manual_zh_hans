---
title: "rsa"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/ipsec/key/rsa
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T14:30:49.030Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
---

-----------

## ip/ipsec/key/rsa 
**类型：** 目录

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="P" typ="private-key">Whether the item contains a private key.</ArgTableRow>
<ArgTableRow arg="R" typ="rsa">Whether the item uses an RSA key.</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">Key name.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-size" typ="num">RSA key size in bits.</ArgTableRow>
</ArgTable>
