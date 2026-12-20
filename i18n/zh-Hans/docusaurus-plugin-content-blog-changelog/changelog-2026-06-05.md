---
title: "文档更新 - 2026 年 6 月 5 日"
date: 2026-06-05T00:00:00.000Z
slug: /changelog-2026-06-05
source: https://manual.mikrotik.com/changelog/changelog-2026-06-05
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T01:24:14.792Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "文档更新 - 2026 年 6 月 5 日"
---

2026 年 6 月 5 日文档变更摘要。

## CLI Reference

-   **[BGP](/docs/cli-reference/routing/bgp/)**：修复了 `vrf` 参数描述中的语法问题（“connections operates” → “connections operate”），更正了 `input.last-notification` 中的拼写错误（“notificatin” → “notification”），并清理了 `input.affinity` 描述中重复的 HTML。将 `output.no-early-cut` 描述中的 “NPLRI” 修正为 “NLRI”。将 EVPN `rd` 参数中的 “RDs form” 更正为 “RDs from”。
-   **[OSPF](/docs/cli-reference/routing/ospf/interface-template/)**：更正了 `ptp` 接口的默认网络类型描述，将 “point-to-point” 改为正确的 “ptp” 值，并在操作描述中补充了缺失的句点。
-   **[RIP](/docs/cli-reference/routing/rip/instance/)**：修复了 `route-timeout` 和 `update-interval` 之间描述互换的问题——超时描述被错误地分配给了 update-interval 参数。在 `originate-default` 中补充了缺失的句点。
-   **[Routing Filter](/docs/cli-reference/routing/filter/rule/)**：从 `communities` 参数描述中移除了无用的 “ask Google” 注释。
-   **[Router ID](/docs/cli-reference/routing/id/)**：在 Router ID 选择文档中补充了缺失的 `only-static` 选项，该选项仅选择静态配置的地址。
-   **[Fantasy Routing](/docs/cli-reference/routing/fantasy/)**：将 `prefix-length` 参数描述中的拼写错误 “refix length” 修正为 “Prefix length”。
-   **[PIM-SM](/docs/cli-reference/routing/pimsm/)**：将之前位置不当的 `spt-bit` 标志描述整合到正确的 ArgTableRow 中，使其能与其他标志一起正确渲染，而不再作为纯文本孤立显示。

## 开发者指南 {#developer-guides}

-   **[脚本](/docs/developer-guides/scripting/)**：修复了换页转义字符的十六进制值（`\f` 原先被错误列为 `0xFF`，现更正为 `0x0C`）。修复了 `:resolve` 命令示例（`port=` → `server-port=`）。清理了各代码示例中的尾随空白和不一致缩进。
-   **[API](/docs/developer-guides/api/)**：修复了长度编码规范（最大值从 `0x7FFFFFFFFF` 改为 `0xFFFFFFFFF`）。更正了 VLAN 接口查询示例（`type=ether` → `type=vlan`）。将 `.proplist` 文档中的 “high-performance penalty” 修正为 “high performance penalty”。
-   **[REST API](/docs/developer-guides/rest-api/)**：修复了 GET 过滤器示例中的描述过滤条件（“valid addresses” → “dynamic addresses”）。更正了 POST 文档，说明命令词编码在 URL 中（而非请求头中）。修复了 `.proplist` 示例（原先错误地使用了 `_proplist`）。修复了多个示例调用，使其使用 HTTPS，并更正了 LTE 固件升级示例中 `number` → `numbers` 的参数拼写错误。修复了 REST API 索引描述，移除了冗余的 “Developer guides cover” 前缀。
-   **[Python3 API 示例](/docs/developer-guides/api/python3-example/)**：修复了 “Becasue” → “Because” 的拼写错误和 “pasword” → “password” 的拼写错误。修复了参数解析代码中损坏的缩进。

## 容器 {#containers}

-   **[可用应用](/docs/containers/apps/available-apps/)**：新增页面，列出超过 100 个可从 RouterOS App 菜单部署的可用 Container 应用，涵盖家庭自动化、媒体服务器、文件共享、网络监控和开发工具等类别。
-   **[应用](/docs/containers/apps/)**：重新组织了 Containers 目录结构——将已弃用的 `apps.rb` 页面移至 `Apps/` 目录，并删除了一个导致导航冲突的重复 `Containers/` 文件夹。

## 入门 {#getting-started}

-   **[Netinstall](/docs/getting-started/installation-and-upgrade/netinstall/)**：Netinstall 页面从 `getting-started/` 移动到 `getting-started/installation-and-upgrade/` 后，修复了 5 个文件中失效的相对链接和绝对链接。更新了 Configuration Management、RouterOS Licensing、Device Mode 和 5 月 29 日变更日志条目中的入站链接。
