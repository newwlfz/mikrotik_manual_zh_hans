---
title: "简介"
description: "MikroTik RouterOS 是适用于 MikroTik 设备的强大网络操作系统，在同一平台上提供路由、防火墙、VPN、无线管理、QoS、自动化和监控工具，用于网络的构建与运行。"
tags:
  - 'cli-reference'
source: https://manual.mikrotik.com/docs/7.25/introduction
captured_at: '2026-12-12T06:33:11.813Z'
pagination_prev: null
sidebar_label: "简介"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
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

[CLI 参考](./cli-reference.md) 按控制台路径整理 RouterOS 的命令菜单和属性。按菜单查找功能，例如 `/ip/address` 或 `/routing/bgp`，即可找到可用的命令、配置对象，以及每个属性及其类型和默认值。

本节内容由 RouterOS 系统本身自动生成，而非手工编写。菜单、命令和参数类型均从软件中提取，因此该参考反映系统实际提供的内容。每个参数都会列出参数类型，解释这些类型的图例位于 CLI 参考起始页。由于本节是自动生成的，请按控制台路径查找内容并善用搜索，不要指望每个主题都有手工编辑的文章。

## 发行说明和文档更新 {#release-notes-and-documentation-updates}

以下两个独立部分记录随时间发生的变化：

- **[文档变更](/changelog/)** — 按日期汇总手册中的变更，并附有受影响页面的链接。查看此处可了解自上次访问以来新增、更正或重新组织的内容。
- **[产品新闻](/blog/)** — MikroTik 产品公告和新闻简报。

## 报告错误并提出改进建议 {#reporting-mistakes-and-suggesting-improvements}

如果发现错误、过时的说明或页面缺失，请告知我们。请将页面地址和问题的简要描述通过电子邮件发送至 [support@mikrotik.com](mailto:support@mikrotik.com)。如有可能，请附上你期望看到的确切措辞，这样可以更快完成更正。针对单个页面的清晰报告，是改善所有人使用体验最有效的方式。

## 面向 AI 工具的机器可读访问 {#machine-readable-access-for-ai-tools}

整本手册以纯文本格式发布，因此不仅可以在浏览器中阅读，还可以供检索流水线、助手和其他自动化工具读取。

可用的端点如下：

| 端点 | 用途 |
| --- | --- |
| [`/llms.txt`](pathname:///llms.txt) | 每个页面的索引，包含简短描述和链接。它遵循 [llms.txt 约定](https://llmstxt.org)，旨在作为工具的入口点，工具会首先读取它以发现有哪些内容。 |
| [`/llms-full.txt`](pathname:///llms-full.txt) | 整本手册拼接成一个纯文本文件，适用于批量摄取或加载完整的本地副本。 |
| 逐页 Markdown | 任意页面的原始源文件。在文档地址后追加 `.md`，例如 [`/docs/introduction.md`](pathname:///docs/introduction.md)，即可获取其背后的 Markdown。 |
| [`/sitemap.xml`](pathname:///sitemap.xml) | 标准站点地图，为爬虫和索引器列出每个页面。站点 `robots.txt` 允许标准爬虫和 AI 爬虫。 |

常见做法是先读取 `/llms.txt` 找到相关页面，然后获取所需的各个 `.md` 页面以了解详情。如果需要一次性获取完整语料，则改为加载 `/llms-full.txt`。这些文件在每次构建时都会重新生成，因此与已发布的页面保持同步。
