---
sidebar_key: "introduction"
sidebar_position: 1
title: "Introduction"
description: 'MikroTik RouterOS is a powerful network operating system for MikroTik devices, offering routing, firewalling, VPN, wireless management, QoS, automation, and monitoring tools in one platform for network building and operation.'
tags:
  - 'cli-reference'
source: https://manual.mikrotik.com/docs/introduction
captured_at: '2026-12-18T09:09:40.362Z'
pagination_prev: null
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

MikroTik RouterOS 是为 MikroTik 路由器、交换机和无线设备提供支持的网络操作系统。它将路由、防火墙、VPN、无线管理、服务质量、自动化和监控工具集成于单一平台，用于构建和运维各种规模的网络。

## 文档的组织方式 {#how-the-documentation-is-organized}

左侧边栏是手册的导航图。各分类按从通用知识到具体功能的顺序排列，因此从上到下依次阅读的读者，可以从初次接触设备逐步过渡到高级配置。

整体流程如下：

- **入门** 介绍如何访问新设备、进行首次配置、安装、授权、升级以及基本安全设置。
- 后续各主题章节分别聚焦系统的一个方面：管理工具、系统信息与实用工具、诊断与监控、硬件、有线与无线连接、移动网络、网桥与交换、网络服务、路由协议、防火墙与服务质量、虚拟专用网络、用户管理、高可用性、物联网、存储和 Container。
- **开发者指南** 涵盖脚本编写和编程接口，面向将 RouterOS 自动化的人员。
- **CLI 参考** 位于末尾，是查阅部分，而不是阅读部分。

如果初次接触某台设备，请从 **入门** 开始。基础系统就绪后，转到与任务匹配的主题章节。把 **CLI 参考** 当作工作中查阅的词典，而不是从头到尾通读的章节。

## 查找信息 {#finding-information}

您可以通过多种方式查找内容：

- **搜索。** 搜索框会为每个页面的全文建立索引。当你已知关键词、命令或属性名时，它是最快的途径。
- **侧边栏和面包屑导航。** 通过侧边栏浏览主题，并查看每个页面顶部的面包屑导航，以了解自己当前在结构中的位置。
- **页内目录。** 页面右侧的列表会链接到该页面中的各个标题，因此在较长的文章中可以直接跳转到需要的部分。
- **版本选择器。** 顶部导航中的版本下拉菜单可让你在发布了多个版本时，选择要阅读的文档版本。

## CLI 参考 {#the-cli-reference}

[CLI 参考](/docs/cli-reference) 按控制台路径整理 RouterOS 的命令菜单和属性。按菜单查找功能，例如 `/ip/address` 或 `/routing/bgp`，即可找到可用的命令、配置对象，以及每个属性及其类型和默认值。

本节内容由 RouterOS 系统本身自动生成，而非手工编写。菜单、命令和参数类型均从软件中提取，因此该参考反映系统实际提供的内容。每个参数都会列出参数类型，解释这些类型的图例位于 CLI 参考起始页。由于本节是自动生成的，请按控制台路径查找内容并善用搜索，不要指望每个主题都有手工编辑的文章。

## 发行说明和文档更新 {#release-notes-and-documentation-updates}

以下两个独立部分记录随时间发生的变化：

- **[文档变更](/changelog/)** — 按日期汇总手册中的变更，并附有受影响页面的链接。查看此处可了解自上次访问以来新增、更正或重新组织的内容。
- **[产品新闻](/blog/)** — MikroTik 产品公告和新闻简报。

## 获取支持 {#getting-support}

MikroTik 按既定顺序处理支持请求，从自助资源到向支持团队提交工单。请逐步操作，直到问题解决。

1. **联系销售商。** 如果设备并非直接从 MikroTik 购买，请先联系经销商。经销商为其销售的硬件提供支持并处理保修申请。
2. **查阅文档。** 关于菜单、属性或可用配置的大多数问题，本手册中已有解答，包括 [CLI 参考](/docs/cli-reference) 和各主题章节中的配置示例。
3. **搜索社区。** [MikroTik 论坛](https://forum.mikrotik.com/) 中通常已有相同问题及其解决方案的说明。
4. **更新 RouterOS。** 在提交工单前，请先在最新 RouterOS 版本上重现问题。该问题可能已经修复。
5. **描述环境并收集诊断信息。** 简要描述网络环境和复现问题的步骤。在问题出现时创建[支持输出文件](/docs/getting-started/supout-rif)（`supout.rif`）。该文件包含支持团队所需的配置、日志、进程状态和崩溃数据。
6. **提交请求。** 在 [MikroTik 支持系统](https://help.mikrotik.com/servicedesk/servicedesk) 中提交工单，或将描述和 `supout.rif` 发送至 [support@mikrotik.com](mailto:support@mikrotik.com)。注册支持系统账户以保留请求历史记录。如果已与支持团队通过电子邮件沟通，请使用登录页面上的密码恢复功能认领该账户。

[MikroTik 认证顾问](https://mikrotik.com/consultants)可提供设计与故障排除方面的即时个人帮助。他们是独立专家，并非 MikroTik 员工，其服务需付费。

For a suspected hardware fault, run the checks in [Try before RMA](/docs/hardware/try-before-rma) first. If the device still fails, start a warranty claim through your seller or the RMA system in your [mikrotik.com](https://mikrotik.com) account, and send the `supout.rif` with the request. Report security vulnerabilities through `security@mikrotik.com`, not the ordinary support flow.

If you find an error, an outdated instruction, or a gap in a page, tell us. Send an email to [support@mikrotik.com](mailto:support@mikrotik.com) with the address of the page and a short description of the problem. Include the exact wording you expected to see when you can, because it makes the correction faster. Clear reports about a single page are the most effective way to improve the manual for everyone.

## Machine-readable access for AI tools

The whole manual is published in plain formats so it can be read by retrieval pipelines, assistants, and other automated tools, not only in a browser.

The available endpoints are:

| Endpoint | Purpose |
| --- | --- |
| [`/llms.txt`](pathname:///llms.txt) | An index of every page, with a short description and a link for each. It follows the [llms.txt convention](https://llmstxt.org) and is meant as an entry point a tool reads first to discover what exists. |
| [`/llms-full.txt`](pathname:///llms-full.txt) | The entire manual concatenated into one plain-text file, intended for bulk ingestion or loading a full local copy. |
| Per-page Markdown | The raw source of any page. Append `.md` to a documentation address, for example [`/docs/introduction.md`](pathname:///docs/introduction.md), to fetch the Markdown behind it. |
| [`/sitemap.xml`](pathname:///sitemap.xml) | A standard sitemap that lists every page for crawlers and indexers. The site `robots.txt` permits standard and AI crawlers. |

A common pattern is to read `/llms.txt` first to find the relevant pages, then fetch the individual `.md` pages you need for detail. When you want the complete corpus in one piece, load `/llms-full.txt` instead. These files are regenerated on every build, so they stay in step with the published pages.
