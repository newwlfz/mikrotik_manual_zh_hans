---
title: "Supout.rif"
description: "supout.rif 文件是 MikroTik 的二进制诊断工具，包含路由器配置、日志以及详细信息，可帮助支持团队高效解决问题。它可通过 WinBox、WebFig 或控制台生成，并使用 Supout.rif 查看器查看，无需敏感数据。"
tags:
  - 'supout-rif'
  - 'debugging'
source: https://manual.mikrotik.com/docs/7.24/getting-started/supout-rif
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T12:09:50.128Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 什么是 supout.rif 文件？ {#what-is-a-supoutrif-file}

supout.rif 文件是 MikroTik 支持输出文件，用于调试 RouterOS 并加快问题解决。该二进制文件包含路由器的完整配置、日志以及其他详细信息，有助于 MikroTik 支持团队更高效地诊断并解决问题。

该文件存储在路由器上，可通过 FTP 或 WinBox 下载。对于配备 FLASH 类型内存或外部存储的设备，可通过指定完整路径（例如 name=flash/supout.rif）在 /flash 文件夹中生成该文件。

要查看文件内容，请登录 MikroTik 账户，并使用左侧导航栏中的“Supout.rif viewer”工具上传并分析该文件。

**注意：** supout.rif 文件不包含路由器密码等敏感信息。

## 创建支持输出文件 {#creating-a-support-output-file}

### Winbox

要在 Winbox 中生成此文件，请点击“Make Supout.rif”。

要将文件保存到计算机，请右键单击该文件并选择“Download”以获取支持输出文件，或直接将文件拖到桌面。

### ![](/img/32c76482e5bb24ff.webp)Webfig

在 WebFig 中生成此文件，请点击“Make Supout.rif”，然后点击“Download”，将其下载到您的计算机。

![](/img/cd25509ae01612e9.webp)

![](/img/24e5e1b472982cb2.webp)

### Console

要生成此文件，请在命令行中输入：

```ros
/system/sup-output name=supout.rif
```

如果您在 supout viewer 中打开该文件，且输出过窄，则可以重新生成 supout 文件，并通过 output-width 选项手动指定输出宽度：

```ros
/system/sup-output name=supout.rif output-width=300
```
