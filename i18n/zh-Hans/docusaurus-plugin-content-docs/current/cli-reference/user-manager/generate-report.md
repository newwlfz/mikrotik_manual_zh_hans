---
sidebar_key: "cli-reference/user-manager/generate-report"
sidebar_position: 4
title: "generate-report"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/generate-report
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T02:21:11.372Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/generate-report
**软件包：** userman-5
**类型：** Command

将各会话根据模板写入 `um5files/PRIVATE/GENERATED/reports` 下的文件。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="columns" typ="ubit (username, session-start, session-end, user-ip, calling-station-id, uptime, download, upload, acct-session-id, nas-ip-address, nas-port-type, nas-port-id, terminate-cause, nas-identifier)">Columns of the report: `username`, `session-start`, `session-end`, `user-ip`, `calling-station-id`, `uptime`, `download`, `upload`, `acct-session-id`, `nas-ip-address`, `nas-port-type`, `nas-port-id`, `terminate-cause`, `nas-identifier`.</ArgTableRow>
<ArgTableRow arg="report-template" typ="enum">Name of a template file in `um5files/PRIVATE/TEMPLATES/reports`, for example `report_default.html`.</ArgTableRow>
</ArgTable>
