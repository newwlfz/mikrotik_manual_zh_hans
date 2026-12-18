---
sidebar_key: "cli-reference/ip/cloud/back-to-home-file/settings/remove-certificate"
sidebar_position: 1
title: "remove-certificate"
source: https://manual.mikrotik.com/docs/cli-reference/ip/cloud/back-to-home-file/settings/remove-certificate
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T07:17:48.443Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/cloud/back-to-home-file/settings/remove-certificate
**系统能力：** cloud-vpn
**类型：** 命令

从 `/certificate` 中删除 File Share 证书。仅当不存在共享时有效；否则将失败并返回 `cannot remove certificate while file shares active`。下一次共享将申请新证书。参见 [Stop File Share](/docs/network-management/cloud/file-share#stop-file-share)。
