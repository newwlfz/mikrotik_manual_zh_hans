---
sidebar_key: "cli-reference/routing/ospf/static-neighbor"
sidebar_position: 7
title: "static-neighbor"
source: https://manual.mikrotik.com/docs/cli-reference/routing/ospf/static-neighbor
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T17:15:38.839Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## routing/ospf/static-neighbor 
**类型：** 目录

OSPF 邻居的静态配置。在非广播多路访问网络中为必需项。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">disabled</ArgTableRow>
<ArgTableRow arg="I" typ="inactive">inactive</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="area" typ="enum" mandatory="1">Name of the area the neighbor belongs to.</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46i)" mandatory="1">The unicast IP address and an interface that can be used to reach the IP of the neighbor. For example, `address=1.2.3.4%ether1` indicates that a neighbor with IP `1.2.3.4` is reachable on the `ether1` interface.</ArgTableRow>
<ArgTableRow arg="instance-id" typ="num"></ArgTableRow>
<ArgTableRow arg="poll-interval" typ="time">How often to send hello messages to the neighbors that are in a `down` state (i.e., there is no traffic from them). Default: 2m.</ArgTableRow>
</ArgTable>
