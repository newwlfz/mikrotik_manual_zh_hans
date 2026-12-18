---
sidebar_key: "cli-reference/cmr/client/forget"
sidebar_position: 1
title: "forget"
source: https://manual.mikrotik.com/docs/cli-reference/cmr/client/forget
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
---

-----------

## cmr/client/forget
**条件：** !smips
**类型：** Command

在客户端上清除配对信息。客户端会保持与 CMR 服务器的连接，并等待新的配对；服务器仍保留对该设备的批准。要撤销该设备，请在服务器上的 `/cmr/device` 中将其移除。
