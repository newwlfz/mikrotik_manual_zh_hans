---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/bandwidth-test"
sidebar_position: 5
title: "带宽测试"
description: "带宽测试用于测量两台 MikroTik 路由器之间的 TCP 或 UDP 吞吐量：/tool/bandwidth-test 中的客户端向另一台路由器的带宽测试服务器发送数据或从该服务器接收数据。本文涵盖前提条件、固定速率或最大速率测试、结果解读和服务器安全加固。"
tags:
  - 'bandwidth'
  - 'throughput'
  - 'tcp'
  - 'udp'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:47:46.515Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "带宽测试"
---

带宽测试用于测量两个 MikroTik 路由器之间的吞吐量。一台路由器上的客户端（`/tool/bandwidth-test`）连接到另一台路由器的带宽测试服务器（`/tool/bandwidth-server`），发送或接收 TCP 或 UDP 流量，并每秒显示一次速率。使用该功能可检查无线或 WAN 链路，或查找路径上的瓶颈。

如需在一次运行中同时测量双向延迟、抖动以及 TCP 和 UDP 吞吐量，请使用 [速度测试](/docs/diagnostics-monitoring-and-troubleshooting/speed-test)。

:::warning
未设置速率限制的测试将占用路径可提供的全部带宽以及路由器大量的 CPU 时间，导致链路上的其他流量、路由协议和管理访问受到影响。在正在使用的链路上，应设置速率限制，或在链路空闲时进行测试。
:::

## 前提条件 {#prerequisites}

在运行服务器的路由器上：

- 带宽测试服务器已启用。默认启用，并要求身份验证：

  ```ros
  [admin@MikroTik] > /tool/bandwidth-server/print
                    enabled: yes
               authenticate: yes
    allocate-udp-ports-from: 2000
               max-sessions: 100
         allowed-addresses4:
         allowed-addresses6:
  ```

- [Device mode](/docs/system-information-and-utilities/device-mode) 允许在服务器和客户端上执行带宽测试：`/system/device-mode/print` 显示 `bandwidth-test: yes`。大多数出厂即带 Device mode 的路由器使用 `home` 或 `basic` 模式，这些模式会将其关闭（CCR 和 1100 系列路由器出厂为 `advanced`）。启用它需要物理接触路由器，因此在将路由器安装到远程站点之前请先检查。
- 服务器上供客户端登录使用的用户，且该用户属于同时具有 `test` 和 `winbox` 策略的组；服务器会检查这两项。默认的 `read` 和 `full` 组均包含这两项，因此现有管理员也可使用。仅包含这两项策略的组就足够：

  ```ros
  /user/group/add name=btest policy=test,winbox
  /user/add name=btest group=btest password=change-this-password
  ```

- 防火墙接受来自客户端的 TCP 端口 2000 和 UDP 端口 2000-65535。默认防火墙会从 WAN 侧丢弃这些端口；当服务器仅可通过互联网访问时，按 [为通过互联网的测试开启防火墙](/docs/diagnostics-monitoring-and-troubleshooting/speed-test#open-the-firewall-for-a-test-over-the-internet) 为测试添加规则，测试完成后删除这些规则。

在客户端上，`receive` 和 `both` 方向的 UDP 测试要求服务器的 UDP 数据包能够到达：位于 NAT 或防火墙之后且防火墙会丢弃此类数据包的客户端将无法接收到任何数据。这种情况下请使用 TCP，或在客户端上允许接收来自服务器的 UDP 数据包。

测试完成后，删除测试用户（`/user/remove btest` 和 `/user/group/remove btest`）以及添加的任何防火墙规则。

## 测试链路 {#test-a-link}

要检查无线链路在每个方向上是否可承载 50 Mbit/s 且不独占链路，请在两个方向上设置速率限制：

```ros
[admin@MikroTik] > /tool/bandwidth-test address=10.0.0.2 user=btest \
    password=change-this-password protocol=tcp direction=both \
    local-tx-speed=50M remote-tx-speed=50M duration=10s
                status: done testing
              duration: 11s
            tx-current: 50.3Mbps
  tx-10-second-average: 49.9Mbps
      tx-total-average: 49.9Mbps
            rx-current: 51.3Mbps
  rx-10-second-average: 49.8Mbps
      rx-total-average: 49.8Mbps
           random-data: no
             direction: both
      connection-count: 20
        local-cpu-load: 9%
       remote-cpu-load: 0%
```

`local-tx-speed` 限制客户端发送速率，`remote-tx-speed` 限制服务器发送速率。未指定 `duration` 时，测试将持续运行，直至按下 <kbd>Control</kbd>+<kbd>C</kbd>。

### 检查链路数据包丢失 {#check-a-link-for-packet-loss}

要检查链路是否能无丢失地达到指定速率，请按该速率发送 UDP 并查看 `lost-packets`：

```ros
[admin@MikroTik] > /tool/bandwidth-test address=10.0.0.2 user=btest \
    password=change-this-password direction=receive \
    remote-tx-speed=500M duration=10s
                status: done testing
              duration: 11s
            rx-current: 491.1Mbps
  rx-10-second-average: 486.2Mbps
      rx-total-average: 486.2Mbps
          lost-packets: 3
           random-data: no
             direction: receive
               rx-size: 1500
      connection-count: 20
        local-cpu-load: 3%
       remote-cpu-load: 6%
```

使用 491 Mbit/s 发送 1500 字节数据包时，每秒约有 41,000 个数据包到达，因此过去 1 秒内丢失 3 个数据包相当于低于 0.01% 的丢失率。如果链路在低于自身容量的速率下丢失部分数据包，则表明链路存在问题，例如无线链路受到干扰。TCP 不会表现出此类丢失：它只会重新发送丢失的数据并降低速率。

大多数无线链路在两个方向之间共享空口时间。单独测试每个方向（`direction=transmit`，然后为 `direction=receive`），查看每个方向可获得的速率；使用 `direction=both`，查看链路的总速率。

### 测量最大吞吐量 {#measure-the-maximum-throughput}

在不设置速率限制的情况下，测试会尽可能多地发送数据：

```ros
[admin@MikroTik] > /tool/bandwidth-test address=10.0.0.2 user=btest \
    password=change-this-password protocol=tcp direction=both \
    duration=10s
                status: done testing
              duration: 10s
            tx-current: 920.3Mbps
  tx-10-second-average: 918.0Mbps
      tx-total-average: 918.0Mbps
            rx-current: 748.4Mbps
  rx-10-second-average: 674.0Mbps
      rx-total-average: 674.0Mbps
           random-data: no
             direction: both
      connection-count: 20
        local-cpu-load: 16%
       remote-cpu-load: 4%
```

TCP 显示 TCP 应用在该路径上可获得的速率：当数据包丢失或延迟时，TCP 会降低速率。默认的 20 个连接的结果是多个连接的总和；单个连接（`connection-count=1`）更接近单次下载，其速率受路径时延的限制更大。UDP 显示当发送端不降低速率时，路径实际传输的流量以及丢失的流量。默认测试为 UDP，由服务器发送（`direction=receive`）1500 字节的数据包：

```ros
[admin@MikroTik] > /tool/bandwidth-test address=10.0.0.2 user=btest \
    password=change-this-password duration=10s
                status: done testing
              duration: 11s
            rx-current: 957.3Mbps
  rx-10-second-average: 943.9Mbps
      rx-total-average: 943.9Mbps
          lost-packets: 18632
           random-data: no
             direction: receive
               rx-size: 1500
      connection-count: 20
        local-cpu-load: 5%
       remote-cpu-load: 7%
```

若要使用其他数据包大小进行测试，请设置 `local-udp-tx-size`（客户端）和 `remote-udp-tx-size`（服务器）。该大小指整个 IP 数据包（经 IPv4 时为 52 到 64000 字节）；大于路径上最小 MTU 的数据包将被分片。小数据包测试路径每秒转发的数据包数，大数据包测试路径每秒转发的比特数。

若要测试到路由器的 IPv6 链路本地地址，请添加接口：`address=fe80::34:23ff:fe6a:570c%ether1`。

## 解读结果 {#read-the-results}

- `tx-` 表示客户端发送的值，`rx-` 表示客户端接收的值。
- `current` 表示最近 1 秒的值，`10-second-average` 表示最近 10 秒的平均值，`total-average` 表示整个测试的平均值。
- UDP 计入整个 IP 数据包，包括报头。TCP 仅计入数据，因此 TCP 结果比链路流量低几个百分点，且反向的确认数据完全不计入。在无线链路中，确认数据还会占用空中时间。
- `lost-packets`（UDP）表示最近 1 秒内未到达的数据包数量，并非总数。客户端仅显示接收方向的该值（`receive` 和 `both`）；发送方向的该值显示在服务器会话列表中。
- `local-cpu-load` 和 `remote-cpu-load` 分别表示测试期间客户端和服务器的 CPU 负载。负载接近 100% 表示限制结果的是路由器，而不是链路。较低的值不能排除这种情况：单个 CPU 核心繁忙即可限制测试结果，而其他核心处于空闲状态，因此请检查 `/system/resource/cpu/print` 中的各个核心。
- `connection-count` 表示 TCP 连接数，或具有独立端口的 UDP 流数：为 20；若路由器的 CPU 核心数超过 20，则为 CPU 核心数。多个连接可将负载分散到各个 CPU 核心。

未限制速率时，UDP 发送端在最初约 1 秒内以最大速率发送，随后发送量超过接收端报告值。因此，在速率低于发送端的链路上，`lost-packets` 会持续大于 0，`rx-` 值即为该链路的吞吐量。要检测链路丢包，请将速率设置为低于该链路容量，参见“检测链路数据包丢失”。

要测试会压缩数据的链路，请设置 `random-data=yes`：测试随后发送无法压缩的数据。这会增加两端路由器的 CPU 时间，在 CPU 较慢的路由器上可能会限制测试结果。

## 测试路由器的转发能力 {#test-a-routers-forwarding-capacity}

生成和接收测试流量会占用客户端和服务器的 CPU 时间。要测量路由器的转发能力，不要从该路由器发起测试，也不要向该路由器发送测试：将三台路由器串联，在一端运行服务器，在另一端运行客户端，通过中间路由器进行测试。通过中间路由器路由两端路由器的子网，并观察 `local-cpu-load` 和 `remote-cpu-load`：当一端路由器接近 100% 时，限制结果的是该端路由器，而不是中间路由器。两端路由器必须能够发送和接收超过中间路由器转发量的流量。使用 1500 字节数据包测量比特率，使用小 UDP 数据包（`local-udp-tx-size=64`）测量数据包速率；数据包速率通常最先成为大多数路由器的瓶颈。当一对路由器无法使被测路由器满载时，使用更多路由器对或 [流量生成器](/docs/diagnostics-monitoring-and-troubleshooting/traffic-generator)。

## 保护服务器 {#secure-the-server}

服务器响应通过 TCP 端口 2000 访问的所有客户端。当 `authenticate=yes`（默认值）时，客户端必须使用具有 `test` 和 `winbox` 策略的用户登录。请勿在不受信任的网络可访问的路由器上设置 `authenticate=no`：否则任何人都可以对路由器及其链路施加负载。默认防火墙会从 WAN 侧丢弃 TCP 端口 2000；保持该设置，或仅接受已知地址的连接。

若仅接受来自已知地址的测试，请列出这些地址；其他客户端将收到 `can not connect`。用户自身的 `address` 设置不会限制带宽测试登录，请使用这些列表。当路由器具有 IPv6 地址时，也请设置 `allowed-addresses6`：

```ros
/tool/bandwidth-server/set allowed-addresses4=192.0.2.0/24 \
    allowed-addresses6=2001:db8::/32
```

关闭服务器：

```ros
/tool/bandwidth-server/set enabled=no
```

`max-sessions` 限制同时运行的测试数量（默认 100），与每个测试的连接数无关。单个测试使用的连接数也不能超过 `max-sessions`，因此该值应等于或大于客户端的 `connection-count`。

服务器在 `/tool/bandwidth-server/session` 中列出正在运行的测试（从服务器视角看，`send` 表示服务器发送）：

```ros
[admin@MikroTik] > /tool/bandwidth-server/session/print \
    proplist=protocol,direction,user,tx-current,rx-current
Columns: PROTOCOL, DIRECTION, USER, TX-CURRENT, RX-CURRENT
#  PROTOCOL  DIRECTION  USER   TX-CURRENT  RX-CURRENT
0  tcp       both       admin  624.1Mbps   917.2Mbps
```

## 故障排查 {#troubleshoot}

| 状态或现象 | 原因和解决方法 |
| :-- | :-- |
| `authentication failed` | 用户名或密码错误，或者服务器设置 `authenticate=yes` 时未指定用户。该用户必须在服务器上存在，并位于同时具有 `test` 和 `winbox` 策略的用户组中（在服务器上执行 `/user/group/print`）。 |
| `can not connect` | 服务器已关机或在 TCP 端口 2000 上不可达，客户端不在 `allowed-addresses4`/`allowed-addresses6` 中，或者服务器已运行 `max-sessions` 个测试。 |
| `disconnected` | 测试期间连接丢失，或者测试使用的连接数多于服务器的 `max-sessions`。 |
| `not allowed by device-mode` | 运行该测试的路由器上的 Device-mode 中设置了 `bandwidth-test: no`。 |
| UDP `receive` 测试显示 0 bps。 | 服务器的 UDP 数据包无法到达客户端：客户端位于 NAT 或防火墙之后。使用 TCP，或允许来自服务器的 UDP 流量。UDP `transmit` 测试在 NAT 之后也能正常工作。 |
| 结果低于链路速率，且 CPU 负载接近 100%。 | 路由器限制了测试；改为经路由器转发进行测试（参见“测试路由器的转发能力”）。 |

## 技术细节 {#technical-details}

### 端口和连接 {#ports-and-connections}

客户端向服务器的 2000 端口建立 TCP 连接（`/ip/service` 中的 `btest` 服务），登录后通过该连接交换测试结果。UDP 测试数据在两台路由器上均使用从 `allocate-udp-ports-from`（默认 2000）开始向上分配的端口：服务器端每个测试使用一个端口，客户端每个数据流使用一个端口。每台路由器都选用空闲端口，因此在其他测试运行期间，端口号会不断增大。TCP 测试使用 `connection-count` 个 TCP 连接连接到 2000 端口。服务器以 IPv4 映射 IPv6 形式显示 IPv4 客户端（`::ffff:` 之后的 IPv4 地址），例如 `::ffff:192.0.2.1`。

### 数据包大小和计数 {#packet-size-and-counting}

`local-udp-tx-size` 和 `remote-udp-tx-size` 设置 IP 数据包大小：1500 bytes 为 1472 bytes 的 UDP 数据。UDP 速率统计 IP 数据包，TCP 速率统计 TCP 数据。接口计数器还包含 Ethernet 报头，因此显示数值略大于测试数值。

所有参数请参阅 [`/tool/bandwidth-test`](/docs/diagnostics-monitoring-and-troubleshooting/bandwidth-test)、[`/tool/bandwidth-server`](/docs/cli-reference/tool/bandwidth-server) 和 [`/tool/bandwidth-server/session`](/docs/cli-reference/tool/bandwidth-server/session) 的 CLI 参考。
