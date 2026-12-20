---
title: "文档更新 - 2026 年 10 月 22 日"
date: 2026-10-22T00:00:00.000Z
slug: /changelog-2026-10-22
source: https://manual.mikrotik.com/changelog/changelog-2026-10-22
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:51:29.089Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 10 月 22 日"
---

2026 年 10 月 22 日文档更改摘要。

## 高可用性解决方案 {#high-availability-solutions}

-   **[Multi-chassis Link Aggregation Group](/docs/high-availability-solutions/multi-chassis-link-aggregation-group/)**：新增共享系统 ID 的说明。MLAG 将主节点的系统 ID 同时用于 RSTP 网桥 ID 和双连接 bond 的 LACP 系统 ID。主节点重启时，从节点会将 bond 恢复为自身的 LACP 系统 ID，LACP 对端重新协商该 bond，期间会出现短暂丢包；`mlag-lacp-fallback=no` 可在对等链路断开后保持共享 ID。重启后，`mlag-init-delay` 会使 bond 从属接口保持在 bond 之外，直到 MLAG 系统 ID 完成同步。[`/interface/bridge`](/docs/cli-reference/interface/bridge/) 参考文档介绍了 `mlag-init-delay`（默认 1 分钟）和 `mlag-lacp-fallback`（默认 `yes`）。同时已添加至 7.25 手册。

## 诊断和监控 {#diagnostics--monitoring}

-   **[Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch/)**：恢复了运行需要超出 Netwatch 脚本策略权限的命令的方法：将其放入 `/system/script` 条目，为其配置独立的 `policy` 和 `dont-require-permissions=yes`，并从 Netwatch 脚本通过 `/system/script/run` 调用。保持该脚本简短，并仅授予其所需的策略。

## 管理工具 {#management-tools}

-   **[RoMON](/docs/management-tools/romon/)**：已更正：数据包嗅探器和 Torch 只显示路由器发送的 RoMON 帧（`tx`）。接收到的 RoMON 帧不会出现，即使使用 `mac-protocol=romon` 或 `direction=rx` 也不会显示；要查看两个方向，请在两台路由器之间的设备上捕获，例如通过交换机的镜像端口。

## 开发者指南 {#developer-guides}

-   **[Scripting](/docs/developer-guides/scripting/)**：再次修正了作用域规则：在交互式 CLI 中输入的每一行都有其自己的本地作用域，因此上一行的本地变量在下一行中会读取为空值（类型为 `nothing`）。请将命令写在同一行中，或放入 `{ }` 块中。全局变量示例现在在顶层声明全局变量，提示中也说明了为何在块内声明全局变量会让脚本更难阅读。
