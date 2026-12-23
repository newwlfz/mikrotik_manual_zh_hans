---
sidebar_key: "cli-reference/system/logging/action"
title: "action"
source: https://manual.mikrotik.com/docs/cli-reference/system/logging/action
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/logging/action 
**类型：** Directory

用于存储或发送 [`/system/logging`](/docs/cli-reference/system/logging) 中规则所选消息的动作。默认动作为 `memory`（`/log` 显示的缓冲区）、`disk`（名为 `log` 的文件）、`echo`（已打开的终端会话）和 `remote`（syslog 服务器，未设置地址）。每个 memory 动作都有各自的缓冲区，[`clear`](/docs/cli-reference/system/logging/action/clear) 可清空该缓冲区。详情请参阅 [日志](/docs/cli-reference/system/logging/docs/diagnostics-monitoring-and-troubleshooting/log)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="*" typ="default">默认操作之一：`memory`、`disk`、`echo` 和 `remote`。</ArgTableRow>
<ArgTableRow arg="Y" typ="managed"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">操作名称，仅限字母和数字。规则通过该名称引用操作；对于 `target=memory`，它也是 [`/log`](/docs/cli-reference/system/logging/docs/cli-reference/log) 的 `buffer` 字段中显示的缓冲区名称。</ArgTableRow>
<ArgTableRow arg="target" typ="enum (memory | disk | echo | remote | email | script | cmr) { memory:0, disk:1, echo:2, remote:3, email:4, script:5, cmr:6 }" mandatory="1">
消息的去向：
- `memory` - 将其保留在以该操作命名的内存缓冲区中，可通过 `/log/print` 查看。重启后缓冲区为空。
- `disk` - 将其写入文本文件（`disk-file-name`）。
- `echo` - 将其打印到已打开的终端会话（`remember`）。
- `remote` - 将其发送到 syslog 服务器（`remote`）。
- `email` - 将每条消息作为电子邮件发送（`email-to`）。
- `script` - 为每条消息运行脚本（`script`）。
</ArgTableRow>
<ArgTableRow arg="memory-lines" typ="num">缓冲区保留的条目数，`1..65535`。缓冲区已满时，每条新条目会丢弃最旧的条目，除非已设置 `memory-stop-on-full`。默认值：1000。</ArgTableRow>
<ArgTableRow arg="memory-stop-on-full" typ="bool">当为 `yes` 时，缓冲区保留前 `memory-lines` 条条目，并丢弃新条目，直到使用 [`clear`](/docs/cli-reference/system/logging/action/clear) 将其清空。默认值：no。</ArgTableRow>
<ArgTableRow arg="disk-file-name" typ="string">日志文件的名称，不带扩展名。该操作写入 `<name>.0.txt`；当该文件已满时，它会变为 `<name>.1.txt`，并开始新的 `<name>.0.txt`。要写入其他磁盘或文件夹，请将其名称放在前面，例如 `usb1/log`。文件夹必须存在，否则该操作会被拒绝并返回 `bad disk file name`。两个磁盘操作不能使用相同的文件名。默认值：log。</ArgTableRow>
<ArgTableRow arg="disk-lines-per-file" typ="num">在操作开始新文件之前，每个文件中的行数，`1..65535`。默认值：1000。</ArgTableRow>
<ArgTableRow arg="disk-file-count" typ="num">该操作保留的文件数量，`1..65535`。当开始新文件且达到该数量时，最旧的文件及其条目将被丢弃。默认值：2。</ArgTableRow>
<ArgTableRow arg="disk-stop-on-full" typ="bool">当日志文件已满时停止向此动作写入，而不是丢弃最旧的条目。默认：no。</ArgTableRow>
<ArgTableRow arg="remote" typ="alt { ipv6: ip6Addr
, ip: ipAddr
, hostname: string
 }">syslog 服务器的地址：IPv4 或 IPv6 地址或主机名。默认 `remote` 动作使用 `0.0.0.0`（未设置服务器）。默认：0.0.0.0。</ArgTableRow>
<ArgTableRow arg="remote-port" typ="num">syslog 服务器的端口。默认：514。</ArgTableRow>
<ArgTableRow arg="src-address" typ="alt { ipv6: ip6Addr
, ip: ipAddr
 }">发送到 syslog 服务器的数据包的源地址。`0.0.0.0` 表示由路由器自行选择。默认：0.0.0.0。</ArgTableRow>
<ArgTableRow arg="remote-log-format" typ="enum (default | syslog | cef)">
发送到 syslog 服务器的消息格式：
- `default`（默认）- 主题和消息，即 `<topics> <message>`，不包含时间或主机名。
- `syslog` - BSD syslog（RFC 3164）：`<PRI>`（设施和严重级别）、时间、路由器标识和消息。`syslog-facility`、`syslog-severity`、`syslog-time-format` 和 `add-topics-string` 适用于该格式。
- `cef` - Common Event Format：时间和路由器标识，然后是 `CEF:0|MikroTik|<model>|<version>|`，其中包含主题、严重级别（`Low`、`Medium`、`High`）以及字段 `dvchost`、`dvc` 和 `msg`，之后是该消息的额外字段。每条消息以 `cef-event-delimiter` 结尾。
</ArgTableRow>
<ArgTableRow arg="remote-protocol" typ="enum (udp | tcp | tls)">
传输到 syslog 服务器。每种格式都适用于每种传输方式。一个动作发送到一个服务器地址、端口和协议；要将多组主题发送到同一服务器，请为每组添加一条规则，并将这些规则指向同一个动作。
- `udp`（默认）- 每条消息一个数据报。服务器不可达时发送的消息会丢失。
- `tcp` - 一个 TCP 连接。服务器不可达期间记录的最多 1000 条消息（所有远程动作合计）会保存在内存中，并在连接恢复时发送；缓冲区已满时，较新的消息会被丢弃。`default` 和 `syslog` 消息在流中没有分隔符；请通过 TCP 使用 `cef`。
- `tls` - 与 `tcp` 相同，但使用 TLS 加密（`check-certificate`）。
</ArgTableRow>
<ArgTableRow arg="check-certificate" typ="bool">对于 `remote-protocol=tls`：是否根据 [`/certificate`](/docs/cli-reference/certificate) 中的受信任证书验证服务器证书。验证失败时，路由器不会发送，会记录 `ssld,error client session, logging, remote IP: <address>, ssl: no trusted CA certificate found`，并在稍后重试。证书还必须指明服务器：`remote=` 中的地址或主机名必须属于其主题备用名称。默认：否。</ArgTableRow>
<ArgTableRow arg="cef-event-delimiter" typ="string">每条 `cef` 消息末尾添加的字符，通过 UDP 时也如此。默认：`\r\n`。</ArgTableRow>
<ArgTableRow arg="syslog-time-format" typ="enum (bsd-syslog | iso8601)">
`syslog` 消息的时间格式：
- `bsd-syslog`（默认）- `Oct  2 16:51:21`，路由器本地时间，不含年份。
- `iso8601` - `2026-10-02T16:51:21.726+03:00`，包含毫秒和时区偏移。
</ArgTableRow>
<ArgTableRow arg="syslog-facility" typ="enum (kern | user | mail | daemon | auth | syslog | lpr | news | uucp | cron | authpriv | ftp | ntp | local0 | local1 | local2 | local3 | local4 | local5 | local6 | local7) { kern:0, user:1, mail:2, daemon:3, auth:4, syslog:5, lpr:6, news:7, uucp:8, cron:9, authpriv:10, ftp:11, ntp:12, local0:16, local1:17, local2:18, local3:19, local4:20, local5:21, local6:22, local7:23 }">
`syslog` 消息 `<PRI>` 中的设施类型及其代码：
- `kern`（0）
- `user`（1）
- `mail`（2）
- `daemon`（3）（默认）
- `auth`（4）
- `syslog`（5）
- `lpr`（6）
- `news`（7）
- `uucp`（8）
- `cron`（9）
- `authpriv`（10）
- `ftp`（11）
- `ntp`（12）
- `local0` 至 `local7`（16 至 23）
</ArgTableRow>
<ArgTableRow arg="syslog-severity" typ="enum (auto | emergency | alert | critical | error | warning | notice | info | debug) { auto:0xffffffff, emergency:0, alert:1, critical:2, error:3, warning:4, notice:5, info:6, debug:7 }">
`syslog` 消息 `<PRI>` 中的严重级别。除 `auto` 以外的值会以该严重级别发送所有消息。
- `auto`（默认）- 从消息主题中获取严重级别：`debug` 7、`info` 6、`warning` 4、`error` 3。同时包含 `error` 和 `critical` 的消息取 3。
- `emergency`（0）- 系统不可用。
- `alert`（1）- 必须立即采取措施。
- `critical`（2）- 严重状况。
- `error`（3）- 错误状况。
- `warning`（4）- 警告状况。
- `notice`（5）- 重要状况。
- `info`（6）- 信息性消息。
- `debug`（7）- 调试消息。
</ArgTableRow>
<ArgTableRow arg="email-to" typ="string">邮件操作发送到的地址。每条匹配的消息都作为独立的邮件发送，其主题和正文为 `<topics> <message>`，并通过 [`/tool/e-mail`](/docs/cli-reference/tool/e-mail) 中设置的 SMTP 服务器、端口、TLS 模式和发件人发送。详情请参阅 [邮件](/docs/cli-reference/tool/e-mail)。</ArgTableRow>
<ArgTableRow arg="email-cc" typ="multi { array-id, cc: string
 }">电子邮件操作的附加收件人，位于 CC 头中。允许使用多个地址。</ArgTableRow>
<ArgTableRow arg="email-start-tls" typ="bool">电子邮件操作不使用：STARTTLS 遵循 [`/tool/e-mail`](/docs/cli-reference/tool/e-mail) 中的 `tls` 设置。默认：否。</ArgTableRow>
<ArgTableRow arg="remember" typ="bool">对于 `target=echo`：保留在没有打开终端会话时记录的日志消息，并在下次登录时打印一次。默认：是。</ArgTableRow>
<ArgTableRow arg="add-topics-string" typ="bool">对于 `remote-log-format=syslog`：将主题放在消息前面，格式为 `<PRI><time> <identity> <topics> <message>`。`default` 格式始终包含主题。默认：否。</ArgTableRow>
<ArgTableRow arg="script" typ="enum ()">对于 `target=script`：对每条匹配的消息运行 [`/system/script`](/docs/cli-reference/system/logging/docs/cli-reference/system/script) 中的脚本。脚本会获得变量 `$topics`（以文本形式表示的主题，例如 `system,error,critical`）和 `$message`。脚本仍在运行时匹配到的消息将被跳过，脚本自身记录的日志消息不会再次触发该脚本。</ArgTableRow>
<ArgTableRow arg="vrf" typ="enum ()">远程操作发起连接所使用的 VRF。默认值：main。</ArgTableRow>
</ArgTable>
