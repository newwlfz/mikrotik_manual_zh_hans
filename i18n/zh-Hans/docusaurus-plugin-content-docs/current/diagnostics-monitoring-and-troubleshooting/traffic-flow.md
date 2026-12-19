---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/traffic-flow"
title: "流量流"
description: "Traffic-Flow 将经过路由器的数据包流量统计信息以 Cisco NetFlow（v1/v5/v9）或 IPFIX 格式导出到收集器：启用该服务，选择接口和超时时间，添加目标，并使用 monitor 命令进行验证。"
tags:
  - 'traffic-flow'
  - 'netflow'
  - 'ipfix'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "流量流"
---

MikroTik Traffic-Flow 提供有关经过路由器的数据包的统计信息。除网络监控和计费外，系统管理员还可用于识别网络中出现的各种问题，并分析和优化整体网络性能。Traffic-Flow 与 Cisco NetFlow 兼容，因此为 NetFlow 设计的工具也可用于它。

Traffic Flow 仅处理经过路由器 CPU 的流量。HW-offloaded 流量（例如交换机芯片端口之间 HW-offloaded 的网桥流量）不会出现在 Traffic Flow 中。

支持的导出格式：

- **version 1** - 最初的 NetFlow 格式。提供经过路由器的数据包的基本流信息；不含自治系统编号、网络掩码长度或流序列号，这些是 version 5 新增的内容。
- **version 5** - 对 version 1 的增强，支持服务类型（ToS）、TCP 标志和自治系统信息。RouterOS 不填充 BGP AS 编号。
- **version 9** - 基于模板的导出格式，支持新的记录类型；可导出 IPv4 和 IPv6 流信息。
- **IPFIX** - 由 IETF 标准化的协议，基于 NetFlow version 9，提供更可自定义的流记录；支持多播等较新的字段。

## Enable Traffic Flow and choose interfaces

在 [`/ip/traffic-flow`](/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow) 中启用该服务：

```ros
[admin@MikroTik] > /ip/traffic-flow/set enabled=yes
[admin@MikroTik] > /ip/traffic-flow/print
                enabled: yes
             interfaces: all
          cache-entries: 256k
    active-flow-timeout: 30m
  inactive-flow-timeout: 15s
        packet-sampling: no
      sampling-interval: 0
         sampling-space: 0
```

`cache-entries` 的默认值取决于设备内存（较大规格的板卡为 256k，最小规格的板卡为 4k）。`active-flow-timeout` 和 `inactive-flow-timeout` 决定流何时过期并导出（参见[参数说明](/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow)）。

### 数据包采样 {#packet-sampling}

数据包采样仅统计一部分数据包：

```ros
/ip/traffic-flow/set packet-sampling=yes sampling-interval=2222 \
    sampling-space=1111
```

连续采样 2222 个数据包，随后跳过 1111 个，如此循环。

## 添加导出目标 {#add-export-targets}

在 [`/ip/traffic-flow/target`](/docs/cli-reference/ip/traffic-flow/target) 中添加接收流数据的主机：

```ros
[admin@MikroTik] > /ip/traffic-flow/target/add dst-address=192.168.0.2 \
    port=2055 version=9
[admin@MikroTik] > /ip/traffic-flow/target/print
Columns: SRC-ADDRESS, DST-ADDRESS, PORT, VERSION
# SRC-ADDRESS  DST-ADDRESS  PORT  VERSION
0 0.0.0.0      192.168.0.2  2055  9
```

`src-address=0.0.0.0` 表示路由器自动选择出接口的源地址。导出数据通过 UDP（默认端口 2055）以所选格式发送，例如此处使用 NetFlow 版本 9。

## 查看流计数器 {#watch-the-flow-counters}

`/ip/traffic-flow/monitor` 命令显示流缓存的状态（实时更新；在 `duration` 后停止）：

```ros
[admin@MikroTik] > /ip/traffic-flow/monitor duration=3
    finished-flows: 0
      active-flows: 8
  unmanaged-packets: 0
    unmanaged-bytes: 0
```

如果收集器未收到任何内容，请检查流是否在此处出现：随着路由器转发流量，`active-flows` 会增加；流过期并被导出后，`finished-flows` 开始增加（默认 `inactive-flow-timeout` 为流最后一个数据包后 15 秒）。检查目标条目，并确认所监视的流量确实由 CPU 路由（而非硬件卸载）。

## 为 IPFIX 选择导出的字段 {#choose-exported-fields-for-ipfix}

[`/ip/traffic-flow/ipfix`](/docs/cli-reference/ip/traffic-flow/ipfix) 菜单用于选择 IPFIX 流记录中包含哪些字段：地址、端口、协议、标志、接口、时间信息（例如 `sys-init-time`、`first-forwarded`、`last-forwarded`）、NAT 地址和端口等，所有行均在 [CLI reference](/docs/cli-reference/ip/traffic-flow/ipfix) 中列出。

所有字段默认启用；使用 `set` 删除不需要的字段：

```ros
[admin@MikroTik] > /ip/traffic-flow/ipfix/set gateway=no tcp-flags=no
```

## 备注 {#notes}

流量流（traffic flow）在 [packet flow](/docs/firewall-and-quality-of-service/packet-flow-in-routeros) 图中 input、forward 和 output 链堆栈的末端记录流量，因此只有到达这些链之一的流量才会被统计。

因此，不能使用连接到路由器的交换机上的镜像端口来统计镜像数据包：镜像帧在到达 input 链之前就会被丢弃。

如果流量经过其他接口和监控接口，这些接口也会出现在报告中。

## 最小端到端示例 {#minimal-end-to-end-example}

在一台路由器上从头开始配置，将 NetFlow v9 导出到位于 192.168.0.2 的收集器：

```ros
/ip/traffic-flow/set enabled=yes
/ip/traffic-flow/target/add dst-address=192.168.0.2 port=2055 version=9
```

路由器开始发送包含流信息的导出数据包；使用 `/ip/traffic-flow/monitor` 进行观察。

:::info
要将 ntop-ng 与 MikroTik 配合使用，需要使用 Nprobe，后者是付费软件。
:::

### 查看更多 {#see-more}

- [NetFlow Fundamentals](https://etutorials.org/Networking/network+management/Part+II+Implementations+on+the+Cisco+Devices/Chapter+7.+NetFlow/Fundamentals+of+NetFlow/)
- [Traffic flow with Ntop on MikroTik](https://github.com/ntop/ntopng/issues/1575)

## 相关主题 {#related-topics}

<DocCardList />
