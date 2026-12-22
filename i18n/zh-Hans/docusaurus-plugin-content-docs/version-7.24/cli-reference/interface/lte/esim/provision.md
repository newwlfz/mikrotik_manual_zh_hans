---
title: "provision"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/lte/esim/provision
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/lte/esim/provision
**条件**： !smips
**类型**： 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum"></ArgTableRow>
<ArgTableRow arg="activation-code" typ="string">配置文件激活码。示例：LPA:1$server.example.io$ABCD10EFGHI5KL6M</ArgTableRow>
<ArgTableRow arg="activate" typ="bool">在新建配置文件完成开通后激活该配置文件（默认：yes）</ArgTableRow>
<ArgTableRow arg="sm-dp-plus" typ="string">SM-DP+ 服务器主机名。示例：sm-dp-plus=server.example.io</ArgTableRow>
<ArgTableRow arg="matching-id" typ="string">激活码令牌。示例：matching-id=ABCD10EFGHI5KL6M</ArgTableRow>
<ArgTableRow arg="confirmation-code" typ="string">由运营商提供的可选代码</ArgTableRow>
<ArgTableRow arg="sm-dp-plus-oid" typ="string">由运营商提供的可选 SM-DP+</ArgTableRow>
<ArgTableRow arg="force-confirmation" typ="bool">不会请求确认</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="iccid" typ="string"></ArgTableRow>
<ArgTableRow arg="spn" typ="string"></ArgTableRow>
<ArgTableRow arg="name" typ="string"></ArgTableRow>
<ArgTableRow arg="status" typ="string"></ArgTableRow>
</ArgTable>
