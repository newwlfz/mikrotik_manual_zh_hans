---
title: "remove-certificate"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/cloud/back-to-home-file/settings/remove-certificate
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T12:36:08.961Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

-----------

## ip/cloud/back-to-home-file/settings/remove-certificate
**系统能力：** cloud-vpn
**类型：** 命令

从 `/certificate` 中删除 File Share 证书。仅当不存在共享时有效；否则将失败并返回 `cannot remove certificate while file shares active`。下一次共享将申请新证书。参见 [Stop File Share](/docs/network-management/cloud/file-share#stop-file-share)。
