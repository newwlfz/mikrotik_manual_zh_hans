---
sidebar_key: "cli-reference/routing/isis/neighbor"
sidebar_position: 5
title: "neighbor"
source: https://manual.mikrotik.com/docs/cli-reference/routing/isis/neighbor
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-20T11:29:26.667Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## routing/isis/neighbor 
**类型：** 目录

IS-IS 邻接关系。只读。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="D" typ="dynamic">dynamic</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="instance" typ="enum">Instance of the adjacency.</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum">Local interface of the adjacency.</ArgTableRow>
<ArgTableRow arg="level-type" typ="enum (l1 | l2)">Level of the adjacency on a broadcast link: `l1` or `l2`.</ArgTableRow>
<ArgTableRow arg="snpa" typ="macAddr">MAC address of the neighbor on the link (subnetwork point of attachment).</ArgTableRow>
<ArgTableRow arg="srcid" typ="string">System ID of the neighbor.</ArgTableRow>
<ArgTableRow arg="state" typ="enum (init | up)" unset="1">State of the adjacency: `init` or `up`.</ArgTableRow>
</ArgTable>
