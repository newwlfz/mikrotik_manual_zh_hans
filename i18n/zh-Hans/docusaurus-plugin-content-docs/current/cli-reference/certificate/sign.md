---
sidebar_key: "cli-reference/certificate/sign"
sidebar_position: 17
title: "sign"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/sign
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## certificate/sign 
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="ca-crl-host" typ="multi { array-id, host: string
 }">将 CRL URL 添加到已创建的证书</ArgTableRow>
<ArgTableRow arg="ca-on-smart-card" typ="bool">将 CA 的私钥存储在智能卡上</ArgTableRow>
<ArgTableRow arg="ca" typ="enum">颁发者 CA</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="progress" typ="string"></ArgTableRow>
</ArgTable>
