---
sidebar_key: "cli-reference/interface/ppp-client/firmware-upgrade"
sidebar_position: 2
title: "firmware-upgrade"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ppp-client/firmware-upgrade
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## interface/ppp-client/firmware-upgrade
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="upgrade" typ="bool">执行升级或仅检查</ArgTableRow>
<ArgTableRow arg="firmware-file" typ="file">升级镜像的路径或 URL</ArgTableRow>
<ArgTableRow arg="update-channel" typ="enum (stable | testing)">固件更新通道</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="installed" typ="string"></ArgTableRow>
<ArgTableRow arg="latest" typ="string"></ArgTableRow>
<ArgTableRow arg="status" typ="string"></ArgTableRow>
<ArgTableRow arg="note" typ="string"></ArgTableRow>
</ArgTable>
