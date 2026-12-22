---
title: "nat-pmp"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/nat-pmp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/nat-pmp
**类型：** 设置目录

NAT Port Mapping Protocol（NAT-PMP，[RFC 6886](https://www.rfc-editor.org/rfc/rfc6886)）服务设置。启用后，该服务在 UDP 端口 5351 等待来自内部接口的映射请求，并在 `/ip/service` 中显示为动态 `natpmp` 条目。配置示例见 [NAT-PMP 指南页面](../../firewall-and-quality-of-service/nat-pmp.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">启用 NAT-PMP 服务。默认：否。</ArgTableRow>
</ArgTable>
