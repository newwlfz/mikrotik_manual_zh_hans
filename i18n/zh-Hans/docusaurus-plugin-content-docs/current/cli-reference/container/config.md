---
sidebar_key: "cli-reference/container/config"
sidebar_position: 2
title: "config"
source: https://manual.mikrotik.com/docs/cli-reference/container/config
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## container/config 
**软件包：** container
**类型：** 设置目录

所有 Container 的设置：registry、下载目录和全局内存限制。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="registry-url" typ="string">用于下载镜像的镜像仓库，例如 `https://registry-1.docker.io`。留空时，使用 `assumed-registry-url` 中的镜像仓库。</ArgTableRow>
<ArgTableRow arg="username" typ="string">镜像仓库的用户名。</ArgTableRow>
<ArgTableRow arg="password" typ="string">镜像仓库的密码。这是一个[敏感](../../getting-started/configuration-management/list-of-menus-with-sensitive-parameters.md)值。</ArgTableRow>
<ArgTableRow arg="layer-dir" typ="file">Container 可共享的镜像层目录。</ArgTableRow>
<ArgTableRow arg="tmpdir" typ="file">下载的镜像解压到的目录。请使用附加磁盘。</ArgTableRow>
<ArgTableRow arg="memory-high" typ="num">每个 Container 的全局软内存限制。若 Container 设置了自身值，则采用两者中较低的值。默认：`unlimited`。</ArgTableRow>
<ArgTableRow arg="memory-max" typ="num">每个 Container 的全局硬内存限制。若 Container 设置了自身值，则采用两者中较低的值。低于 1 MB 的值将被拒绝。默认：`unlimited`。</ArgTableRow>
<ArgTableRow arg="swap-max" typ="num">每个 Container 的全局 swap 限制。若 Container 设置了自身值，则采用两者中较低的值。要求路由器上已启用 swap。默认：`unlimited`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="assumed-registry-url" typ="string">当 `registry-url` 为空时使用的 Registry：`docker.io`。</ArgTableRow>
<ArgTableRow arg="memory-current" typ="num">当前所有 Container 使用的内存。</ArgTableRow>
<ArgTableRow arg="swap-current" typ="num">当前所有 Container 使用的交换空间。</ArgTableRow>
</ArgTable>
