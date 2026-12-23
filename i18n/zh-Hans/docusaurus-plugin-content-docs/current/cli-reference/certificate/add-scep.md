---
sidebar_key: "cli-reference/certificate/add-scep"
sidebar_position: 3
title: "add-scep"
source: https://manual.mikrotik.com/docs/cli-reference/certificate/add-scep
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## certificate/add-scep
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="ca-identity" typ="string"></ArgTableRow>
<ArgTableRow arg="template" typ="enum">用于注册的模板。</ArgTableRow>
<ArgTableRow arg="scep-url" typ="string">SCEP 服务器的 URL。</ArgTableRow>
<ArgTableRow arg="challenge-password" typ="string">在 SCEP 服务器上生成的一次性密码。</ArgTableRow>
<ArgTableRow arg="on-smart-card" typ="bool">如果硬件支持，则将私钥存储在智能卡上</ArgTableRow>
<ArgTableRow arg="refresh" typ="bool">检查证书有效期，如果已过期则刷新</ArgTableRow>
</ArgTable>
