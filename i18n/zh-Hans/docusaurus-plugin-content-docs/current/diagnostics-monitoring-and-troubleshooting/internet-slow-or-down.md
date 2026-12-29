---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/internet-slow-or-down"
title: "互联网慢或断开"
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/internet-slow-or-down
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
sidebar_label: "互联网慢或断开"
---

本页帮助定位问题所在：在运营商网络、路由器上，还是路由器与某台设备之间。这些命令适用于采用默认配置的家庭或办公路由器，其中 `ether1` 是互联网端口，`bridge` 是本地网络。在终端中运行它们，例如 WinBox 中的 **New Terminal**。

首先检查另一台通过网线连接到路由器的设备：

| 你看到的现象 | 从哪里开始 |
| :-- | :-- |
| 所有设备都无法上网 | 互联网已断开 |
| 仅 Wi-Fi 设备有问题 | 仅 Wi-Fi 速度慢 |
| 仅一台设备有问题 | 该设备的设置：其地址、网关和 DNS 服务器 |
| 网页无法打开，但部分应用程序能用 | 检查 DNS |
| 一切正常，但速度慢 | 互联网速度慢 |

## 互联网已断开 {#the-internet-is-down}

按顺序执行这些检查。第一项未通过的检查即指示问题所在。

### 检查地址 {#check-the-address}

如果服务商提供了用户名和密码，则连接使用 PPPoE。检查 PPPoE 客户端：

```ros
/interface/pppoe-client/monitor pppoe-out1 once
```

状态必须为 `connected`。如果不是，请参阅 [PPPoE 页面](/docs/virtual-private-networks/pppoe#troubleshoot)。使用 PPPoE 时，跳过 DHCP Client：即使连接正常，它也可能显示 `searching...`。

在其他连接中，路由器通常通过 DHCP 获取地址：

```ros
/ip/dhcp-client/print
```

- `STATUS` 列中显示 `bound`：路由器已获得地址。继续进行下一项检查。
- `searching...`：没有 DHCP Server 响应。检查 `ether1` 与提供商设备之间的网线，重启该设备，并向提供商询问是否发生故障。
- `stopped`，或列表为空：DHCP Client 已禁用或已被移除。如果提供商分配了固定地址，请将其与 `/ip/address/print` 中的列表进行比较。

### 检查互联网连接 {#check-the-connection-to-the-internet}

Ping 一个会响应 Ping 的互联网地址，例如 `1.1.1.1`：

```ros
/ping 1.1.1.1 count=4
```

如果有回复，连接正常。继续检查 DNS。如果没有回复，查看默认路由：

```ros
/ip/route/print where dst-address=0.0.0.0/0
```

- 没有带标志 `A` 的路由：路由器不知道将流量发送到哪里。检查 DHCP 或 PPPoE 客户端的 `add-default-route`。
- 带标志 `A` 的路由：Ping 其 `GATEWAY` 列中的地址。如果网关有响应而互联网没有，问题很可能出在提供商的网络中。[Traceroute](/docs/diagnostics-monitoring-and-troubleshooting/traceroute#find-where-the-path-breaks) 显示数据包能到达多远。有些网关不响应 Ping。

### 检查 DNS {#check-dns}

DNS 将名称转换为地址。当它失败时，网页无法打开，尽管连接正常：

```ros
[admin@MikroTik] > :put [:resolve mikrotik.com]
failure: dns server failure (:resolve; line 1)
[admin@MikroTik] > /ping mikrotik.com count=1
failure: resolve failed (/tool/ping; line 1)
```

DNS 正常时，第一条命令会输出一个地址。如果失败，请使用 `/ip/dns/print` 查看路由器使用的服务器，并尝试其他服务器：

```ros
/ip/dns/set servers=1.1.1.1,8.8.8.8
```

如果路由器能解析名称而设备不能，请参阅 [检查并排查 DNS](/docs/network-management/dns#check-and-troubleshoot)。

### 检查路由器后面的设备 {#check-the-devices-behind-the-router}

如果路由器能访问互联网而设备不能，源 NAT 规则或防火墙可能是原因。该规则必须存在，且不能带有标志 `X`（已禁用）或 `I`（无效）：

```ros
/ip/firewall/nat/print where chain=srcnat
```

请参阅 [首次配置](/docs/getting-started/first-time-configuration) 了解该规则。互联网连接的接口（例如 `pppoe-out1`）必须位于该规则使用的 `WAN` 列表中：使用 `/interface/list/member/print` 检查。

## 互联网速度慢 {#the-internet-is-slow}

### 确认链路是否已满 {#find-out-if-the-link-is-full}

当下载或上传占满链路时，其他所有应用程序的数据包会在队列中等待。网页、游戏和通话会变慢，尽管没有任何故障。Ping 可以显示这种情况。在无人使用互联网时运行它，再在速度慢时运行一次：

```ros
/ping 1.1.1.1 count=5
```

如果仅在链路使用时时间明显更高或回复丢失，则链路已满。如果结果相同，继续检查路由器。

在以下示例中，203.0.113.1 是互联网上的主机。这里没有人使用链路：

```ros
[admin@MikroTik] > /ping 203.0.113.1 count=5
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 203.0.113.1                                56  63 832us     
    1 203.0.113.1                                56  63 832us     
    2 203.0.113.1                                56  63 788us     
    3 203.0.113.1                                56  63 937us     
    4 203.0.113.1                                56  63 897us     
    sent=5 received=5 packet-loss=0% min-rtt=788us avg-rtt=857us 
   max-rtt=937us 
```

这是下载占满链路时的相同 Ping。回复几乎需要一秒钟，且部分丢失：

```ros
[admin@MikroTik] > /ping 203.0.113.1 count=5
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 203.0.113.1                                56  63 960ms651us
    1 203.0.113.1                                56  63 709ms554us
    2 203.0.113.1                                56  63 979ms542us
    3 203.0.113.1                                                  timeout     
    4 203.0.113.1                                                  timeout     
    sent=5 received=3 packet-loss=40% min-rtt=709ms554us avg-rtt=883ms249us 
   max-rtt=979ms542us 
```

将互联网端口的当前速率与你所支付的速度进行比较：

```ros
/interface/monitor-traffic ether1
```

按 <kbd>Control</kbd>+<kbd>C</kbd> 停止。`rx-bits-per-second` 是下载，`tx-bits-per-second` 是上传。如果其中一项接近你的连接速度，找出使用它的设备。在本地网络的 [Torch](/docs/diagnostics-monitoring-and-troubleshooting/torch#find-the-host-that-uses-the-bandwidth) 中，`TX` 是设备下载的内容，`RX` 是设备上传的内容：

```ros
/tool/torch bridge src-address=0.0.0.0/0 duration=20s
```

Torch 运行时，路由器会关闭 FastTrack，CPU 负载可能上升。

当链路满载时，为保持连接可用，将流量限制为略低于链路速度，并在设备间共享，参见 [CAKE](/docs/firewall-and-quality-of-service/queues/queue-types/cake)。要限制单个设备，参见 [Simple queue](/docs/firewall-and-quality-of-service/queues/simple-queue)。简单队列不会限制 FastTracked 连接，因此请先在这些页面上完成 FastTrack 步骤。

### 查明路由器是否繁忙 {#find-out-if-the-router-is-busy}

在通过网线连接的计算机上运行速度测试，并同时查看路由器的 CPU：

```ros
/tool/profile cpu=all duration=10
```

如果测试期间某个核心接近 100%，则路由器就是瓶颈。[Profiler](/docs/diagnostics-monitoring-and-troubleshooting/profiler) 页面解释列表中的名称。在默认配置中，FastTrack 规则会降低转发流量的 CPU 负载。确认没有人禁用它：

```ros
/ip/firewall/filter/print where action=fasttrack-connection
```

被禁用的规则带有标志 `X`。如果使用简单队列，该规则可能被有意禁用：保持禁用状态，否则队列对大部分流量将停止工作。

### 检查网线和端口 {#check-the-cable-and-the-port}

损坏的电缆会降低端口速度。查看互联网端口和慢速计算机端口的 `rate`：

```ros
/interface/ethernet/monitor ether1 once
```

如果支持 1 Gbps 的端口显示 `100Mbps`，请更换电缆，并检查另一端的设备是否支持更高速度。[Ethernet](/docs/wired-connections/ethernet#detect-cable-problems) 页面说明如何测试电缆。

### 某些页面无法打开，或停止加载 {#some-pages-do-not-open-or-stop-loading}

如果 Ping 正常，但只有部分网页失败，原因可能是 MTU：大数据包无法通过路径。这种情况主要发生在 PPPoE 和 VPN 连接中。请参阅 [查找路径 MTU](/docs/diagnostics-monitoring-and-troubleshooting/ping#find-the-path-mtu)。

## 仅 Wi-Fi 速度慢 {#slow-on-wi-fi-only}

如果一台有线连接的计算机速度很快，而 Wi-Fi 速度慢，请查看已连接设备的信号：

```ros
/interface/wifi/registration-table/print
```

如果 Wi-Fi 接口名为 `wlan1`，使用 `/interface/wireless/registration-table/print`。

信号弱的设备速度低，例如 `-80` 比 `-50` 弱得多。将其移近接入点，或增加另一个接入点。如果信号良好，其他网络可能使用相同信道，参见 [Scan the air](/docs/wireless/wifi#scan-the-air)。频率扫描会断开 Wi-Fi 设备，因此请从有线连接的计算机运行它。

## 联系提供商或 MikroTik 支持时 {#when-you-contact-the-provider-or-mikrotik-support}

记录问题发生的时间、是否影响有线连接的设备，以及本页检查的结果。如需联系 MikroTik 支持，请在问题出现时创建 [supout.rif](/docs/getting-started/supout-rif) 文件。
