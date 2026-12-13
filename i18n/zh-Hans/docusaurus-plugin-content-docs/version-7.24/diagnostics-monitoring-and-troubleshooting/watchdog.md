---
title: "Watchdog"
description: 'The Watchdog page in RouterOS configuration allows setting up system reboots triggered by unresponsive IP addresses or software lockups, with options for ping monitoring and automatic support output file generation via email.'
tags:
  - 'watchdog'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/watchdog
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T06:42:12.400Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**子菜单：** `/system/watchdog`

该菜单用于配置系统在特定 IP 地址无响应，或检测到软件已失去响应时重启。检测通过以下两种方式进行：

- 软件 Watchdog 定时器（通常由硬件故障引起）：设备可通过重启自行恢复。
- Ping watchdog 可监控与特定 IP 地址的连通性，并触发重启功能。

:::info
**注意：** 这是两种不同的 Watchdog 功能，且各自有独立的设置。默认情况下，软件 Watchdog 处于启用状态，ping Watchdog 处于禁用状态。可通过指定 IP 地址启用 ping Watchdog，也可通过取消设置 Watchdog Timer 选项来禁用软件 Watchdog。

**重要：** **注意：** Watchdog 重启并非系统故障。此类重启也不会生成 autosupout 文件。Watchdog 重启是操作系统在某个服务响应速度不及预期时自动触发的 `/system/reboot`。其原因可能包括硬件损坏、某些服务的软件实现较慢、DDoS 攻击、配置错误等。
:::

## 属性 {#properties}

| 属性 | 说明 |
| :-- | :-- |
| **auto-send-supout**（*yes \| no*；默认值：**no**） | 支持输出文件自动生成后，可通过电子邮件发送。 |
| **automatic-supout**（*yes \| no*；默认值：**yes**） | 发生软件故障时，将自动生成名为“autosupout.rif”的文件。原有的“autosupout.rif”文件将重命名为“autosupout.old.rif”。 |
| **no-ping-delay**（*time*；默认值：5m） | 指定在尝试访问 watch-address 之前等待的时长。 |
| **ping-timeout**（*time*；默认值：60s） | 指定在“no-ping-delay”之后，对设备进行 6 次 Ping 的时间间隔。 |
| **send-email-from**（*string*；默认值：） | 用于发送支持输出文件的发件人电子邮件地址。未设置时，将使用 `/tool/e-mail` 中设置的值。 |
| **send-email-to**（*string*；默认值：） | 用于接收支持输出文件的收件人电子邮件地址。 |
| **send-smtp-server**（*string*；默认值：） | 用于发送支持输出文件的 SMTP 服务器地址。未设置时，将使用 `/tool/e-mail` 中设置的值。 |
| **watch-address**（*IP*；默认值：） | 如果对指定 IP 地址连续 6 次 Ping 均失败，系统将重启。设置为 none 时，此功能将禁用。默认情况下，如果已设置 watch-address 且该地址不可达，路由器将每 6 分钟重启一次。 |
| **watchdog-timer**（*yes \| no*；默认值：**yes**） | 指定系统无响应达一分钟时是否重启。 |

## 快速示例 {#quick-example}

To make the system generate a support output file and send it automatically to support@example.com through the 192.0.2.1 in case of a software crash:

```ros
[admin@MikroTik] /system/watchdog/set auto-send-supout=yes \
\... send-email-to=support@example.com send-smtp-server=192.0.2.1
[admin@MikroTik] /system/watchdog> print
      watch-address: none
     watchdog-timer: yes
      no-ping-delay: 5m
   automatic-supout: yes
   auto-send-supout: yes
   send-smtp-server: 192.0.2.1
      send-email-to: support@example.com
```
