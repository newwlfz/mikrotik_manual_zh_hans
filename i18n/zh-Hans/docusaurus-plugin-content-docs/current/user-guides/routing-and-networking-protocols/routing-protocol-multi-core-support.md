---
sidebar_key: "user-guides/routing-and-networking-protocols/routing-protocol-multi-core-support"
sidebar_position: 3
title: "路由协议多核支持"
description: "RouterOS 在单独的进程中运行 FIB 更新、路由协议和 BGP 会话等路由任务。如何查看这些进程及其内存，以及 BGP 输入和输出亲和性如何将会话放置到进程中。"
tags:
  - 'routing'
source: https://manual.mikrotik.com/docs/user-guides/routing-and-networking-protocols/routing-protocol-multi-core-support
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
sidebar_label: "路由协议多核支持"
---

RouterOS 将路由工作拆分为在独立进程中运行的任务，从而可以使用多个 CPU 核心。一个“main”任务会启动和停止其他任务，并处理它们之间的数据。每个任务都可以分配“私有”内存，只有该任务可以使用，也可以分配“共享”内存，所有路由任务都可以使用。

[`/routing/stats/process`](../../cli-reference/routing/stats/process.md) 列出进程、每个进程运行的任务，以及它们的内存和 CPU 时间。

## 路由任务 {#routing-tasks}

路由进程及其任务，名称与 `/routing/stats/process` 中显示的一致（进程 ID 位于方括号中）：

- `routing tables` 和 `rib`（`main`）：主任务。它维护路由表并计算路由。
- `fib`（`fib`）：更新转发信息库（FIB）。
- `routing policy configuration`（`policy`）：路由策略配置。
- `configuration and reporting`（`static`）：处理静态路由配置和报告，例如 `route print` 命令和 SNMP 监控。
- `BFD service`（`bfd`）：BFD 协议处理。
- `ospf`、`isis`、`rip`（`ospf`、`rip` 和 IS-IS 的数字 ID）：OSPF、IS-IS 和 RIP 协议处理。
- `pimsm`（`pim`）：PIM-SM。
- `ldp`（`mpls`）：LDP 协议处理。
- `evpn`（数字 ID）：EVPN 处理。
- `fantasy`（`fantasy`）：生成用于测试的虚拟路由条目。
- `BGP service`（`bgp`）：BGP 连接和配置处理。
- `bgp-IP-<address>` 和 `bgp-output-<address>`（`bgp-remote-<n>`）：负责与该对等体地址的 BGP 会话的接收和发送。它们的位置取决于 BGP 亲和性设置。

除 BGP 会话进程外，即使协议未配置，所有这些任务也会运行。

在 `/routing/settings` 中设置 [`single-process=yes`](../../cli-reference/routing/settings.md) 后，任务会在重启后于主进程中共同运行。具有默认亲和性的 BGP 会话仍会获得各自的进程。CLI 参考行给出了默认值。

## 监控进程 {#monitor-the-processes}

要打印进程及其任务、内存使用情况和 CPU 时间。完整列表包含许多列：在窄终端中，`print` 仅显示前几列，而 `print detail` 会显示所有列。

```text
[admin@MikroTik] > /routing/stats/process/print
Columns: TASKS, PRIVATE-MEM-BLOCKS, SHARED-MEM-BLOCKS, PSS, RSS, VMS, ID, PID, RPID, PROCESS-TIME, KERNEL-TIME, CUR-BUSY, MAX-BUSY, CUR-CALC, MAX-CALC
 # TASKS                         PRIVATE-M  SHARED-MEM-BLOCKS  PSS        RSS        VMS      ID            PID  RPID  PROCESS-TIME  KERNEL-TIME  CUR-BUSY  MAX-BUSY  CUR-CALC  MAX-CALC
 0 routing tables                1536.0KiB  2048.0KiB          1078.0KiB  4048.0KiB  19.6MiB  main          134     0  410ms         230ms        10ms      80ms      10ms      80ms
   rib
 1 fib                           256.0KiB   0                  718.0KiB   3660.0KiB  19.6MiB  fib           156     1  20ms          90ms                   210ms               210ms
 2 routing policy configuration  256.0KiB   256.0KiB           689.0KiB   3472.0KiB  19.6MiB  policy        161     1  10ms                                 100ms               100ms
 3 configuration and reporting   512.0KiB   768.0KiB           727.0KiB   3600.0KiB  19.6MiB  static        165     1                10ms                   60ms                60ms
 4 BFD service                   256.0KiB   0                  662.0KiB   3440.0KiB  19.6MiB  bfd           166     1  10ms                                 50ms                50ms
 5 ospf                          1280.0KiB  512.0KiB           746.0KiB   3532.0KiB  19.6MiB  ospf          170     1  50ms                                 50ms                50ms
 6 pimsm                         256.0KiB   0                  670.0KiB   3448.0KiB  19.6MiB  pim           173     1  10ms                                 40ms                40ms
 7 ldp                           256.0KiB   256.0KiB           706.0KiB   3572.0KiB  19.6MiB  mpls          174     1  10ms                                 50ms                50ms
 8 rip                           256.0KiB   0                  666.0KiB   3444.0KiB  19.6MiB  rip           176     1                10ms                   20ms                20ms
 9 BGP service                   256.0KiB   256.0KiB           764.0KiB   3652.0KiB  19.6MiB  bgp           177     1  20ms
10 fantasy                       256.0KiB   0                  662.0KiB   3436.0KiB  19.6MiB  fantasy       178     1  10ms                                 10ms                10ms
11 isis                          256.0KiB   0                  666.0KiB   3444.0KiB  19.6MiB  12            172     1                                       20ms                20ms
12 evpn                          256.0KiB   0                  666.0KiB   3440.0KiB  19.6MiB  13            175     1  10ms                                 20ms                20ms
13 bgp-IP-10.99.0.4              512.0KiB   768.0KiB           814.0KiB   3740.0KiB  19.6MiB  bgp-remote-1  221     4                                       10ms                10ms
   bgp-output-10.99.0.4
14 bgp-IP-10.99.0.2              512.0KiB   768.0KiB           821.0KiB   3784.0KiB  19.6MiB  bgp-remote-2  222     4
   bgp-output-10.99.0.2
15 bgp-IP-10.99.0.3              512.0KiB   768.0KiB           824.0KiB   3796.0KiB  19.6MiB  bgp-remote-3  223     4
   bgp-output-10.99.0.3
```

该路由器运行 OSPF，并具有三个 BGP 会话，其对等体为 10.99.0.2、10.99.0.3 和 10.99.0.4。每个 BGP 会话都有各自的进程（`bgp-remote-1` 至 `bgp-remote-3`），该进程同时运行其输入任务和输出任务。[`/routing/stats/memory`](../../cli-reference/routing/stats/memory.md) 菜单按对象类型显示每个进程的内存：预留、已使用和空闲内存。

## BGP 会话和亲和性 {#bgp-sessions-and-affinity}

BGP 会话的输入（接收）和输出（发送）可以在各自独立的进程中运行，也可以共享一个进程运行。[connection](../../cli-reference/routing/bgp/connection.md#input.affinity) 或 [template](../../cli-reference/routing/bgp/connection.md#output.affinity) 的 [`input.affinity`](../../cli-reference/routing/bgp/connection.md) 和 [`output.affinity`](../../cli-reference/routing/bgp/template.md) 参数决定它们的运行位置：

- 当两者都未设置时，每个会话获得一个进程，该进程同时运行其输入和输出。
- `input.affinity=alone` 在独立进程中运行每个会话的输入。对于核心数和邻居数量都较多的路由器，这很可能就是最佳选项。
- `input.affinity=main` 在主进程中运行输入。
- `input.affinity` 设为 `remote-as`、`instance`、`afi` 或 `vrf` 时，会尝试将新会话的输入运行在与具有相同 remote AS、instance、地址族或 VRF 的会话相同的进程中。
- `output.affinity` 接受相同的取值。`output.affinity=input` 使输出运行在与输入相同的进程中，`output.affinity` 未设置时也是如此。

更改亲和性会重启会话。[`/routing/bgp/session`](../../cli-reference/routing/bgp/session.md) 以 `input.procid` 和 `output.procid` 中的数字显示每个会话的进程。数字 1 为主进程。

在核心数较少的设备上，调整亲和性取值可以提升性能，因为任务之间共享数据比在单个任务内处理同样的数据略慢。例如，在单核或双核设备上，在主进程中运行输入和输出（`input.affinity=main`）可以提升性能。

BGP 最多使用 100 个进程处理其会话。当这些进程全部被占用时，新会话会共享现有的会话进程。

### 示例：分离每个会话的输出 {#example-separate-the-output-of-each-session}

让每个 BGP 会话的输出在各自的进程中运行。该命令会重启所有 BGP 会话：

```ros
/routing/bgp/connection
set [find] output.affinity=alone
```

现在，每个会话都有一个用于输入的进程和一个用于输出的进程：

```text
[admin@MikroTik] > /routing/stats/process/print proplist=tasks,id,pid where id~"bgp"
Columns: TASKS, ID, PID
 # TASKS                 ID            PID
 9 BGP service           bgp           177
13 bgp-IP-10.99.0.2      bgp-remote-1  221
14 bgp-output-10.99.0.2  bgp-remote-2  222
15 bgp-IP-10.99.0.3      bgp-remote-3  223
16 bgp-output-10.99.0.3  bgp-remote-4  224
17 bgp-IP-10.99.0.4      bgp-remote-5  225
18 bgp-output-10.99.0.4  bgp-remote-6  226
```

### 示例：在主进程中运行 BGP {#example-run-bgp-in-the-main-process}

在主进程中运行每个 BGP 会话的输入和输出，并移除上一示例中的 output 设置：

```ros
/routing/bgp/connection
set [find] input.affinity=main
unset [find] output.affinity
```

会话的输入和输出任务现在在主进程中运行（`routing tables`）：

```text
[admin@MikroTik] > /routing/stats/process/print proplist=tasks,id,pid where id=main or id~"bgp"
Columns: TASKS, ID, PID
# TASKS                 ID    PID
0 routing tables        main  134
  rib
  bgp-IP-10.99.0.4
  bgp-output-10.99.0.4
  bgp-IP-10.99.0.2
  bgp-output-10.99.0.2
  bgp-IP-10.99.0.3
  bgp-output-10.99.0.3
9 BGP service           bgp   177
```

## 路由表更新机制 {#routing-table-update-mechanism}

示意图展示了路由表更新机制的工作方式。

![Seven numbered panels of the routing table update: updated routes, current routes with protocol outputs, route calculation, publishing and cleanup](/img/54a871194dff78f8.png)

路由协议会持续循环执行以下流程：

- “**main**” 进程等待其他子任务的更新（1）。
- 如果满足以下条件，“**main**” 开始计算新路由（2-4）：
  - 收到来自子任务的更新；
  - 协议尚未发布所有路由；
  - 配置或链路状态发生变化。
- 在新路由计算期间（5），会发生以下事件：
  - 所有收到的更新都会应用到路由；
  - 确定网关可达性；
  - 解析递归路由。
- “**publish**” 事件运行，发布“**current**”路由。在此阶段，“**current**”路由不会发生变化，但协议仍可接收和发送更新（6）。
- 执行清理并释放未使用的内存（7）。在此步骤中，新的“**current**”表中不再使用的任何内容（路由、属性及其他数据）都会被移除。

将 “**updated**” 和 “**current**” 视为路由表的两个副本。目前使用的是 “**current**” 表（2），而 “**updated**” 表（1）是将在下一次发布事件（3 和 4）中发布的候选路由表。此方法可防止协议在 “**main**” 进程执行 “**publish**” 期间用缓冲的更新占满内存。相反，协议将最新的更新直接发送给 main 进程，再由该进程将新更新复制到 “**updated**” 表中。OSPF 稍微复杂一些：它在内部也有一个类似的流程，用于选择当前的 OSPF 路由，随后这些路由会发送给 “**main**” 进行进一步处理。
