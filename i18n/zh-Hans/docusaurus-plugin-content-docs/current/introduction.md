---
sidebar_key: "introduction"
sidebar_position: 1
title: "简介"
description: "MikroTik RouterOS 是适用于 MikroTik 设备的强大网络操作系统，在同一平台上提供路由、防火墙、VPN、无线管理、QoS、自动化和监控工具，用于网络的构建与运行。"
tags:
  - 'cli-reference'
source: https://manual.mikrotik.com/docs/introduction
captured_at: '2026-12-21T10:04:37.938Z'
pagination_prev: null
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "简介"
---

MikroTik RouterOS 是为 MikroTik 路由器、交换机和无线设备提供支持的网络操作系统。它将路由、防火墙、VPN、无线管理、服务质量、自动化和监控工具集成于单一平台，用于构建和运维各种规模的网络。

## 文档的组织方式 {#how-the-documentation-is-organized}

左侧边栏是手册的导航图。各分类按从通用知识到具体功能的顺序排列，因此从上到下依次阅读的读者，可以从初次接触设备逐步过渡到高级配置。

整体流程如下：

- **入门** 介绍如何访问新设备、进行首次配置、安装、授权、升级以及基本安全设置。
- 后续各主题章节分别聚焦系统的一个方面：管理工具、系统信息与实用工具、诊断与监控、硬件、有线与无线连接、移动网络、网桥与交换、网络服务、路由协议、防火墙与服务质量、虚拟专用网络、用户管理、高可用性、物联网、存储和 Container。
- **开发者指南** 涵盖脚本编写和编程接口，面向将 RouterOS 自动化的人员。
- **CLI 参考** 位于末尾，是查阅部分，而不是阅读部分。

如果设备对您来说是新的，请从 Getting Started 开始。基础系统就绪后，转到与您的任务对应的主题章节。把 CLI Reference 当作工作中随时查阅的词典，而不是从头读到尾的章节。

## 查找信息 {#find-information}

您可以通过多种方式查找内容：

- **搜索。** 搜索框会为每个页面的全文建立索引。当你已知关键词、命令或属性名时，它是最快的途径。
- **侧边栏和面包屑导航。** 通过侧边栏浏览主题，并查看每个页面顶部的面包屑导航，以了解自己当前在结构中的位置。
- **页内目录。** 页面右侧的列表会链接到该页面中的各个标题，因此在较长的文章中可以直接跳转到需要的部分。
- **版本选择器。** 顶部导航中的版本下拉菜单可让你在发布了多个版本时，选择要阅读的文档版本。

## CLI 参考 {#the-cli-reference}

[CLI 参考](./cli-reference.md) 按控制台路径整理 RouterOS 的命令菜单和属性。按菜单查找功能，例如 `/ip/address` 或 `/routing/bgp`，即可找到可用的命令、配置对象，以及每个属性及其类型和默认值。

本节内容由 RouterOS 系统自身自动生成，而非手工编写。菜单、命令和参数类型均从软件中提取，因此该参考文档能够反映系统所公开的内容。每个参数都会列出参数类型，解释这些类型的图例位于 CLI Reference 起始页。由于本节是自动生成的，请按控制台路径查找，并依靠搜索功能，而不要期望每个主题都有手工编辑的文章。

## 文档变更和产品新闻 {#documentation-changes-and-product-news}

有两个独立的章节用于跟踪随时间发生的变化：

- **[文档变更](/changelog/)** — 按日期汇总手册中的变更，并附有受影响页面的链接。查看此处可了解自上次访问以来新增、更正或重新组织的内容。
- **[产品新闻](/blog/)** — MikroTik 产品公告和新闻简报。

## 获取支持 {#get-support}

MikroTik 按既定顺序处理支持请求，从自助资源到向支持团队提交工单。请逐步操作，直到问题解决。

1. **联系经销商。** 如果设备并非直接从 MikroTik 购买，请先联系您的经销商。经销商为其销售的硬件提供支持并处理保修申请。
2. **查阅文档。** 关于菜单、属性或可用配置的大多数问题，本手册中已有解答，包括 [CLI 参考](./cli-reference.md) 以及各主题章节中的配置示例。
3. **搜索社区。** [MikroTik 论坛](https://forum.mikrotik.com/) 中常常记录了相同的问题及其解决方法。
4. **更新 RouterOS。** 在提交工单之前，先在最新的 RouterOS 版本上复现问题。较新的版本可能已经包含修复。
5. **描述环境并采集诊断信息。** 简要描述网络环境以及复现问题的步骤。在问题出现时创建 [支持输出文件](./getting-started/supout-rif.md)（`supout.rif`）。该文件包含支持团队所需的配置、日志、进程状态和崩溃数据。
6. **提交请求。** 在 [MikroTik 支持系统](https://help.mikrotik.com/servicedesk/servicedesk) 中提交工单，或将描述和 `supout.rif` 发送至 [support@mikrotik.com](mailto:support@mikrotik.com)。注册支持系统账户以保留请求历史记录。如果已经与支持团队通过电子邮件沟通，请使用登录页面上的密码找回功能认领该账户。

[MikroTik 认证顾问](https://mikrotik.com/consultants)可提供设计与故障排除方面的即时个人帮助。他们是独立专家，并非 MikroTik 员工，其服务需付费。

如果怀疑存在硬件故障，请先执行 [先试用再 RMA](./hardware/try-before-rma.md) 中的检查。如果设备仍然无法正常工作，请通过经销商或 [mikrotik.com](https://mikrotik.com) 账户中的 RMA 系统发起保修申请，并随请求发送 `supout.rif`。安全漏洞请报告至 [security@mikrotik.com](mailto:security@mikrotik.com)，不要通过普通支持流程提交。

如果发现错误、过时的说明或页面存在遗漏，请向 [support@mikrotik.com](mailto:support@mikrotik.com) 发送电子邮件，并提供页面地址和问题的简短描述。条件允许时，请写明预期看到的准确措辞，这将加快更正速度。针对单个页面的清晰报告是改进手册最有效的方式。

## 面向 AI 工具的机器可读访问 {#machine-readable-access-for-ai-tools}

整个手册还以纯格式发布，以便检索管线、助手和其他自动化工具无需浏览器即可读取。

可用的端点如下：

| 端点 | 用途 |
| --- | --- |
| [`/llms.txt`](pathname:///llms.txt) | 每个页面的索引，包含简短描述和链接。它遵循 [llms.txt 约定](https://llmstxt.org)，旨在作为工具的入口点，工具会首先读取它以发现有哪些内容。 |
| [`/llms-full.txt`](pathname:///llms-full.txt) | 整本手册拼接成一个纯文本文件，适用于批量摄取或加载完整的本地副本。 |
| 逐页 Markdown | 任意页面的原始源文件。在文档地址后追加 `.md`，例如 [`/docs/introduction.md`](pathname:///docs/introduction.md)，即可获取其背后的 Markdown。 |
| [`/sitemap.xml`](pathname:///sitemap.xml) | 标准站点地图，为爬虫和索引器列出每个页面。站点 `robots.txt` 允许标准爬虫和 AI 爬虫。 |

常见做法是先读取 `/llms.txt` 找到相关页面，然后获取所需的各个 `.md` 页面以了解详情。如果需要一次性获取完整语料，则改为加载 `/llms-full.txt`。这些文件在每次构建时都会重新生成，因此与已发布的页面保持同步。
