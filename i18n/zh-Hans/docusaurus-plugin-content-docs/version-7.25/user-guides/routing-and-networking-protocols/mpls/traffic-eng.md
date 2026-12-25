---
title: "流量工程"
description: "本页介绍 MikroTik RouterOS 流量工程（TE）隧道功能，涵盖用于跟踪 TE 隧道状态与路径的 `monitor` 等监控命令，以及使用 `/interface/traffic-eng/reoptimize` 根据网络变化调整 LSP 的重新优化方法。"
tags:
  - 'traffic-eng'
  - 'reoptimization'
  - 'explicit-route'
source: https://manual.mikrotik.com/docs/7.25/user-guides/routing-and-networking-protocols/mpls/traffic-eng
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "流量工程"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

### 监控 {#monitoring}

要验证 TE 隧道状态，可使用 **`monitor`** 命令。

```ros
/interface/traffic-eng/monitor 0 
tunnel-id: 12 
primary-path-state: on-hold 
secondary-path-state: established 
secondary-path: static 
active-path: static 
active-lspid: 3 
active-label: 66 
explicit-route: "S:192.168.55.10/32,L:192.168.55.13/32,L:192.168.55.17/32" 
recorded-route: "192.168.55.13[66],192.168.55.17[59],192.168.55.18[3]" 
reserved-bandwidth: 5.0Mbps
```

### Reoptimization

输入命令 `/interface/traffic-eng/reoptimize [id]`（其中 [id] 为条目编号或接口名称），即可手动重新优化路径。这样，网络管理员可以根据带宽、流量、管理策略或其他因素的变化，重新优化已建立的 LSP。

假设 TE 隧道在最佳路径上的链路发生故障后选择了其他路径。如果启用了 `record-route` 参数，可以通过查看 **`explicit-route`** 或 **`recorded-route`** 值来验证优化情况。

```ros
/interface/traffic-eng/monitor 0 
tunnel-id: 12 
primary-path-state: established 
primary-path: dyn 
secondary-path-state: not-necessary 
active-path: dyn
active-lspid: 1
active-label: 67 
explicit-route: "S:192.168.55.10/32,S:192.168.55.13/32,S:192.168.55.14/32, 
S:192.168.55.17/32,S:192.168.55.18/32" 
recorded-route: "192.168.55.13[67],192.168.55.17[60],192.168.55.18[3]" 
reserved-bandwidth: 5.0Mbps
```

当链路恢复时，即使当前路径并非最佳路径，TE 隧道仍会使用同一路径（除非配置了 `reoptimize-interval`）。要解决此问题，可以手动重新优化隧道路径。

```ros
/interface/traffic-eng/reoptimize 0
```

```ros
/interface/traffic-eng/monitor 0 
tunnel-id: 12 
primary-path-state: established 
primary-path: dyn 
secondary-path-state: not-necessary 
active-path: dyn
active-lspid: 2
active-label: 81 
explicit-route: "S:192.168.55.5/32,S:192.168.55.2/32,S:192.168.55.1/32" 
recorded-route: "192.168.55.2[81],192.168.55.1[3]" 
reserved-bandwidth: 5.0Mbps
```

请注意 explicit-route 和 recorded-route 是如何变为更短路径的。
