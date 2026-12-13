---
title: "Introduction"
description: 'MikroTik RouterOS is a powerful network operating system for MikroTik devices, offering routing, firewalling, VPN, wireless management, QoS, automation, and monitoring tools in one platform for network building and operation.'
tags:
  - 'cli-reference'
source: https://manual.mikrotik.com/docs/7.24/introduction
captured_at: '2026-12-12T06:36:03.410Z'
pagination_prev: null
translated_at: "2026-12-13T18:00:20.659Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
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

- **Search.** The search box indexes the full text of every page. It is the fastest route when you know a keyword, a command, or a property name.
- **Sidebar and breadcrumbs.** Browse the sidebar to explore a topic, and read the breadcrumb trail at the top of each page to see where you are in the structure.
- **In-page contents.** The list on the right side of a page links to the headings on that page, so you can jump straight to the part you need on longer articles.
- **Version selector.** The version dropdown in the top navigation lets you choose which release of the documentation to read when more than one version is published.

## The CLI Reference

The [CLI Reference](/docs/cli-reference) documents RouterOS command menus and properties by console path. Look up a feature by its menu, for example `/ip/address` or `/routing/bgp`, to find the available commands, the configuration objects, and every property with its type and default.

This section is generated automatically from the RouterOS system itself rather than written by hand. The menus, commands, and argument types are extracted from the software, so the reference tracks what the system actually exposes. Each parameter lists an argument type, and the legend that explains those types is on the CLI Reference start page. Because the section is generated, look things up by console path and rely on search instead of expecting a hand-edited article for every topic.

## Release notes and documentation updates

Two separate sections track how things change over time:

- **[Docs Changes](/changelog/)** — dated summaries of what changed in the manual, with links to the affected pages. Check here to see what was added, corrected, or reorganized since your last visit.
- **[Product news](/blog/)** — MikroTik product announcements and newsletters.

## Reporting mistakes and suggesting improvements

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
