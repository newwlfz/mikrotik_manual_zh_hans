---
title: "Scheduler"
description: 'The RouterOS scheduler runs commands or scripts at a set time, at an interval, at startup or on selected weekdays: nightly backups, time-of-day changes, update checks and notifications.'
tags:
  - 'scheduling'
  - 'script-execution'
  - 'time-interval'
source: https://manual.mikrotik.com/docs/7.25/system-information-and-utilities/scheduler
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T09:14:55.594Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

调度器按设定时间、按间隔重复、在路由器每次启动时，或在选定的工作日运行 RouterOS 命令或 `/system/script` 中的脚本。可用于夜间备份、按时间段切换接口或带宽限制、通知等任务。`/system/scheduler` 中的每个条目都包含调度计划以及要在 `on-event` 中运行的命令。

当 [device mode](/docs/system-information-and-utilities/device-mode) 为 `home` 时，调度器不可用；设备处于标记状态时，无法创建或启用条目。

## 每天运行脚本 {#run-a-script-every-day}

将命令保存为脚本，然后添加一个每天 03:00 运行该脚本的条目。以下脚本会保存二进制备份和配置导出，并覆盖前一晚生成的文件：

```ros
/system/script/add name=nightly-backup source={
    /system/backup/save name=nightly
    /export file=nightly
}
/system/scheduler/add name=nightly-backup start-time=03:00:00 interval=1d \
    on-event=nightly-backup
```

创建 `nightly-backup` 脚本后，在 WinBox 中通过 **System > Scheduler > New** 配置其计划：

1. 将 **Name** 设置为 `nightly-backup`，选择 **Start Date**，将 **Start Time** 设置为 `03:00:00`，并将 **Interval** 设置为 `1d` 以每天运行。将 **Days** 留空以允许每天运行。
2. 检查 **Policy** 并选择任务所需的权限。截图显示的是新建条目的默认值；请使用 Permissions 部分为脚本选择适当的权限。
3. 在 **On Event** 中输入 `nightly-backup`，保持选中 **Enabled**，然后选择 **OK**。**On Event** 也可以直接存放命令。

![WinBox new Scheduler entry with schedule fields, Policy permissions, and On Event commands](/img/f8081f122b7f6ded.webp)

保存后，在 Scheduler 列表中检查 **Next Run**，并使用 **Run Count** 查看该条目是否已运行。截图显示的是输入示例值之前的新建条目。

未提供 `start-date` 时，条目会在添加当天启动。`next-run` 显示下次运行时间，`run-count` 统计自上次启动以来的运行次数：

```ros
[admin@MikroTik] > /system/scheduler/print detail
0  name="nightly-backup" start-date=2026-09-25 start-time=03:00:00 interval=1d
   on-event=nightly-backup owner="admin"
   policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon
   run-count=0 next-run=2026-09-26 03:00:00
```

如需暂停某个条目而不将其删除，请使用 `/system/scheduler/disable nightly-backup` 将其禁用。如需加密备份文件，请在 `/system/backup/save` 中添加 `password=`。有关恢复文件的信息，请参阅[备份](/docs/getting-started/configuration-management/backup)。

## 无需脚本运行命令 {#run-commands-without-a-script}

`on-event` 可以直接存放命令。以下条目会在夜间关闭设备的所有 LED，并在早晨重新开启：

```ros
/system/scheduler/add name=leds-off start-time=22:00:00 interval=1d \
    on-event="/system/leds/settings/set all-leds-off=immediate"
/system/scheduler/add name=leds-on start-time=07:00:00 interval=1d \
    on-event="/system/leds/settings/set all-leds-off=never"
```

短命令很适合放在 `on-event` 中。较长的任务作为脚本更易于阅读和修改。

## 在启动时运行脚本 {#run-a-script-at-startup}

带有 `start-time=startup` 的条目会在路由器每次启动时运行。它在启动早期运行，此时接口尚未启动，DHCP client 也还没有地址，因此需要网络的脚本必须等待。以下脚本会等待默认路由处于活动状态（最多五分钟），然后发送电子邮件：

```ros
/system/script/add name=boot-notify source={
    :local tries 0
    :while (([:len [/ip/route/find where dst-address=0.0.0.0/0 active]] = 0) \
            && ($tries < 60)) do={
        :delay 5s
        :set tries ($tries + 1)
    }
    :local name [/system/identity/get name]
    :local version [/system/resource/get version]
    :local uptime [/system/resource/get uptime]
    /tool/e-mail/send to=admin@example.com subject=($name . " restarted") \
        body=("RouterOS " . $version . " started, uptime " . $uptime)
}
/system/scheduler/add name=boot-notify start-time=startup on-event=boot-notify
```

本页的电子邮件示例需要在 `/tool/e-mail` 中配置好可用的电子邮件服务器。请参阅 [电子邮件](/docs/system-information-and-utilities/e-mail)。

当 `interval` 非零时，`startup` 条目本身不会在启动时运行：首次运行发生在启动后经过一个间隔，之后该条目每隔一个间隔运行一次。要在启动时运行脚本并按固定间隔运行，请创建两个条目。

## 在选定的工作日运行 {#run-on-selected-weekdays}

`days` 用于将条目限制在选定的工作日。以下条目在周一至周五 08:00 开启访客 Wi-Fi 接口，并在 18:00 将其关闭。周末期间保持关闭：

```ros
/system/scheduler/add name=guest-wifi-on days=mon,tue,wed,thu,fri \
    start-time=08:00:00 on-event="/interface/enable guest-wifi"
/system/scheduler/add name=guest-wifi-off days=mon,tue,wed,thu,fri \
    start-time=18:00:00 on-event="/interface/disable guest-wifi"
```

在周五傍晚，接下来的运行时间为周五 18:00 和周一 08:00：

```ros
[admin@MikroTik] > /system/scheduler/print detail where name~"^guest-wifi"
3  name="guest-wifi-on" start-date=2026-09-25 start-time=08:00:00
   days=mon,tue,wed,thu,fri interval=0s on-event=/interface/enable guest-wifi
   owner="admin"
   policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon
   run-count=0 next-run=2026-09-28 08:00:00

4  name="guest-wifi-off" start-date=2026-09-25 start-time=18:00:00
   days=mon,tue,wed,thu,fri interval=0s on-event=/interface/disable guest-wifi
   owner="admin"
   policy=ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon
   run-count=0 next-run=2026-09-25 18:00:00
```

:::tip
如需按时间段允许或阻止流量，请使用 [firewall filter](/docs/cli-reference/ip/firewall/filter) 的 `time` 匹配器，而不要通过 scheduler 启用和禁用规则，例如 `time=08:00:00-18:00:00,mon,tue,wed,thu,fri`。这样规则会自动生效，无需 scheduler 条目。
:::

## 调度如何计算 {#how-the-schedule-is-calculated}

### 开始时间与间隔 {#start-time-and-interval}

首次运行发生在 `start-date` 和 `start-time`，它们默认是添加条目的时刻。之后，条目每隔 `interval` 运行一次。运行时间保持与开始时间加整数个间隔对齐，因此过去的开始时间会设定节奏：`start-time=00:00:00 interval=1h` 会在每个整点运行，无论条目是何时添加的。

当 `interval=0s`（默认值）时，条目只运行一次。它会保留在列表中，带有 `run-count=1`，且没有 `next-run`。

### Weekdays

未设置 `days` 时，不考虑星期几，间隔会跨午夜继续：`start-time=00:00:00 interval=17h` 的条目在第一天 00:00 和 17:00 运行，并在次日 10:00 运行。

设置 `days` 后，每个列出的日期都从 `start-time` 重新开始，条目按 `interval` 重复，直到当天结束。下一次运行是在下一个列出日期的 `start-time`。使用 `interval=0s` 时，条目在每个列出日期运行一次。`days=always` 将这些规则应用于每一天，而 `days=never` 会停止条目运行。

`1d` 或更长的间隔不支持与 `days` 一起使用。此类条目会显示提示 `multi-day intervals are not supported with active day scheduling`。如需每天运行一次，请使用 `interval=0s`。

### Entries due at the same time

同一时刻到期的条目会一起启动，顺序不固定。当任务必须按特定顺序运行时，请从单个脚本中依次调用它们。

### 重启与时钟 {#reboots-and-the-clock}

重启会将 `run-count` 重置为 0。计划任务遵循路由器的本地时间和时区，请参阅 [Clock](/docs/system-information-and-utilities/clock)。请保持时钟同步，例如使用 [NTP](/docs/system-information-and-utilities/ntp)；启动后，在时钟同步之前，它可能与实际时间不一致。

## Permissions

每个条目使用 `policy` 中的策略执行其命令。默认情况下，这些策略是添加该条目的用户的策略，并仅限于适用于脚本的策略。`owner` 显示该用户。如果命令需要的策略是该条目所不具备的，该命令会失败，日志中会显示 `not enough permissions (9)` 以及该条目的名称。

当 `on-event` 为脚本名称时，该脚本也会以该条目的策略运行。如果脚本自身的策略包含该条目不具备的权限，RouterOS 会拒绝运行该脚本。若要仅以脚本自身的策略运行脚本，请在 `on-event` 中使用 `/system/script/run <name> use-script-permissions`。请参阅 [Script permissions](/docs/developer-guides/scripting#script-permissions)。

## 更多示例 {#more-examples}

### 通过电子邮件发送每周备份 {#email-a-weekly-backup}

以下脚本每周日 02:00 保存一次加密备份，并将其作为电子邮件附件发送：

```ros
/system/script/add name=email-backup source={
    :local name [/system/identity/get name]
    /system/backup/save name=weekly password=ChangeThisPassword
    /tool/e-mail/send to=admin@example.com file=weekly.backup \
        subject=($name . " backup " . [/system/clock/get date]) \
        body="Weekly configuration backup."
}
/system/scheduler/add name=email-backup start-time=02:00:00 days=sun \
    on-event=email-backup
```

备份中包含密码、密钥和证书。请自行设置备份密码，并且只将该文件发送到你信任的邮箱。

### 获取新 RouterOS 版本通知 {#get-notified-about-new-routeros-versions}

以下脚本每天上午 09:00 检查是否有新的 RouterOS 版本。当有新版本可用时，它会向日志写入一条警告并发送电子邮件。检查在后台运行，因此脚本会等待 15 秒再读取结果：

```ros
/system/script/add name=update-check source={
    /system/package/update/check-for-updates once
    :delay 15s
    :if ([/system/package/update/get status] = "New version is available") do={
        :local name [/system/identity/get name]
        :local latest [/system/package/update/get latest-version]
        :log warning ("RouterOS " . $latest . " is available")
        /tool/e-mail/send to=admin@example.com \
            subject=($name . ": RouterOS " . $latest . " is available") \
            body="Install it with /system/package/update/install."
    }
}
/system/scheduler/add name=update-check start-time=09:00:00 interval=1d \
    on-event=update-check
```

该脚本仅报告新版本；请在您选择的时间安装，参见 [升级](/docs/getting-started/installation-and-upgrade/upgrade)。

### 每周更改访客 Wi-Fi 密码 {#change-the-guest-wi-fi-password-every-week}

以下脚本每周一 06:00 为 [WiFi](/docs/wireless/wifi) 安全配置文件 `guest` 设置新的随机密码，并通过电子邮件发送，例如发送到前台。字符集排除了容易混淆的字符，如 `0`、`O`、`1` 和 `l`：

```ros
/system/script/add name=guest-password source={
    :local chars "abcdefghjkmnpqrstuvwxyzABCDEFGHJKLMNPQRSTUVWXYZ23456789"
    :local pass [:rndstr length=12 from=$chars]
    /interface/wifi/security/set [find name=guest] passphrase=$pass
    /tool/e-mail/send to=reception@example.com subject="Guest Wi-Fi password" \
        body=("The guest Wi-Fi password for this week is " . $pass)
}
/system/scheduler/add name=guest-password start-time=06:00:00 days=mon \
    on-event=guest-password
```

更改后，访客需要新密码才能连接。

### 在工作时间限制访客带宽 {#limit-guest-bandwidth-during-business-hours}

以下 [简单队列](/docs/firewall-and-quality-of-service/queues) 将访客网络限制为 50 Mbps。在工作日 08:00 至 18:00，限制降至 10 Mbps，以免访客拖慢办公网络连接：

```ros
/queue/simple/add name=guest target=10.0.20.0/24 max-limit=50M/50M
/system/scheduler/add name=guest-limit-day days=mon,tue,wed,thu,fri \
    start-time=08:00:00 on-event="/queue/simple/set guest max-limit=10M/10M"
/system/scheduler/add name=guest-limit-evening days=mon,tue,wed,thu,fri \
    start-time=18:00:00 on-event="/queue/simple/set guest max-limit=50M/50M"
```

## 技术细节 {#technical-details}

### 日志消息 {#log-messages}

Adding, changing and removing entries writes `system,info` messages such as `new script scheduled by ...`, `changed scheduled script settings by ...` and `script removed from scheduler by ...`. Configuration changes made by an entry name the entry, for example:

```text
system,info device changed by scheduler:guest-wifi-off/action:8 (/interface set guest-wifi disabled=yes)
```

A failed run writes `script,error` messages with the reason and the line of the failing command:

```text
script,error executing script email-backup
script,error,debug (scheduler:email-backup) failure: error connecting to server (/tool/e-mail/send; line 4)
```

### The reset command

`/system/scheduler/reset` clears `on-event` and sets `interval` to `0s`. It does not reset `run-count`.

For all properties, see [`/system/scheduler`](/docs/cli-reference/system/scheduler) in the CLI reference.
