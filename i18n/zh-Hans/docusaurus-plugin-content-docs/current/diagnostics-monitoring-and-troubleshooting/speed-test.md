---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/speed-test"
sidebar_position: 6
title: "速度测试"
description: "速度测试通过远程路由器的带宽测试服务器，在一次运行中测量两台 MikroTik 路由器之间的双向 Ping、抖动以及 TCP 和 UDP 吞吐量。"
tags:
  - 'speed-test'
  - 'bandwidth'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/speed-test
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "速度测试"
---

速度测试通过一条命令测量本路由器与另一台 MikroTik 路由器之间的链路：通过 Ping 测试延迟和抖动，然后测试两个方向上的 TCP 和 UDP 吞吐量。该功能连接至另一台路由器的带宽测试服务器，并在吞吐量结果旁显示两台路由器的 CPU 占用率。使用该功能可检查两个站点之间的链路、无线回程链路或 VPN 隧道能达到的实际性能。如需测试单个协议或单个方向，或设置数据包大小和速率限制，请改用[带宽测试](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test)。

## 前提条件 {#prerequisites}

- 带宽测试服务器运行在远端路由器上。它默认启用，设置为 `authenticate=yes`（`/tool/bandwidth-server`）。
- 远端路由器上有一个用于测试的用户，属于具有 `test` 和 `winbox` 策略的组。默认的 `read` 和 `full` 组均具有这两项策略。
- 防火墙允许测试通过：远端路由器接受来自测试路由器的 ICMP（默认防火墙已允许）、TCP 端口 2000 和 UDP 端口 2000-65535，测试路由器接受来自远端路由器的 UDP。
- [Device mode](/docs/system-information-and-utilities/device-mode) 允许在两台路由器上使用 `bandwidth-test`。使用 `/system/device-mode/print` 检查（`bandwidth-test: yes`）。大多数出厂即带 device mode 的路由器使用 `home` 或 `basic` 模式，这两种模式会关闭该功能（CCR 和 1100 系列路由器出厂为 `advanced`）。启用它需要能够物理接触路由器。

要限制哪些路由器可以对路由器运行测试，请设置其带宽测试服务器的 `allowed-addresses4` 和 `allowed-addresses6`。测试用户的 `address` 设置不会限制带宽测试登录。不要在可被 Internet 访问的路由器上设置 `authenticate=no`。

## 测试到另一台路由器的链路 {#test-the-link-to-another-router}

要检查路由器 A（192.168.88.1）到路由器 B（192.168.88.2）的链路实际性能，请在路由器 B 上添加一个用于测试的用户。仅包含 `test` 和 `winbox` 策略的用户组即可：

```ros
/user/group/add name=speedtest policy=test,winbox
/user/add name=speedtest group=speedtest password=YourStrongPassword
```

在路由器 A 上运行测试。使用要测量的路径上路由器 B 的地址：对于 VPN，使用路由器 B 的隧道地址。该测试在整个持续期间占满链路，因此链路用户会察觉到影响。`test-duration=5s` 使测试的每个部分持续 5 秒，足以进行快速检查。使用默认时长时，整个测试约需 1 分钟；在高延迟链路上，请使用默认时长或更长时长：

```ros
/tool/speed-test address=192.168.88.2 test-duration=5s \
    user=speedtest password=YourStrongPassword
```

路由器在测试期间更新结果。测试结束时，会显示：

```ros
              status: done
      time-remaining: 0s
    ping-min-avg-max: 225us / 265us / 432us
  jitter-min-avg-max: 0s / 29us / 164us
                loss: 0% (0/100)
        tcp-download: 930Mbps local-cpu-load:71%
          tcp-upload: 932Mbps local-cpu-load:61% remote-cpu-load:79%
        udp-download: 924Mbps local-cpu-load:46% remote-cpu-load:52%
          udp-upload: 953Mbps local-cpu-load:56% remote-cpu-load:43%
```

不再需要测试用户时，在路由器 B 上删除该用户及其用户组：

```ros
/user/remove speedtest
/user/group/remove speedtest
```

## 开放防火墙以便通过互联网进行测试 {#open-the-firewall-for-a-test-over-the-internet}

当远程路由器只能通过互联网访问且位于默认防火墙之后时，两台路由器都需为测试添加规则。在本例中，路由器 A（198.51.100.10）运行测试，路由器 B（203.0.113.20）为远程路由器。

在路由器 B 上，允许来自路由器 A 的 TCP 端口 2000 以及测试使用的 UDP 端口：

```ros
/ip/firewall/filter/add chain=input action=accept protocol=tcp \
    src-address=198.51.100.10 dst-port=2000 \
    comment="Speed test from router A" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
/ip/firewall/filter/add chain=input action=accept protocol=udp \
    src-address=198.51.100.10 dst-port=2000-65535 \
    comment="Speed test from router A" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

在路由器 A 上，允许来自路由器 B 的 UDP 流量。缺少此规则时，路由器 A 的默认防火墙会丢弃路由器 B 发送的 UDP 流量，结果中将没有 `udp-download` 行：

```ros
/ip/firewall/filter/add chain=input action=accept protocol=udp \
    src-address=203.0.113.20 comment="Speed test to router B" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

测试完成后，在路由器 B 上删除这些规则：

```ros
/ip/firewall/filter/remove [find comment="Speed test from router A"]
```

在路由器 A 上：

```ros
/ip/firewall/filter/remove [find comment="Speed test to router B"]
```

## 解读结果 {#read-the-results}

| 行 | 显示内容 |
| :-- | :-- |
| `ping-min-avg-max` | 所有 Ping 的最短、平均和最长往返时间。 |
| `jitter-min-avg-max` | 各次 Ping 之间往返时间的变化量：最小值、平均值和最大值。 |
| `loss` | 以百分比表示的丢失 Ping 数，后接丢失数和已发送的 Ping 数：`(0/100)` 表示 100 个 Ping 中未丢失任何 Ping。 |
| `tcp-download`, `udp-download` | 从远程路由器到本路由器的吞吐量。 |
| `tcp-upload`, `udp-upload` | 从本路由器到远程路由器的吞吐量。 |
| `local-cpu-load`, `remote-cpu-load` | 测试该部分期间本路由器和远程路由器的 CPU 负载。`tcp-download` 仅显示本地负载。 |

下载和上传均以运行该测试的路由器为参照方向。

Ping 测试在吞吐量测试部分之前执行，此时链路处于空闲状态，因此无法显示负载下的延迟。

吞吐量为该测试所有连接的总和：默认使用 20 个 TCP 连接（CPU 核心数超过 20 的路由器使用更多连接），UDP 部分也使用多个流。单个连接获得的吞吐量可能更低，例如在使用 bonding 或按连接负载均衡时，每个连接只走一条路径。

## 结果受 CPU 限制 {#results-limited-by-the-cpu}

测试期间路由器 CPU 接近满负载时，结果以以下内容开头：

```text
;;; results can be limited by cpu, note that traffic generation/termination performance might not be representative of forwarding
;;; performance
```

生成和接收测试流量消耗的路由器 CPU 资源多于转发相同流量。出现该警告时，测试结果显示路由器作为流量源端和目的端时的处理上限。链路以及仅经路由器转发的流量可承载更多流量。如需测量作为被测设备的路由器或交换机，请在该设备两侧各选择一台其他路由器，在这两台路由器之间运行测试，使测试流量通过该设备。

在两个站点之间，结果还取决于双方的互联网连接：一个站点的上行即另一个站点的下行。通过 VPN 时，加密还将增加两台路由器的 CPU 负载。

## 故障排查 {#troubleshoot}

- 每条吞吐量结果行均显示 `authentication failed`：用户名或密码错误，测试用户所属用户组缺少 `test` 或 `winbox` 策略，或未指定 `user`。未指定 `user` 时，命令不发送用户名，仅设置了 `authenticate=no` 的服务器接受该请求。Ping 部分仍会运行，测试仍会持续完整时长。
- `loss: 100%`：远程路由器不响应 Ping 请求。检查地址及其路由路径。若仍出现吞吐量行，则说明路径或远程路由器过滤了 ICMP。
- 仅显示 Ping 结果，无吞吐量行：远程路由器的带宽测试服务器已关闭，其防火墙丢弃 TCP 端口 2000，或其 `allowed-addresses4` 或 `allowed-addresses6` 未包含本路由器。测试仍会运行全部阶段。
- 显示 TCP 行，但缺失一条或两条 UDP 行：远程路由器或本路由器的防火墙丢弃了测试的 UDP 流量。本页防火墙章节包含两台路由器的规则。
- 命令失败并显示 `not allowed by device-mode`：Device mode 已在本路由器上禁用 `bandwidth-test`。参见 [Device mode](/docs/system-information-and-utilities/device-mode)。

## 技术细节 {#technical-details}

### 测试阶段 {#test-phases}

该测试按以下顺序运行五个阶段，并在 `status` 中显示：`ping`、`tcp download`、`tcp upload`、`udp download` 和 `udp upload`，然后为 `done`。`test-duration` 设置每个阶段的时长：默认 10 秒，最少 5 秒。路由器在各阶段之间暂停约 1 秒，因此使用默认设置时，测试总时长约为 55 秒。

### Ping 阶段 {#ping-phase}

Ping 阶段发送 ICMP 回显请求，速率为每秒 20 次：使用默认 `test-duration` 时发送 200 次 Ping，使用 `test-duration=5s` 时发送 100 次 Ping。

### 连接和端口 {#connections-and-ports}

TCP 部分使用 `connection-count` 个 TCP 连接，范围为 1 到 255。默认值为 20；当运行测试的路由器超过 20 个 CPU 核心时，则使用其 CPU 核心数：64 核路由器使用 64 个连接，即使远程服务器的核心数更少。远程服务器的会话列表（`/tool/bandwidth-server/session/print detail`）以 `tcp-connection-count` 显示该数量。TCP 连接使用远程路由器的端口 2000。UDP 部分使用远程路由器上从 `allocate-udp-ports-from`（默认值为 2000）开始递增的端口。

有关所有参数，请参阅 [`/tool/speed-test`](/docs/diagnostics-monitoring-and-troubleshooting/speed-test) 和 [`/tool/bandwidth-server`](/docs/cli-reference/tool/bandwidth-server) CLI 参考。
