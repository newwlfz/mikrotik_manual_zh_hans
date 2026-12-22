---
sidebar_key: "cli-reference/ip/tftp/settings"
sidebar_position: 1
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/ip/tftp/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
---

-----------

## ip/tftp/settings
**类型：** 设置目录

TFTP 服务器设置。参阅 [TFTP](../../../system-information-and-utilities.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="max-block-size" typ="enum (512 | 1454 | 4096 | 8192) { 512:512, 1454:1454, 4096:4096, 8192:8192 }">Largest block size the router agrees to when a client asks for one (the `blksize` option); a client that asks for more gets this size. Clients that do not ask use 512 bytes. Values: `512`, `1454`, `4096`, `8192`. Default: 4096.</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum">VRF the TFTP server listens in. Default: main.</ArgTableRow>
</ArgTable>
