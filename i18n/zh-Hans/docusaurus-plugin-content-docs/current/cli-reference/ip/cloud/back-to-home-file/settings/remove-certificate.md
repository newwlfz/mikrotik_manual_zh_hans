---
sidebar_key: "cli-reference/ip/cloud/back-to-home-file/settings/remove-certificate"
sidebar_position: 1
title: "remove-certificate"
source: https://manual.mikrotik.com/docs/cli-reference/ip/cloud/back-to-home-file/settings/remove-certificate
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## ip/cloud/back-to-home-file/settings/remove-certificate
**系统能力：** cloud-vpn
**类型：** 命令

从 `/certificate` 中删除 File Share 证书。仅当不存在共享时有效；否则将失败并返回 `cannot remove certificate while file shares active`。下一次共享将申请新证书。参见 [文件共享](../../../../../network-management/cloud/file-share.md#stop-file-share)。
