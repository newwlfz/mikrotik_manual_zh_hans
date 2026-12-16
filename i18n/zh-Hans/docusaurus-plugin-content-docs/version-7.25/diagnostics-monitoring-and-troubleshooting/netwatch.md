---
title: "Netwatch"
description: "Netwatch 通过 ICMP、TCP、HTTP、DNS 和简单 Ping 等多种探测类型监控网络主机。它支持为状态变化自定义脚本，并支持 VRF 和链路本地 IPv6 地址，且可配置阈值和间隔设置。"
tags:
  - 'netwatch'
  - 'icmp'
  - 'scripting'
source: https://manual.mikrotik.com/docs/7.25/diagnostics-monitoring-and-troubleshooting/netwatch
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T03:36:19.340Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

[*Netwatch CLI References*](/docs/cli-reference/tool/netwatch)

Netwatch 监控网络中主机的状态。监控可通过以下探测类型完成：  
1) [**Simple**](#simple-probe) - 使用 ping，不使用高级指标  
2) [**ICMP**](#icmp-probe) - 对指定的 IP 地址或主机执行 ping，并可选择调整阈值
3) [**TCP-conn**](#tcp-conn-probe) - 测试 TCP 连接  
4) [**HTTP-GET**](#http-get-probe) - 向正在监控的服务器发送请求
5) [**HTTPS-GET**](#https-get-probe) - 向正在监控的服务器发送请求
6) [**DNS**](#dns-probe) - 向 DNS 服务器发送 DNS 查询并检查响应。  

## 通用配置信息 {#general-configuration-information}

本节介绍适用于所有 Netwatch 探测类型的信息。

* 始终使用 Netwatch 的默认值，**即使用户未定义这些值**。可配置变量列表（含默认值）以及只读/统计变量可在 [Netwatch CLI 参考页面](/docs/cli-reference/tool/netwatch) 中查看。请务必检查默认变量是否适合你的使用场景。

* 对于所有探测类型，`host` 变量都是必填项，因为它定义了应监控设备的地址。

* Netwatch 探测可根据探测状态变化执行脚本，使 RouterOS 能够动态调整路由器配置或发送通知（*详情请参阅 [脚本文档](/docs/developer-guides/scripting)*）。Netwatch 支持三种脚本类型，每种类型在不同条件下执行：

  * 当状态从 **Unknown**（*取决于 `ignore-initial-up` 变量；详情请参阅 [CLI 参考](/docs/cli-reference/tool/netwatch)*）或 **Down** 变为 **Up** 时，执行 `up-script`；
  * 当状态从 **Unknown**（*取决于 `ignore-initial-down` 变量；详情请参阅 [CLI 参考](/docs/cli-reference/tool/netwatch)*）或 **Up** 变为 **Down** 时，执行 `down-script`；
  * 每次探测测试时都会执行 `test-script`。

* 如果未为 probe 指定脚本，仍可在日志中查看 probe 状态变化。启用 [logging](/docs/diagnostics-monitoring-and-troubleshooting/log) 的 `info` 主题时，probe 标识信息和状态变化将打印到日志中。详细的 probe 统计信息和配置将打印到 `debug` 主题级别。

* 可以查看统计信息，并在脚本编写中使用这些变量。请注意，包含“-”的变量必须按如下方式书写，例如，"done-tests" 应写作 $"done-tests"

* Netwatch 以 *sys 用户身份执行脚本，因此，例如 [scheduler](/docs/system-information-and-utilities/scheduler) 或其他用户将无法读取 Netwatch 脚本中定义的任何全局变量。

* Netwatch 仅限于 *read,write,test,reboot* [脚本策略](/docs/developer-guides/scripting)。如果脚本所有者没有足够权限执行脚本中的某条命令，则该脚本不会被执行。如果脚本的策略超出 *read,write,test,reboot*，则脚本同样不会被执行。请确保脚本未超出上述策略。

* 可以在 *`/system/scripts`* 菜单下禁用对 RouterOS 脚本的权限检查（[脚本编写文档](/docs/developer-guides/scripting)）。当 Netwatch 没有足够权限执行脚本时，这很有用，但会降低整体安全性。建议改为为脚本分配适当的权限。

* Simple、ICMP、HTTP 和 TCP-connect 探测在发送时均设置了“不分片”（DF）标志。使用 ICMP 探测时，可以设置 `packet-size`，配合 DF 标志，可用于辅助[路径 MTU 发现](/docs/hardware/mtu-in-routeros)。

:::warning
Netwatch 脚本仅限使用 `read`、`write`、`test` 和 `reboot` 策略。详情请参阅[脚本权限](/docs/developer-guides/scripting#script-permissions)。
:::

## Simple 探测 {#simple-probe}

定期发送简单的 ICMP ping 请求，以检查主机是否可用。该探测类型仅适用通用探测参数。

### 配置示例 {#configuration-example}

简单的探测配置，用于检查 Google DNS 服务，并通过脚本记录探测状态的变化。

```ros
/tool/netwatch/add host=8.8.8.8 up-script=":log info \"Ping to 8.8.8.8 successful\"" down-script=":log info \"Ping to 8.8.8.8 failed\""
```

在本示例中，配置一个简单探测，以检查 8.8.8.8 是否可通过 ping 访问。探测状态发生变化时，将根据状态变化的类型创建日志条目。

下面展示同一配置示例在 [WinBox](/docs/management-tools/winbox) 视图而非 CLI 中的样子。

![netwatch_01_simple_probe_example_winbox](/img/35c3e779718b3382.webp)

在日志记录部分，可以看到 Netwatch 执行了脚本。下面的示例展示了 `up-script` 的执行以及 Netwatch 状态的变化。在这种情况下，必须启用 `info` 主题的日志记录，这些日志条目才会显示。

```ros
[admin@MikroTik] > /log/print where message~"8.8.8.8"
 2026-06-10 14:48:17 netwatch,info event up [ type: simple, host: 8.8.8.8 ]
 2026-06-10 14:48:17 script,info Ping to 8.8.8.8 successful
```

## ICMP 探测 {#icmp-probe}

`simple` 探测类型的更高级版本，同样使用 ICMP 数据包检查主机状态。与 `simple` 探测类型相比，`ICMP` 允许更复杂的阈值配置，并且可以发送多个 ICMP ping 数据包，而不只是一个。

### 配置示例 {#configuration-example-1}

本示例展示如何使用 `ICMP` 探测阈值，该示例使用 `thr-avg` 阈值监控到服务器的平均往返时间。

```ros
/tool/netwatch/add host=8.8.8.8 type=icmp thr-avg=10ms up-script=":log info \"rtt average is \$\"rtt-avg\", threshold passed, ping to 8\
    .8.8.8 successful\"" down-script=":if (\$\"loss-percent\" < 85) do={ :log info \"rtt average i\
    s \$\"rtt-avg\", which is higher then threshold, please check connection\" } else={ :\
    log info \"Ping to 8.8.8.8 failed\"}"
```

探测通过 ping 检查 8.8.8.8 是否可达，并额外验证 `rtt-avg` 值小于 10 ms。`up-script` 和 `down-script` 在执行时都会记录 `rtt-avg` 值，但当 `down-script` 由 85% 或更高的丢包触发时除外。这样可区分因丢包导致的探测失败与因未满足配置阈值而导致的失败。

下面展示同一配置示例在 [WinBox](/docs/management-tools/winbox) 视图而非 CLI 中的样子。

![netwatch_02_ICMP_probe_example_winbox](/img/fc9860af2c64f65d.webp)

下面的示例展示 `up-script` 的执行以及 Netwatch 状态变化。如所示，平均 RTT 值以微秒为单位的原始值传递，因此在编写 Netwatch 脚本时务必考虑这一点。

```ros
 2026-06-17 10:31:01 netwatch,info event up [ type: icmp, host: 8.8.8.8 ]
 2026-06-17 10:31:01 script,info rtt average is 7686, threshold passed, ping to 8.8.8.8 successful
```

## TCP-conn 探测 {#tcp-conn-probe}

`tcp-conn` 探测类型用于检查路由器能否在特定 TCP 端口上与主机建立 TCP 连接。这样可监控设备上的特定服务，而不是通过 ICMP 监控设备的整体可用性。

### 配置示例 {#configuration-example-2}

本示例使用 `tcp-conn` 探测类型检查 8.8.8.8 的 DNS 端口是否可用。

```ros
/tool/netwatch/add host=8.8.8.8 type=tcp-conn port=53 up-script=":log info \"TCP handshake to 8.8.8.8:53 successful\"" down-script=":log info \"TCP handshake to 8.8.8.8:53 failed\""
```

`tcp-conn` 探测专门检查 TCP 端口 53（DNS 端口）能否与路由器完成 TCP 握手。

下面展示同一配置示例在 [WinBox](/docs/management-tools/winbox) 视图而非 CLI 中的样子。

![netwatch_03_TCP_probe_example_winbox](/img/79980d58ff16c187.webp)

## HTTP-GET 探测 {#http-get-probe}

`http-get` 探测会向指定主机执行 HTTP-GET 请求，并验证返回的 HTTP 状态码和响应时间。与 ICMP 或 TCP 探测不同，它会验证应用层可用性，确保 Web 服务确实在响应。当响应码落在配置的 `http-codes` 范围内，且响应时间在配置的阈值内时，该探测即视为成功。常用于监控网站或 API 的可用性。

### 配置示例 {#configuration-example-3}

在此示例中，探测项会尝试从 159.148.172.205 上的 mikrotik.com 获取 HTTP 响应，并记录响应代码。

 ```ros
 /tool/netwatch/add host=159.148.172.205 type=http-get down-script=":log info \"Probe down, response code: \$\"http-status-code\"\"" up-script=":log info \"Probe up, response code: \$\"http-status-code\"\""
 ```

下面展示同一配置示例在 [WinBox](/docs/management-tools/winbox) 视图而非 CLI 中的样子。

![netwatch_04_httpget_probe_example_winbox](/img/34194a20300b4f6c.webp)

在此日志示例中可以看到，探测项已进入 down 状态，因为它未达到 100-299 的状态码阈值，并收到了 302 状态码，原因是 mikrotik.com 尝试将探测项重定向到 HTTPS。

```ros
 2026-06-19 14:09:26 netwatch,info event down [ type: http_get, host: 159.148.172.205 ]
 2026-06-19 14:09:26 script,info Probe down, response code: 302
```

## HTTPS-GET 探测 {#https-get-probe}

`https-get` 探测类型与 `http-get` 探测类型相同，唯一区别是它使用 HTTPS 而不是 HTTP。例如，这样可让探测执行额外的 [TLS/SSL 证书](/docs/authentication-authorization-accounting/certificates) 校验。

### 配置示例 {#configuration-example-4}

在本示例中，探测监视路由器自身的 `www-ssl` 服务。`www-ssl` 服务用于通过 [WebFig](/docs/management-tools/webfig) 提供对路由器的 HTTPS 访问。（[更多信息](/docs/system-information-and-utilities/services)）

```ros
 /tool/netwatch/add host=127.0.0.1 type=https-get down-script=":log info \"HTTPS WebFig is disabled\"" up-script=":log info \"HTTPS WebFig is enabled\""
```

探测会尝试从路由器的本地地址（`127.0.0.1`）获取 HTTPS 响应。为确保此探测正常工作，请确认 `www-ssl` 服务已配置有效的 [TLS/SSL 证书](/docs/authentication-authorization-accounting/certificates)。

下面展示同一配置示例在 [WinBox](/docs/management-tools/winbox) 视图而非 CLI 中的样子。

![netwatch_05_httpsget_probe_example_winbox](/img/1e6b20cef194e69a.webp)

## DNS 探测 {#dns-probe}

`dns` 探测类型用于检查指定的域名能否由 DNS 服务器解析。如果 DNS 服务器为请求的域名返回有效记录，则该探测被视为 `Up`。

### 配置示例 {#configuration-example-5}

在此配置示例中，探测项使用 Google 的公共 DNS 服务器检查 mikrotik.com 的 A 记录。

```ros
 /tool/netwatch/add host=mikrotik.com type=dns dns-server=8.8.8.8 record-type=A down-script=":log info \"No A type record found\"" up-script=":log info \"A type record found: \$ip\""
```

如图所示，`host` 设置为 `mikrotik.com`，`dns-server` 配置为 `8.8.8.8`，以覆盖在 [`/ip/dns`](/docs/network-management/dns) 中配置的 DNS 服务器，并将 `record-type` 设置为 `A`，用于查询 IPv4 地址记录。

下面展示同一配置示例在 [WinBox](/docs/management-tools/winbox) 视图而非 CLI 中的样子。

![netwatch_06_dns_probe_example_winbox](/img/65b91b0c127c4543.webp)

下面的示例展示了 up-script 的执行以及 Netwatch 状态的变化。

```ros
 2026-06-29 10:10:55 netwatch,info event up [ type: dns, host: mikrotik.com ]
 2026-06-29 10:10:55 script,info A type record found: 159.148.172.205
```
