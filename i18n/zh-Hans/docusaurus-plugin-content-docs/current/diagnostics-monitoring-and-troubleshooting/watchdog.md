---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/watchdog"
sidebar_position: 19
title: "Watchdog"
description: "Watchdog 在系统停止响应或某个 IP 地址停止响应 Ping 时重启路由器，并在软件故障后写入支持输出文件。"
tags:
  - 'watchdog'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/watchdog
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "memory"
---

Watchdog 在以下两种情况下会自动重启路由器，每种情况在 `/system/watchdog` 中都有独立设置：

- 软件 Watchdog 定时器在系统停止响应时重启路由器。该情况通常由硬件故障引起，重启可让设备自行恢复。该选项默认启用（`watchdog-timer=yes`）。
- Ping Watchdog 在某个 IP 地址停止响应 Ping 时重启路由器。该选项默认禁用（`watch-address=none`）。

Watchdog 重启是自动执行 `/system/reboot`，不是软件故障。当某项服务未按预期及时响应时，Watchdog 定时器会重启路由器。原因可能包括硬件损坏、某项服务的软件实现速度缓慢、DDoS 攻击、配置错误及其他原因。

## 当某个地址停止响应时重启 {#reboot-when-an-address-stops-answering}

远程路由器可能因上行链路或 VPN 中断而持续无法访问，直至有人重启，例如桅杆上的路由器无线链路挂死。当链路对端地址停止响应时，Ping Watchdog 会重启此类路由器：

```ros
/system/watchdog/set watch-address=192.0.2.1
```

使用可靠在线且可通过目标链路到达的地址，例如上行链路的网关。对于 VPN，应监测隧道内部地址，例如对端隧道地址，而非其公网地址：隧道中断时公网地址仍可能响应。若该地址因自身原因离线，会导致工作正常的路由器重启。

路由器在 `ping-timeout` 时间内向该地址发送 6 次 Ping（默认 1 分钟，即每 10 秒发送一次），若 6 次全部失败则重启路由器。启动后，路由器等待 `ping-start-after-boot`（默认 5 分钟）后才发送第一次 Ping。若路由器运行时长已超过 `ping-start-after-boot`，设置 `watch-address` 后将立即开始 Ping。

将 `ping-start-after-boot` 设置为长于启动后链路建立所需的时间，例如 VPN 或 LTE 连接所需时间。否则，路由器将在链路建立前重启。每次重启后，这段时间也可用于登录并设置 `watch-address=none`。

:::warning
如果该地址持续不可达，路由器将在每次启动后再次重启，间隔为 `ping-start-after-boot` 加上 `ping-timeout`：使用默认值时约为每 6 分钟一次。请谨慎选择地址，并保留其他访问方式，例如控制台访问，或从邻居设备通过 MAC Telnet 访问。
:::

要关闭 Ping Watchdog：

```ros
/system/watchdog/set watch-address=none
```

Ping Watchdog 将在该地址无响应期间持续重启。如需限制重启次数，或在地址停止响应时执行其他操作，请使用 [Netwatch](/docs/diagnostics-monitoring-and-troubleshooting/netwatch) 并配合脚本。

## 查看路由器重启原因 {#see-why-the-router-rebooted}

Ping Watchdog 重启后，日志显示以下条目（第一条的主题为 `system,error,critical`）：

```text
System rebooted because of ping watchdog timeout
router rebooted
```

Ping Watchdog 重启不会生成支持输出文件（`autosupout.rif`）。

## 崩溃后的支持输出 {#support-output-after-a-crash}

软件故障时，路由器会自动写入 `autosupout.rif`（`automatic-supout=yes`，默认启用），并将先前的文件重命名为 `autosupout.old.rif`。将这些文件连同问题说明一并发送至 MikroTik 支持部门。有关支持输出文件的详细信息，请参阅 [Supout.rif](/docs/getting-started/supout-rif)。

路由器也可以通过电子邮件发送此文件。例如，要通过 SMTP 服务器 `192.0.2.1` 将文件发送到 `support@example.com`：

```ros
/system/watchdog/set auto-send-supout=yes \
    send-email-to=support@example.com send-smtp-server=192.0.2.1
```

未设置 `send-email-from` 或 `send-smtp-server` 时，路由器使用 [`/tool/e-mail`](/docs/system-information-and-utilities/e-mail) 中的值。在 `auto-send-supout=no` 时，`print` 不显示电子邮件设置。

## 技术细节 {#technical-details}

### Ping 间隔 {#ping-interval}

各次 Ping 的间隔为 `ping-timeout` 除以 6：默认 `1m` 时为 10 秒，`2m` 时为 20 秒。第六次 Ping 失败后几秒即重启，因此重启发生在第一次 Ping 失败后约 `ping-timeout`。

旧版导出中，`ping-start-after-boot` 称为 `no-ping-delay`。

### 软件 Watchdog 定时器 {#software-watchdog-timer}

设置 `watchdog-timer=yes` 后，系统无响应 1 分钟时路由器将重启。设置 `watchdog-timer=no` 可关闭该功能。

所有参数请参阅 [`/system/watchdog`](/docs/diagnostics-monitoring-and-troubleshooting/watchdog) CLI 参考。
