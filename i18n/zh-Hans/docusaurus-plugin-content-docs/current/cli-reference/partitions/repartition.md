---
sidebar_key: "cli-reference/partitions/repartition"
sidebar_position: 3
title: "repartition"
source: https://manual.mikrotik.com/docs/cli-reference/partitions/repartition
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T10:28:49.196Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## partitions/repartition
**条件：** !i386, !smips, !mmips
**系统能力：** partitions
**类型：** 命令

重启路由器，将 NAND 重新格式化为指定数量的分区，仅保留活动分区。有关大小限制，请参阅[分区](../../system-information-and-utilities.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="partitions" typ="num">Number of partitions, `1..8`.</ArgTableRow>
</ArgTable>
