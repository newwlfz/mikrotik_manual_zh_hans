---
sidebar_key: "cli-reference/container/save"
sidebar_position: 10
title: "save"
source: https://manual.mikrotik.com/docs/cli-reference/container/save
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
---

-----------

## container/save
**软件包：** container
**类型：** 命令

将 Container 保存为 OCI 镜像归档。该命令会立即返回，归档文件在后台写入；请等待文件不再增长后再复制。请参阅[保存 Container](../../containers.md#saving-a-container)。

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="file" typ="file">要写入的归档文件，例如 `disk1/nginx.tar`。</ArgTableRow>
<ArgTableRow arg="commit" typ="switch" unset="1">将根目录内容作为一层添加到镜像中，并将 Container 的设置（entrypoint、cmd、environment）添加到镜像配置中，这样其他容器引擎就能看到这些更改。</ArgTableRow>
<ArgTableRow arg="name" typ="string" unset="1">用于保存归档文件的镜像名称。</ArgTableRow>
</ArgTable>
