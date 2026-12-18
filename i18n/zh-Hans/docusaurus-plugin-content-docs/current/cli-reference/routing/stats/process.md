---
sidebar_key: "cli-reference/routing/stats/process"
title: "process"
source: https://manual.mikrotik.com/docs/cli-reference/routing/stats/process
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T19:20:21.960Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## routing/stats/process
**类型：** 目录

路由进程：每个进程对应一个条目，其中包含该进程运行的路由任务、内存使用量和 CPU 时间。BGP 会话显示为 `bgp-IP-<address>`（输入）和 `bgp-output-<address>`（输出）任务，位于 `bgp-remote-<n>` 进程中；或者根据 BGP affinity 设置，位于主进程中。完整列表包含许多列：在窄终端上，`print` 仅显示最前面的几列，而 `print detail` 会显示全部列。任务列表和示例输出请参阅[路由协议多核支持](/docs/user-guides/routing-and-networking-protocols/routing-protocol-multi-core-support)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="A" typ="abandoned">abandoned</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="tasks" typ="multi { task: string
 }">Routing tasks that run in the process, for example `fib`, `ospf` or `bgp-IP-192.0.2.1`.</ArgTableRow>
<ArgTableRow arg="private-mem-blocks" typ="num">Private memory, which only the task that allocated it can use.</ArgTableRow>
<ArgTableRow arg="shared-mem-blocks" typ="num">Shared memory of the process, which all routing tasks can use.</ArgTableRow>
<ArgTableRow arg="pss" typ="num"></ArgTableRow>
<ArgTableRow arg="rss" typ="num"></ArgTableRow>
<ArgTableRow arg="vms" typ="num"></ArgTableRow>
<ArgTableRow arg="retired" typ="num"></ArgTableRow>
<ArgTableRow arg="id" typ="enum ()">Name of the process: `main`, `fib`, `policy`, `static`, `bfd`, `ospf`, `pim`, `mpls`, `rip`, `bgp`, `fantasy`, `bgp-remote-<n>` for BGP session processes, or a number. [`/routing/bgp/session`](/docs/cli-reference/routing/bgp/session) shows the process of each session as a number in `input.procid` and `output.procid` (1 is the main process).</ArgTableRow>
<ArgTableRow arg="pid" typ="num">Operating system process ID.</ArgTableRow>
<ArgTableRow arg="rpid" typ="num"></ArgTableRow>
<ArgTableRow arg="task-count" typ="num"></ArgTableRow>
<ArgTableRow arg="process-time" typ="time"></ArgTableRow>
<ArgTableRow arg="kernel-time" typ="time"></ArgTableRow>
<ArgTableRow arg="in-rpc-queue" typ="num"></ArgTableRow>
<ArgTableRow arg="out-rpc-queue" typ="num"></ArgTableRow>
<ArgTableRow arg="cur-busy" typ="time"></ArgTableRow>
<ArgTableRow arg="max-busy" typ="time"></ArgTableRow>
<ArgTableRow arg="cur-calc" typ="time"></ArgTableRow>
<ArgTableRow arg="max-calc" typ="time"></ArgTableRow>
</ArgTable>
