---
sidebar_key: "cli-reference/file"
title: "file"
source: https://manual.mikrotik.com/docs/cli-reference/file
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## file
**类型：** 目录

`/file` 菜单用于列出路由器存储中的用户文件，并管理文件和目录，包括创建、编辑、复制和删除。对于上传的 RouterOS `.npk` 文件，该菜单还显示软件包详细信息，如架构和构建时间。通过 [文件共享](../network-management/cloud/file-share.md)（Back To Home（远程回家））共享的文件和目录会带 shared 标志，并具有包含共享链接的 `url` 属性。详情请参阅 [文件](../system-information-and-utilities/files.md) 指南。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="S" typ="shared">The file or directory is shared through [文件共享](../network-management/cloud/file-share.md) (Back To Home).</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="file" mandatory="1">文件或目录的名称，包括路径。开头的 `/` 可以省略。</ArgTableRow>
<ArgTableRow arg="type" typ="enum (file | directory)">条目的类型。默认：file。</ArgTableRow>
<ArgTableRow arg="contents" typ="string">文件的实际内容。上限略低于 60 KiB（61439 字节）：创建内容更长的文件会失败，而大于该限制的文件在此处不返回任何内容。要读取更大的文件，请使用 [`/file/read`](./file/read.md)。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="size" typ="num">文件大小，以字节为单位。</ArgTableRow>
<ArgTableRow arg="last-modified" typ="date">文件创建或最后修改的时间。</ArgTableRow>
<ArgTableRow arg="package-name" typ="string">可安装软件包的名称。仅适用于 RouterOS .npk 文件。</ArgTableRow>
<ArgTableRow arg="package-version" typ="string">可安装软件包的版本。仅适用于 RouterOS .npk 文件。</ArgTableRow>
<ArgTableRow arg="package-build-time" typ="date">软件包的构建时间。仅适用于 RouterOS .npk 文件。</ArgTableRow>
<ArgTableRow arg="package-architecture" typ="string">软件包所针对的架构。仅适用于 RouterOS .npk 文件。</ArgTableRow>
<ArgTableRow arg="url" typ="string" syscap="cloud-vpn">URL for cloud VPN file sharing. Shown for files and directories shared through [文件共享](../network-management/cloud/file-share.md) (Back To Home).</ArgTableRow>
</ArgTable>
