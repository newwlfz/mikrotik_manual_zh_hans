---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/profiler"
sidebar_position: 15
title: "Profiler"
description: "Profiler 工具按 RouterOS 进程分类器显示 CPU 使用率，可汇总显示或按核心显示，用于识别哪些进程消耗了 CPU 资源。"
tags:
  - 'cpu-usage'
  - 'profiler'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/profiler
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Profiler 工具显示 RouterOS 中每个运行进程的 CPU 使用率。它有助于识别哪个进程占用了大部分 CPU 资源。请参阅[此功能的视频](https://youtu.be/BkRaW14p8_s)。

```ros
[admin@MikroTik] > /tool/profile
```

进程按类型（分类器）分组，例如 `wireless`、`bridging` 或 `console`，每个分类器的 CPU 使用率单独显示。只显示有运行进程的分类器，因此行数取决于设备和正在使用的功能。

在多核系统上，`cpu` 参数选择视图：`cpu=total`（默认）对所有核心的使用率取平均值，因此四核中有一个核心满载时显示为 25%；`cpu=all` 分别显示每个核心，并带有每核心的 `cpuN` 汇总行；`cpu=<number>` 仅显示该核心。下面的示例演示了这两种视图。
不指定 `duration` 时，分析会持续刷新，直到手动停止；`freeze-frame-interval`（以秒为单位）设置打印新帧的频率，每一帧显示自上一帧以来测得的用量。指定 `duration` 时，工具在给定的秒数后停止。在采样数据到达之前，最初的一两帧仅显示 `total` 行。

如需不含进程划分的简单每核心负载汇总（例如用于脚本），请使用 [`/system/resource/cpu/print`](/docs/cli-reference/system/resource/cpu)。

## 查找繁忙的进程 {#find-a-busy-process}

失控的脚本会持续占用一个核心。在 `cpu=total` 视图中，该值是按核心取平均得到的：在 4 核路由器上，单个核心 100% 的占用会显示为 25%：

```ros
[admin@MikroTik] > /tool/profile cpu=total freeze-frame-interval=1 duration=5
Columns: NAME, USAGE
NAME            USAGE
interface-mgmt  0%   
bridging        0%   
console         25.1%
resource-mgmt   0%   
ssh             0%   
total           25.1%
```

`console` 占用 CPU 表明存在脚本或控制台会话活动（此处为脚本循环）。按核心查看的视图会在 `cpuN` 行中显示具体核心及其总计：

```ros
[admin@MikroTik] > /tool/profile cpu=all freeze-frame-interval=1 duration=3
Columns: NAME, CPU, USAGE
NAME         CPU  USAGE
console        0  95.5%
cpu0              95.5%
console        1  0.5% 
wireless       1  0.5% 
kernel         1  0.5% 
cpu1              1.5% 
console        2  4%   
certificate    2  0.5% 
cpu2              4.5% 
console        3  0.5% 
cpu3              0.5% 
```

## Classifiers

RouterOS 进程按类型分类，各类别的 CPU 使用率会分别显示，以便于调试。除下方的功能分类外，还可能出现 `kernel`、`ipc`、`interface-mgmt` 和 `resource-mgmt` 等系统行；未归入任何分类的进程计入 `unclassified`：

| 属性 | 描述 |
| :-- | :-- |
| backup | 备份服务 |
| bfd | BFD 服务 |
| bgp | BGP 服务 |
| bridging | 桥接服务 |
| btest | 带宽测试。 |
| certificate | 证书服务 |
| console | 控制台 |
| container | Container 综合使用情况 |
| dhcp | DHCP-Server 和 DHCP-Client 服务 |
| disk | 与存储相关的服务 |
| dns | 与 DNS 相关的服务 |
| dude | The Dude 包服务 |
| e-mail | 电子邮件工具 |
| encrypting | 加密进程 |
| eoip | EoIP |
| ethernet | 与以太网相关的属性，如链路速度、自动协商、双工模式、监控收发器诊断信息等 |
| fetcher | Fetch 工具 |
| fileman | 文件管理器 |
| firewall | 与防火墙相关的进程 |
| firewall-mgmt | 防火墙管理：过滤、NAT、Mangle |
| flash | 与存储相关的服务 |
| ftp | FTP 服务 |
| gps | GPS 服务 |
| graphing | 图形绘制工具 |
| gre | GRE |
| health | 系统监控、系统健康 |
| hotspot | Hotspot 服务 |
| idle | 空闲 CPU 资源 |
| igmp-proxy | IGMP Proxy 服务 |
| internet-detect | 检测 Internet 工具 |
| ip-pool | IP 池服务 |
| ipsec | IPsec 服务：xfrm - 一组统计信息，显示被转换代码丢弃的数据包数量及其原因。drivers/crypto - 提供对硬件加密加速器访问的驱动程序。ipsec - 与 Internet 密钥交换（IKE）协议、认证头（AH）和封装安全载荷（ESP）相关的进程。 |
| kvm | KVM 虚拟机功能 |
| l7-matcher | L7 匹配器 |
| lcd | LCD 接口系统 |
| ldp | 标签分发协议（LDP） |
| logging | 日志系统 |
| management | 各种子系统：调度器、网络、文件管理等 |
| mpls | 与 MPLS 相关的功能 |
| neighbor-discovery | 邻居发现服务 |
| networking | 网络中包含的一组通用服务 |
| ntp | NTP 服务 |
| ospf | OSPF 服务 |
| ovpn | OVPN 服务 |
| pim | 协议无关组播 |
| profiling | Profiler 服务 |
| queue-mgmt | 队列：Simple queues、Queue tree、Queue types |
| queuing | 中间队列 |
| radius | RADIUS 服务 |
| radvd | IPv6 路由器通告守护进程（radvd）服务 |
| remote-access | 无需登录 RouterOS 即可直接访问设备 |
| rip | 路由信息协议 |
| routing | 与路由相关的服务 |
| serial | 串行控制台和终端工具 |
| sniffing | 数据包 Sniffer 工具 |
| snmp | SNMP |
| socks | Socket Secure |
| spi | 与存储相关的服务 |
| ssh | SSH 服务器 |
| ssl | SSL |
| supout.rif | supout.rif 文件生成 |
| telnet | Telnet 服务 |
| tftp | TFTP 服务 |
| traffic-accounting | Traffic-Flow 日志系统 |
| traffic-flow | Traffic-Flow 系统 |
| unclassified | 此分类器未定义的进程或服务 |
| upnp | UPnP 协议 |
| usb | USB 功能 |
| user-manager | User Manager 服务 |
| vrrp | VRRP |
| web-proxy | Web Proxy |
| winbox | Winbox |
| wireguard | Wireguard |
| wireless | 使用无线系统的一组通用服务 |
| www | Webfig HTTP 服务 |
| zerotier | ZeroTier |

所有参数请参阅 [`/tool/profile`](/docs/cli-reference/tool/profile) CLI 参考。
