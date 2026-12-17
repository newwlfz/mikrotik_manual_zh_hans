---
sidebar_key: "cli-reference/container/save"
sidebar_position: 10
title: "save"
source: https://manual.mikrotik.com/docs/cli-reference/container/save
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T18:40:02.084Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## container/save
**软件包：** container
**类型：** 命令

将 Container 保存为 OCI 镜像归档。该命令会立即返回，归档文件在后台写入；请等待文件不再增长后再复制。请参阅[保存 Container](/docs/containers#saving-a-container)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file" typ="file">Archive to write, for example `disk1/nginx.tar`.</ArgTableRow>
<ArgTableRow arg="commit" typ="switch" unset="1">Adds the root directory content as a layer and the container's settings (entrypoint, cmd, environment) to the image configuration, so other container engines see the changes.</ArgTableRow>
<ArgTableRow arg="name" typ="string" unset="1">Image name to save the archive as.</ArgTableRow>
</ArgTable>
