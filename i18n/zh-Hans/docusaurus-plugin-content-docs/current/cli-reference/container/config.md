---
sidebar_key: "cli-reference/container/config"
sidebar_position: 2
title: "config"
source: https://manual.mikrotik.com/docs/cli-reference/container/config
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T18:40:02.084Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## container/config 
**软件包：** container
**类型：** 设置目录

所有 Container 的设置：registry、下载目录和全局内存限制。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="registry-url" typ="string">Registry to download images from, for example `https://registry-1.docker.io`. When empty, the registry in `assumed-registry-url` is used.</ArgTableRow>
<ArgTableRow arg="username" typ="string">User name for the registry.</ArgTableRow>
<ArgTableRow arg="password" typ="string">Password for the registry. It is a [sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters) value.</ArgTableRow>
<ArgTableRow arg="layer-dir" typ="file">Directory for image layers that containers can share.</ArgTableRow>
<ArgTableRow arg="tmpdir" typ="file">Directory where downloaded images are extracted. Use an attached disk.</ArgTableRow>
<ArgTableRow arg="memory-high" typ="num">Global soft memory limit for each container. If a container has its own value, the lower one applies. Default: `unlimited`.</ArgTableRow>
<ArgTableRow arg="memory-max" typ="num">Global hard memory limit for each container. If a container has its own value, the lower one applies. Values below 1 MB are refused. Default: `unlimited`.</ArgTableRow>
<ArgTableRow arg="swap-max" typ="num">Global swap limit for each container. If a container has its own value, the lower one applies. Requires swap on the router. Default: `unlimited`.</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="assumed-registry-url" typ="string">Registry used when `registry-url` is empty: `docker.io`.</ArgTableRow>
<ArgTableRow arg="memory-current" typ="num">Memory all containers use now.</ArgTableRow>
<ArgTableRow arg="swap-current" typ="num">Swap all containers use now.</ArgTableRow>
</ArgTable>
