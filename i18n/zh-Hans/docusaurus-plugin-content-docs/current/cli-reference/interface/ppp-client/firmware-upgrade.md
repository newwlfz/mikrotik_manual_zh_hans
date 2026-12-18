---
sidebar_key: "cli-reference/interface/ppp-client/firmware-upgrade"
sidebar_position: 2
title: "firmware-upgrade"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ppp-client/firmware-upgrade
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T09:50:48.986Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
---

-----------

## interface/ppp-client/firmware-upgrade
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="upgrade" typ="bool">perform the upgrade or just check</ArgTableRow>
<ArgTableRow arg="firmware-file" typ="file">path or url for the upgrade image</ArgTableRow>
<ArgTableRow arg="update-channel" typ="enum (stable | testing)">firmware update channel</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="installed" typ="string"></ArgTableRow>
<ArgTableRow arg="latest" typ="string"></ArgTableRow>
<ArgTableRow arg="status" typ="string"></ArgTableRow>
<ArgTableRow arg="note" typ="string"></ArgTableRow>
</ArgTable>
