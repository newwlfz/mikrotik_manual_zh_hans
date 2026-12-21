---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/netwatch"
sidebar_position: 10
title: "Netwatch"
description: "Netwatch 使用简单的 ICMP、TCP、HTTP、HTTPS 或 DNS 探测，按可配置的间隔和阈值监控网络主机，并在主机上线或下线时运行脚本。"
tags:
  - 'netwatch'
  - 'icmp'
  - 'scripting'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/netwatch
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

Netwatch 监控网络中主机的状态，并在主机状态发生变化时运行脚本。每个探测项监控一台主机，具有状态（在首次测试完成前为 `unknown`，之后为 `up` 或 `down`）、测试统计信息以及自身的 interval 和 timeout。

可用的探测类型有六种：

- **simple** - 每次测试发送一个 ICMP echo request。这是旧版 RouterOS 中 Netwatch 的工作方式；包括此类型在内的所有探测类型，默认均为 `interval=10s`。
- **icmp** - 每次测试发送一系列 ICMP echo request（默认 10 个），提供往返时间、抖动和丢包统计信息，并可配置失败阈值。
- **tcp-conn** - 测试能否与某个端口建立 TCP 连接。
- **http-get** - 请求一个页面，并检查 HTTP 响应码和响应时间。
- **https-get** - 与 `http-get` 类似，但通过 HTTPS 进行。
- **dns** - 发送 DNS 查询，并检查是否返回所请求的记录。

每个探测项都需要 `host`。对于 `simple`、`icmp`、`tcp-conn`、`http-get` 和 `https-get` 探测项，`host` 可以是 IP 地址、DNS 名称、带 VRF 后缀的地址（`192.0.2.1@vrf1`），或带接口的链路本地 IPv6 地址（`fe80::1%ether1`）。对于 `dns` 探测项，`host` 是要解析的域名。

## Simple 探测 {#simple-probe}

简单探测会定期发送一个 ICMP echo request，以检查主机是否可达。仅适用常规探测参数。

对 Google 的公共 DNS 解析器执行 Ping，并记录状态变化：

```ros
/tool/netwatch/add host=8.8.8.8 \
    up-script=":log info \"Ping to 8.8.8.8 successful\"" \
    down-script=":log info \"Ping to 8.8.8.8 failed\""
```

首次测试在添加或启用探测约 3 秒后运行（默认的 `start-delay`），状态变化会被记录（主题为 `netwatch,info`），并运行匹配的脚本：

```ros
[admin@MikroTik] > /log/print where message~"8.8.8.8"
 2026-10-09 09:57:10 netwatch,info event up [ type: simple, host: 8.8.8.8 ]
 2026-10-09 09:57:10 script,info Ping to 8.8.8.8 successful
```

WinBox 中的同一探测（**Tools > Netwatch**）。脚本位于探测的 **Up** 和 **Down** 标签页中：

![Up tab of the simple Netwatch probe for 8.8.8.8 in WinBox with the up script](/img/b364b8c377c82f8c.webp)

## ICMP 探测 {#icmp-probe}

`icmp` 探测类型会在每次测试中发送多个 ICMP echo request，并根据 `thr-*` 阈值评估结果。它是 `simple` 探测的高级版本：可以监视往返时间、抖动或丢包率，而不只是简单的可达性。

监视到 8.8.8.8 的平均往返时间，并在其超过 10 ms 时使探测失败：

```ros
/tool/netwatch/add host=8.8.8.8 type=icmp thr-avg=10ms \
    up-script=":log info \"rtt average is \$\"rtt-avg\" us\"" \
    down-script=":log info \"8.8.8.8 down: \$\"loss-percent\"% loss\""
```

脚本可以读取探测的统计数据，例如 `rtt-avg` 和 `loss-percent`。往返时间值以微秒为单位传递给脚本：

```ros
[admin@MikroTik] > /log/print where message~"8.8.8.8"
 2026-10-09 09:57:11 netwatch,info event up [ type: icmp, host: 8.8.8.8 ]
 2026-10-09 09:57:11 script,info rtt average is 9739 us
```

同一探测收集到的统计数据：

```ros
[admin@MikroTik] > /tool/netwatch/print stats
1  type=icmp host=8.8.8.8 status=up since=2026-10-09 09:57:11 done-tests=1
   failed-tests=0 sent-count=10 response-count=10 loss-count=0 loss-percent=0%
   rtt-min=9ms686us rtt-max=9ms935us rtt-avg=9ms739us rtt-jitter=249us
   rtt-stdev=121us
```

使用 `thr-loss-count` 时，Netwatch 还可以在数据包序列结束之前报告判定结果：`early-failure-detection=yes` 在丢包计数使故障确定后立即报告 `down`，`early-success-detection=yes` 则在剩余数据包无法再越过阈值时立即报告 `up`。未使用 `thr-loss-count` 时，只有该序列中的所有数据包都已统计完毕才能确定结果，因此提前检测选项主要与该阈值配合使用才有意义。

即使不设置任何阈值，阈值也有默认值（例如 `thr-avg=100ms`），因此一条缓慢但仍可用的链路在使用普通 `type=icmp` 探测时也可能报告 `down`；请提高阈值，或查看 `print stats` 以确认是哪一项阈值被触发。

在 WinBox 中的同一探测：

![Host tab of the ICMP Netwatch probe for 8.8.8.8 in WinBox with Thr. Avg set to 10 ms](/img/ca43c6aed7653b44.webp)

## TCP-conn 探测 {#tcp-conn-probe}

`tcp-conn` 探测类型用于检查路由器能否与某台主机的指定端口建立 TCP 连接。当需要监控特定服务而非通过 ICMP 监控设备的整体可用性时，请使用该类型。连接时间存储在 `tcp-connect-time` 中，`thr-tcp-conn-time` 会在握手耗时过长时判定探测失败。

检查 8.8.8.8 的 DNS 服务是否在端口 53 上接受 TCP 连接：

```ros
/tool/netwatch/add host=8.8.8.8 type=tcp-conn port=53 \
    up-script=":log info \"TCP handshake to 8.8.8.8:53 successful\"" \
    down-script=":log info \"TCP handshake to 8.8.8.8:53 failed\""
```

```ros
[admin@MikroTik] > /log/print where message~"8.8.8.8"
 2026-10-09 09:57:10 netwatch,info event up [ type: tcp_conn, host: 8.8.8.8 ]
 2026-10-09 09:57:10 script,info TCP handshake to 8.8.8.8:53 successful
```

在 WinBox 中执行相同的探测：

![TCP Netwatch probe for port 53 in WinBox](/img/79980d58ff16c187.webp)

## HTTP-GET 探测 {#http-get-probe}

`http-get` 探测类型向主机发送 HTTP GET 请求，并将返回的 HTTP 状态码与配置的 `http-codes` 范围（默认 `100-299`）进行比对。与 ICMP 或 TCP 探测不同，它会验证应用层可用性：Web 服务必须给出应答，而不仅仅是接受连接。常用于监控网站或 API 的可用性。响应码存储在 `http-status-code` 中，响应时间存储在 `http-resp-time` 中；`thr-http-time` 会使响应过慢的探测判定为失败。

请求 mikrotik.com (159.148.172.205) 的首页并记录响应码：

```ros
/tool/netwatch/add host=159.148.172.205 type=http-get \
    up-script=":log info \"Probe up, code \$\"http-status-code\"\"" \
    down-script=":log info \"Probe down, code \$\"http-status-code\"\""
```

探测失败的原因是 mikrotik.com 返回重定向（302），而该状态码超出默认接受范围 `100-299`。如需同时接受重定向，请扩大范围，例如 `http-codes=100-399`（使用 `100-299,302` 这样的范围列表也可以）。日志输出：

```ros
[admin@MikroTik] > /log/print where message~"159.148.172.205"
 2026-10-09 09:59:01 netwatch,info event down [ type: http_get, host: 159.148.172.205 ]
 2026-10-09 09:59:01 script,info Probe down, code 302
```

WinBox 中的同一探测：

![Up tab of the HTTP-GET Netwatch probe for 159.148.172.205 in WinBox with the up script](/img/2275424d6895aca8.webp)

## HTTPS-GET 探测 {#https-get-probe}

`https-get` 探测类型与 `http-get` 相同，但使用 HTTPS 而非 HTTP，并增加 `check-certificate` 和 `certificate` 参数，用于 [TLS 证书](/docs/authentication-authorization-accounting/certificates) 校验。

监控路由器自身的 `www-ssl` 服务，该服务通过 [WebFig](/docs/management-tools/webfig) 提供 HTTPS 访问：

```ros
/tool/netwatch/add host=127.0.0.1 type=https-get \
    up-script=":log info \"HTTPS WebFig is enabled\"" \
    down-script=":log info \"HTTPS WebFig is disabled\""
```

要使探测启动，必须启用 `www-ssl` 并配置证书；使用普通的自签名证书时，保留 `check-certificate=no`：

```ros
[admin@MikroTik] > /log/print where message~"WebFig"
 2026-10-09 09:57:10 netwatch,info event up [ type: https_get, host: 127.0.0.1 ]
 2026-10-09 09:57:10 script,info HTTPS WebFig is enabled
```

WinBox 中的同一探测：

![HTTPS-GET Netwatch probe for 127.0.0.1 in WinBox](/img/1e6b20cef194e69a.webp)

## DNS 探测 {#dns-probe}

`dns` 探测类型会解析 `host` 名称，并检查是否返回所请求的 `record-type`（A、AAAA、MX 或 NS）。通过 `dns-server` 可选择要查询的服务器；否则使用 [`/ip/dns`](/docs/network-management/dns) 中配置的服务器。结果存储在只读的 `ip`、`ip6`、`mail-servers` 和 `name-servers` 值中。

`dns-server` 接受纯 IPv4 或 IPv6 地址，不接受 `8.8.8.8@vrf1` 这样的 VRF 后缀。在 `host` 名称上添加 VRF 后缀同样无济于事：查询的 VRF 来自上游服务器，而不是 `host` 或 `dns-server`。要查询 VRF 内的服务器，请将带 VRF 限定的地址添加到 [`/ip/dns`](/docs/network-management/dns#vrf) 的上游服务器中，并将 `dns-server` 保持未设置。探测随后会使用路由器的解析器及这些上游服务器。这会更改路由器所有 DNS 查询的上游服务器，而不仅是此探测。设置 `dns-server` 后，查询将遵循主路由表。

使用 Google 的公共 DNS 服务器解析 mikrotik.com 并记录该地址：

```ros
/tool/netwatch/add host=mikrotik.com type=dns \
    dns-server=8.8.8.8 record-type=A \
    up-script=":log info \"A type record found: \$ip\"" \
    down-script=":log info \"No A type record found\""
```

```ros
[admin@MikroTik] > /log/print where message~"record"
 2026-10-09 09:57:10 netwatch,info event up [ type: dns, host: mikrotik.com ]
 2026-10-09 09:57:10 script,info A type record found: 159.148.172.205
```

WinBox 中的相同探测：

![DNS Netwatch probe for mikrotik.com in WinBox](/img/65b91b0c127c4543.webp)

## Scripts

Netwatch 在探测状态发生变化时运行脚本，因此 RouterOS 可以自动做出响应：切换到备用路由、重启隧道、发送[电子邮件](/docs/system-information-and-utilities/e-mail)或写入日志条目（请参阅[脚本编写文档](/docs/developer-guides/scripting)）：

- `up-script` 在状态从 `down` 或 `unknown` 变为 `up` 时运行（除非 `ignore-initial-up=yes` 抑制首次状态转换，例如重启后）；
- `down-script` 在状态从 `up` 或 `unknown` 变为 `down` 时运行（除非 `ignore-initial-down=yes`）；
- `test-script` 在每次探测测试后运行。

在脚本内部，探测项的值以变量形式提供，例如 `host`、`type`、`status`（已是新状态）和 `done-tests`。包含 `-` 的名称必须使用 `$"..."` 加引号，例如 `$"rtt-avg"`；往返时间值以微秒为单位报告。

脚本以内部 `*sys` 用户身份在其独立环境中运行，与其他用户、[scheduler](/docs/system-information-and-utilities/scheduler) 及其他探测项相互隔离：在 Netwatch 脚本中设置的全局变量在其他任何位置均不可见。

:::warning
Netwatch 脚本仅限使用 `read`、`write`、`test` 和 `reboot` 策略。详情请参阅[脚本权限](/docs/developer-guides/scripting#script-permissions)。
:::

如果仍要运行此类命令，请将其放入 `/system/script` 下的脚本中，为该脚本配置独立的 `policy` 和 `dont-require-permissions=yes`，并在 Netwatch 脚本中通过 `/system/script/run <name>` 调用：这样它就会按该脚本自身的策略运行，而不是按 Netwatch 的策略运行。这会关闭该脚本的权限检查，因此请保持脚本简短，并仅授予其所需的策略（参见 [dont-require-permissions](/docs/developer-guides/scripting/scripting-tips-and-tricks#be-careful-when-using-dont-require-permissions)）。

状态变化以 `netwatch,info` 主题记录日志。带 `name` 的探测会记录该名称（`event up [ my-probe ]`），未命名的探测则记录其类型和主机（`event up [ type: icmp, host: 198.51.100.1 ]`）。如需查看每项测试的详细信息，请添加使用 `netwatch,debug` 主题的日志规则（参见 [logging](/docs/diagnostics-monitoring-and-troubleshooting/log)）。

## 检查与故障排除 {#check-and-troubleshoot}

查看探测状态和上次测试的统计信息：

```ros
/tool/netwatch/print stats
```

`status` 显示判定结果，`since` 显示上次状态变化的时间，`done-tests`/`failed-tests` 为历史计数器。按类型给出的值仅涵盖上次测试，例如 ICMP 的 `rtt-*` 或 HTTP-GET 的 `http-status-code`。

出现意外 `down` 状态的常见原因：

- 查看之前发生过短暂中断：`since` 显示上次状态变化，`failed-tests` 统计失败次数，`netwatch,info` 日志保存历史记录。
- ICMP 阈值：主机有响应，但 `rtt-avg` 或其他值越过某个 `thr-*` 阈值，请将 `print stats` 的结果与阈值进行比较。
- HTTP 探测：响应码不在 `http-codes` 中（重定向默认视为 down），或响应慢于 `thr-http-time`。
- DNS 探测：NXDOMAIN 或 `dns-server` 不可达均视为 down；适用探测自身的 `timeout`，不受 `/ip/dns` 超时影响。

## 技术细节 {#technical-details}

- 如需让探测不立即开始测试，可使用 `start-delay`（在添加和启用时生效；默认 3s）和 `startup-delay`（重启后生效；默认 5m）。
- 日志行中探测类型使用下划线拼写：`tcp-conn` 探测记录 `type: tcp_conn`，`http-get` 探测记录 `http_get`。
- 使用 `src-address` 时，探测从指定的路由器地址发出；当该地址不再位于路由器上（例如 PPP 链路已断开）时，探测会报告 `down`，脚本可据此针对可用的上行链路而不是仅可达的主机做出响应。
- 当 ICMP 数据包串无法容纳在探测的时间安排内（`interval < (packet-count - 1) * packet-interval + timeout`）时，RouterOS 会记录“packet train not fitting in interval”警告，并在内部延长所使用的间隔。
- Simple、ICMP、TCP-conn 和 HTTP/HTTPS-GET 探测在发送时均设置“don't fragment”标志。因此，增大 `packet-size` 的 `icmp` 探测只有在整条路径都能承载该大小的数据包时才会得到应答，这有助于排查 [path MTU 问题](/docs/hardware/mtu-in-routeros)。

有关所有属性、只读值及其默认值，请参阅 CLI 参考中的 [`/tool/netwatch`](/docs/diagnostics-monitoring-and-troubleshooting/netwatch)。
