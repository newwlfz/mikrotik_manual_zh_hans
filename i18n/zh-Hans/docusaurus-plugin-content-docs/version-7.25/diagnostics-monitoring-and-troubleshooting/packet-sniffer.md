---
title: "Packet Sniffer"
description: 'The RouterOS packet sniffer: capture packets on the router, filter them, watch them live in the console, save them to a pcapng file for Wireshark or stream them to a PC over TZSP, and know what the sniffer cannot see.'
tags:
  - 'packet-sniffer'
  - 'filtering'
source: https://manual.mikrotik.com/docs/7.25/diagnostics-monitoring-and-troubleshooting/packet-sniffer
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T03:36:19.340Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

数据包嗅探器会捕获路由器接收、发送和转发的数据包。使用该工具可诊断网络问题：设备是否发送了请求并获得响应、哪些数据包到达某个接口，以及某种协议的交互过程是怎样的。可在控制台中实时查看数据包，将数据包保存到文件供 [Wireshark](https://www.wireshark.org/) 使用，或在捕获期间将其流式传输到 PC。

该嗅探器将捕获的数据包保存在内存中，默认上限为 100 KiB。由过滤器决定捕获哪些数据包；未设置过滤器时，会捕获每个接口上的所有流量，在负载较高的路由器上会很快占满内存。捕获文件包含用户的流量，请按其他私有数据处理这些文件。

## 捕获数据包并在 Wireshark 中打开 {#capture-packets-and-open-them-in-wireshark}

一台 IP 地址为 192.168.88.50 的计算机无法打开网站。对该计算机的地址设置过滤器，在 LAN 网桥上启动嗅探器，复现该问题，停止嗅探器，并将数据包保存到文件：

```ros
/tool/sniffer/start interface=bridge ip-address=192.168.88.50/32
/tool/sniffer/stop
/tool/sniffer/save file-name=capture.pcap
```

在 LAN 侧捕获：在 WAN 接口上，源 NAT 已将计算机的地址替换为路由器的地址。

从路由器的文件中下载 `capture.pcap`（WinBox 或 WebFig 中的 Files 菜单，或 `scp admin@192.168.88.1:capture.pcap .`），并在 Wireshark 中打开该文件。该文件为 pcapng 格式，与其扩展名无关，并记录每个数据包的接口、方向以及纳秒分辨率的时间戳。

若要在嗅探器运行时将数据包写入文件，请先设置文件名：

```ros
/tool/sniffer/set file-name=capture.pcap file-limit=10000KiB
/tool/sniffer/start interface=bridge ip-address=192.168.88.50/32
```

每次启动都会覆盖该文件。当文件达到 `file-limit` 时，嗅探器将停止写入，但继续运行。对于长时间捕获，请将文件写入 USB 磁盘或 [RAM 磁盘](/docs/storage/tmpfs)，而不要写入路由器的闪存，路径示例为 `file-name=usb1/capture.pcap`。要停止写入文件，请设置 `file-name=""`。

## 实时查看数据包 {#watch-packets-live}

`quick` 在控制台中实时显示匹配的数据包，且不更改设置。按下 <kbd>Q</kbd> 或达到 `duration` 时停止运行；`proplist` 用于选择列。要查看路由器 ether1 接口上的 DHCP Client 是否收到响应，请按端口过滤：DHCP Client 启动时没有地址，因此按地址过滤会遗漏其最初的数据包：

```ros
/tool/sniffer/quick interface=ether1 port=bootps,bootpc duration=10s \
    proplist=time,dir,src-address,dst-address,size
```

```text
Columns: TIME, DIR, SRC-ADDRESS, DST-ADDRESS, SIZE
TIME      DIR  SRC-ADDRESS                DST-ADDRESS                SIZE
4.922348  ->   192.168.88.24:68 (bootpc)  192.168.88.1:67 (bootps)    342
4.923657  <-   192.168.88.1:67 (bootps)   192.168.88.24:68 (bootpc)   342
```

`TIME` 表示自启动起的秒数，`<-` 标记接收的数据包，`->` 标记发送的数据包。未指定 `interface` 时，经网桥进出路由器的数据包会出现两次：一次在网桥上，一次在网桥端口上。sniffer 已启动时，`quick` 无法运行。

## 在控制台查看抓包结果 {#look-at-a-capture-in-the-console}

执行 `stop` 后，捕获的数据包在内存中保留 10 分钟，或者保留到下一次 `start`，可通过四个菜单查看这些数据包。将其保存到文件以长期保留：

```ros
/tool/sniffer/packet/print
```

```text
Columns: TIME, INTERFACE, SRC-ADDRESS, DST-ADDRESS, IP-PROTOCOL, SIZE, CPU
#  TIME      INTERFACE  SRC-ADDRESS    DST-ADDRESS    IP-PROTOCOL  SIZE  CPU
0  1.191491  bridge     192.168.88.1   192.168.88.10  icmp           70    3
1  1.191726  bridge     192.168.88.10  192.168.88.1   icmp           70    0
2  2.193866  bridge     192.168.88.1   192.168.88.10  icmp           70    2
3  2.194027  bridge     192.168.88.10  192.168.88.1   icmp           70    0
```

`/tool/sniffer/protocol/print` 按协议、IP 协议和端口统计数据包数和字节数，并显示其在捕获总量中的占比。`/tool/sniffer/host/print` 按地址显示速率、峰值速率和总字节数，每项均包含两个值：发往该地址的值和来自该地址的值。速率在捕获停止时计算：

```text
Columns: ADDRESS, RATE, PEAK-RATE, TOTAL
#  ADDRESS        RATE           PEAK-RATE      TOTAL
0  192.168.88.1   560bps/560bps  560bps/560bps  280/280
1  192.168.88.10  560bps/560bps  560bps/560bps  280/280
```

`/tool/sniffer/connection/print` 列出 TCP 连接，并显示每个方向的字节数、重传次数和 MSS：

```text
Columns: SRC-ADDRESS, DST-ADDRESS, BYTES, RESENDS, MSS
# SRC-ADDRESS          DST-ADDRESS              BYTES     RESENDS  MSS
0 192.168.88.1:55042   192.168.88.10:80 (http)  104/1536  0/0      1460/1460
```

若要查看当前哪些主机占用带宽最多，请改用 [Torch](/docs/diagnostics-monitoring-and-troubleshooting/torch)：该功能实时显示速率。

## 将数据包流式传输到 Wireshark {#stream-packets-to-wireshark}

该嗅探器可通过 TaZmen Sniffer Protocol (TZSP) 将捕获的每个数据包发送到 PC，从而在捕获过程中于 Wireshark 中显示数据包。将 PC 的地址设置为 `streaming-server`（端口默认为 37008），并启用 `filter-stream`：

```ros
/tool/sniffer/set streaming-enabled=yes streaming-server=192.168.88.10 \
    filter-stream=yes
/tool/sniffer/start interface=ether1
```

仅指定 `interface` 时，该嗅探器将流式传输 ether1 的全部流量。每个捕获的数据包都会再次封装在未加密的 UDP 数据包中穿越网络，因此对繁忙接口进行流式传输会增加通往 PC 的路径负载。

`filter-stream=yes` 可防止嗅探器捕获其自身的流数据包。未设置该选项时（默认值为 `no`），若流通过被嗅探的接口发出，嗅探器将捕获流数据包并再次流式传输，从而形成循环。设置为 `yes` 时，即使流式传输关闭，嗅探器还会排除与 PC 之间的 ICMP 数据包。

在 Wireshark 中，使用捕获过滤器 `udp port 37008` 在 PC 的网络接口上捕获数据，或使用显示过滤器 `udp.port==37008` 仅显示该数据流。Wireshark 解码 TZSP 数据包，并显示其中捕获的帧：

![Wireshark display filter bar with the filter udp.port==37008](/img/f97b4838589f3f84.webp)

要停止流式传输，请设置 `streaming-enabled=no`；该设置在更改前保持有效。

## 选择要捕获的内容 {#choose-what-to-capture}

使用 `/tool/sniffer/set` 设置过滤器，使其适用于每次捕获；或在单次运行时将过滤器传递给 `start` 或 `quick`。参数名称为过滤器名称去掉 `filter-` 前缀（`interface`、`ip-address`、`port`），以及用于 `filter-vlan` 的 `vlan-id`。传入参数时，仅应用指定的过滤器；未重复指定的已保存过滤器在此次运行中将被忽略。不传入参数时，将应用已保存的过滤器；可使用 `/tool/sniffer/print` 查看这些过滤器，并使用 `/tool/sniffer/reset` 清除所有设置。

- `filter-interface` - 要嗅探的接口。为空表示所有接口。
- `filter-ip-address`、`filter-src-ip-address`、`filter-dst-ip-address` 以及 IPv6 和 MAC 地址变体 - 匹配任一方向的地址，即源地址或目标地址。对于流的一个方向，请使用源地址和目标地址过滤器。
- `filter-port`、`filter-src-port`、`filter-dst-port` - 端口，按编号或名称指定（`ssh`、`dns`、`bootps`）。
- `filter-ip-protocol`、`filter-mac-protocol` - 协议，按名称或编号指定。
- `filter-vlan` - 承载带标记帧的端口的 VLAN ID。地址和协议过滤器匹配标记内的数据包。在 VLAN 接口本身，数据包未带标记。
- `filter-direction` - `rx` 表示在嗅探的接口上接收的数据包，`tx` 表示发送的数据包，`any`（默认）表示两者。
- `filter-operator-between-entries` - 使用 `or`（默认）时，数据包匹配某个过滤器的任一项即视为匹配；使用 `and` 时，数据包必须匹配所有项，例如，`ip-address=192.168.88.50/32,192.168.88.1/32` 中的两个地址都必须匹配。

使用逗号分隔多个值。在值前加上 `!` 可将其排除。不同过滤器始终组合使用：仅当数据包匹配所有已设置的过滤器时，才捕获该数据包。

嗅探器最多在内存中保留 `memory-limit` 限额的数据包。使用 `memory-scroll=yes`（默认）时，内存已满时新数据包会替换最旧的数据包，因此内存中保留的是最新数据包：问题出现后立即停止嗅探器。使用 `no` 时，嗅探器保留最先捕获的数据包，不再存储后续数据包。`only-headers=yes` 仅保留和保存数据包头，可在相同内存或文件中存储更多数据包。将 `memory-limit` 设置为远低于路由器可用内存的值（`/system/resource/print`）。

所有设置请参阅 CLI 参考中的 [`/tool/sniffer`](/docs/cli-reference/tool/sniffer)。

## What the sniffer sees

- The sniffer captures received packets before the firewall and NAT, and sent packets after them. It shows packets that the firewall then drops, as received only, and it shows the addresses and ports as they are on the wire.
- While the sniffer runs, the router turns off IPv4 [fast path](/docs/firewall-and-quality-of-service/packet-flow-in-routeros#fast-path), and with it FastTrack, so forwarded traffic takes more CPU.
- Packets that a bridge forwards in hardware (hardware offloading) never reach the router's CPU and are not captured; flooded packets, such as broadcast, multicast and unknown unicast, can be.
- Unicast traffic between wireless clients with client-to-client forwarding does not pass the sniffer.
- Packets of the [traffic generator](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator) are not visible on the same interface unless its `fast-path` parameter is set.

## Technical details

- The packet list shows the time in seconds since the start of the capture, with microseconds.
- `save` and `file-name` write pcapng files from RouterOS 7.20; earlier versions wrote pcap. The traffic generator's `inject-pcap` reads pcapng files from RouterOS 7.21.
- The TZSP stream uses TZSP version 1 with Ethernet encapsulation and carries each captured frame complete.
