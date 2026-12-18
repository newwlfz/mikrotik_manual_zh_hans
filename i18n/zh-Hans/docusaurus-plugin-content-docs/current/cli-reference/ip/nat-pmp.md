---
sidebar_key: "cli-reference/ip/nat-pmp"
title: "nat-pmp"
source: https://manual.mikrotik.com/docs/cli-reference/ip/nat-pmp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T10:49:45.496Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/nat-pmp
**类型：** 设置目录

NAT Port Mapping Protocol（NAT-PMP，[RFC 6886](https://www.rfc-editor.org/rfc/rfc6886)）服务设置。启用后，该服务在 UDP 端口 5351 等待来自内部接口的映射请求，并在 `/ip/service` 中显示为动态 `natpmp` 条目。配置示例见 [NAT-PMP 指南页面](/docs/cli-reference/ip/nat-pmp)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">Enable the NAT-PMP service. Default: no.</ArgTableRow>
</ArgTable>
