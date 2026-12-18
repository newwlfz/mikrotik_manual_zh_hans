---
sidebar_key: "cli-reference/interface/wifi/capsman/remote-cap/provision"
sidebar_position: 1
title: "provision"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wifi/capsman/remote-cap/provision
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
---

-----------

## interface/wifi/capsman/remote-cap/provision 
**类型：** 命令

使用当前配置规则重新配置所选 CAPs 的所有射频接口。这些接口会被删除并重新创建：其客户端会重新连接，接口可能获得新的名称和内部 ID，从而使对它们的引用失效，例如网桥端口中的引用。
