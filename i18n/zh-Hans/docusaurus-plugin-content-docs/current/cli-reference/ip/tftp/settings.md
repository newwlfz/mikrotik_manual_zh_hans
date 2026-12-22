---
sidebar_key: "cli-reference/ip/tftp/settings"
sidebar_position: 1
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/ip/tftp/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/tftp/settings
**类型：** 设置目录

TFTP 服务器设置。参阅 [TFTP](../../../system-information-and-utilities.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="max-block-size" typ="enum (512 | 1454 | 4096 | 8192) { 512:512, 1454:1454, 4096:4096, 8192:8192 }">客户端请求块大小时路由器同意的最大块大小（`blksize` 选项）；请求更大值的客户端将获得此大小。未请求的客户端使用 512 字节。取值：`512`、`1454`、`4096`、`8192`。默认：4096。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">TFTP 服务器监听的 VRF。默认：main。</ArgTableRow>
</ArgTable>
