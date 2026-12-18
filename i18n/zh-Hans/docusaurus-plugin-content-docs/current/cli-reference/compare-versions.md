---
sidebar_key: "cli-reference/compare-versions"
sidebar_position: 0
title: "CLI 参考版本对比"
sidebar_label: "CLI 参考版本对比"
description: "比较两个 RouterOS CLI 参考版本之间的参数。"
source: https://manual.mikrotik.com/docs/cli-reference/compare-versions
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T10:49:45.496Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterOS 的每次发布都会带来一份新的 CLI 参考：随着功能演进，命令和参数会被添加、重命名和移除。请在下方选择两个版本，以查看它们之间新增和移除了哪些参数。

import CliCompare from '@site/src/components/CliCompare';

<CliCompare />

## 比较的工作原理 {#how-the-comparison-works}

- 数据由本仓库中的版本化 CLI 参考页面生成（`versioned_docs/version-*/cli-reference`），因此它反映的是已发布的页面，而不是 RouterOS 源代码本身。
- **参数**是命令或菜单的参数，包括只读参数。**标志**是项目属性，例如 `disabled`、`running` 和 `invalid`。
- 当某个命令或菜单的整个页面在另一版本中缺失时，该命令或菜单会列在 *新增命令* 或 *移除命令* 下。
- 目录页面（例如 `ip/firewall`）会列出该菜单中每个条目的参数，因此其中被移除的参数实际上可能已移至子菜单页面。
