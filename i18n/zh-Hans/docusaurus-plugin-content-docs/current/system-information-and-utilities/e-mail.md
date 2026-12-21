---
sidebar_key: "system-information-and-utilities/e-mail"
sidebar_position: 3
title: "电子邮件"
description: "通过 SMTP 服务器从 RouterOS 发送电子邮件：TLS 模式与端口、证书验证、Gmail 应用密码、附件、定时导出配置，以及各错误消息的含义。"
tags:
  - 'email'
  - 'smtp'
  - 'tls'
source: https://manual.mikrotik.com/docs/system-information-and-utilities/e-mail
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "电子邮件"
---

路由器通过 SMTP 服务器发送电子邮件：该服务器可以是电子邮件提供商的服务器，也可以是您自己的邮件服务器。脚本和 [scheduler](/docs/system-information-and-utilities/scheduler) 使用它发送告警、备份和配置导出文件，而 [watchdog](/docs/diagnostics-monitoring-and-troubleshooting/watchdog) 使用它发送支持输出文件。

路由器使用 AUTH PLAIN 登录服务器。加密方面，它从连接建立之初就使用 TLS（`tls=yes`），或者通过 STARTTLS 将明文连接升级（`tls=starttls`）。如果不使用 TLS，用户名和密码会在网络上以未加密方式传输，因此请对所有不在您自己网络中的服务器使用 TLS。

## 配置 SMTP 服务器 {#configure-the-smtp-server}

服务器设置在 [`/tool/e-mail`](/docs/system-information-and-utilities/e-mail) 中。请选择与服务器端口匹配的 `tls`：

| 端口 | `tls` | 用途 |
| :-- | :-- | :-- |
| 587 | `starttls` | 使用 STARTTLS 的邮件提交，大多数邮件服务商都支持。 |
| 465 | `yes` | 隐式 TLS：连接从一开始就是加密的。 |
| 25 | `no` | 纯 SMTP，仅适用于你自己的网络中接受它的中继。 |

两者不能混用：在端口 587 上使用 `tls=yes` 会失败并报错 `TLS handshake failed`，而在端口 465 上使用 `tls=starttls` 会失败并报错 `timeout occured`。

例如，要通过 Gmail 使用 STARTTLS 并验证证书发送邮件：

```ros
/tool/e-mail/set server=smtp.gmail.com port=587 tls=starttls \
    certificate-verification=yes from=you@gmail.com \
    user=you@gmail.com password="xxxx xxxx xxxx xxxx"
```

:::info
Gmail 不接受来自路由器等设备的 Google 账号密码。请为你的 Google 账号开启两步验证，创建应用专用密码（在 Google 账号中依次进入 **Security**、**App passwords**），并将生成的 16 个字符的密码用作 `password`。
:::

`certificate-verification` 默认为 `no`：路由器会加密连接，但不校验服务器的证书。将其设为 `yes`，即可根据路由器的信任库校验证书。内置信任库默认涵盖电子邮件服务，因此像 Gmail 这类公共提供商的证书无需额外配置即可通过校验。当证书与服务器名称不匹配时，发送会失败，并提示 `TLS handshake failed (ssl: name verification failed for: ...)`。

在 WinBox 中打开 **Tools > Email** 以配置 SMTP 连接：

1. 将 **Server**、**Port** 和 **TLS** 设置为电子邮件提供商提供的值。截图中显示的是未配置的值，而非可用邮件服务器的设置。
2. 在 **From** 中输入发件人地址。如果服务器要求身份验证，使用 **+** 控件设置 **User** 和 **Password**。
3. 对于 TLS 连接，请检查 **Certificate Verification**，然后选择 **OK** 保存配置。有关校验选项和证书要求，请参阅 CLI 参考中的服务器设置。

![WinBox Email Settings dialog with the default values: Server 0.0.0.0, Port 25, TLS no, VRF main, empty From, User and Password not set](/img/f031512534090b28.webp)

## 发送邮件 {#send-a-message}

使用 [`/tool/e-mail/send`](/docs/cli-reference/tool/e-mail/send) 发送消息：

```ros
/tool/e-mail/send to=admin@example.com subject="Router alert" \
    body="The backup link is down."
```

该命令使用 `/tool/e-mail` 的设置。为该命令指定的任何设置（例如 `server`、`port`、`tls` 或 `from`）仅覆盖此消息的相应设置。

- `to` 和 `cc` 中的多个收件人用逗号分隔。路由器会向所有收件人发送同一条消息。
- `body` 中的 `\n` 表示换行。
- `file` 用于附加路由器文件列表中的文件，多个文件用逗号分隔。如果文件不存在，消息会在发送前被拒绝，并提示 `input does not match any value of file`。
- 务必设置 `from`。否则，路由器发送的消息发件人为空（`<>`），许多服务器会拒收。

`/tool/e-mail/print` 在 `last-status` 中显示上一条消息的结果：`succeeded` 或 `failed`。

要在 WinBox 中发送邮件，请打开 **Tools > Email**，然后在右侧面板中选择 **Send Email**：

1. 设置 **To** 和 **Subject**。如需添加收件人，请使用 **Cc**；必要时可使用 **From** 覆盖已配置的发件人。
2. 在 **Body** 中输入邮件内容。使用 **Files** 旁的 **+** 控件附加路由器上已存储的文件。

![WinBox Send Email dialog before it is filled in: Server, TLS and Certificate Verification fields, empty To, CC, From, Subject and Body, and the Files control](/img/ea09716bb4b6bb51.webp)

检查 SMTP 设置和收件人，然后选择 **Send Email** 发送邮件。**Cancel** 将关闭对话框而不发送邮件。如果发送失败，请在 Email Settings 中检查 **Last Status**。

## 每天通过电子邮件发送配置导出 {#email-the-configuration-export-every-day}

每晚将路由器的配置导出文件发送给管理员。

1. 配置 SMTP 服务器，例如网络中的中继服务器：

   ```ros
   /tool/e-mail/set server=192.0.2.25 port=25 from=router@example.com
   ```

2. 添加名为 `export-email` 的[脚本](/docs/developer-guides/scripting)，用于写出导出文件并发送：

   ```ros
   /export file=export
   /tool/e-mail/send to=config@example.com file=export.rsc \
       subject="$[/system/identity/get name] export" \
       body="$[/system/clock/get date] configuration file"
   ```

3. 添加[计划任务](/docs/system-information-and-utilities/scheduler)条目，每 24 小时运行一次该脚本：

   ```ros
   /system/scheduler/add name=export-email on-event=export-email \
       start-time=00:00:00 interval=24h
   ```

默认情况下，导出会隐藏密码和其他敏感值，详情请参阅 [配置导出](/docs/getting-started/configuration-management#export-the-configuration)。

## 故障排查 {#troubleshoot}

当邮件无法发送时，命令会以 `failure:` 消息终止，且 `last-status` 为 `failed`：

| 消息 | 含义 |
| :-- | :-- |
| `TLS handshake failed (timeout)` | `tls=yes` against a STARTTLS port such as 587. Use `tls=starttls`. |
| `TLS not supported by server` | `tls=starttls`, but the server does not offer STARTTLS. The router does not fall back to an unencrypted connection. |
| `timeout occured` | No answer from the server, for example `tls=no` or `tls=starttls` against an implicit TLS port such as 465. |
| `invalid FROM address` | The server refused the sender. Gmail also answers this way to a connection without TLS, so check `tls` as well as `from`. |
| `AUTH failed` | Wrong `user` or `password`. Gmail needs an App password. |
| `recipient address required` | `to` is missing. |
| `TLS handshake failed (ssl: name verification failed for: ...)` | With `certificate-verification=yes`, the server's certificate does not match the server name. |

当 `server` 为名称时，`/tool/e-mail/print` 中的 `last-address` 显示路由器所连接的地址。

## 技术细节 {#technical-details}

### SMTP 会话 {#smtp-session}

路由器使用方括号中的地址向服务器致意（例如 `EHLO [192.0.2.1]`），并通过 AUTH PLAIN 登录。每条消息都带有 `Date` 头，使用路由器所在时区，并带有以路由器标识结尾的 `Message-ID`。

### 文本和附件 {#text-and-attachments}

无附件的消息没有 MIME 头：路由器按原样发送主题和正文，不声明字符集。带附件时，消息为 `multipart/mixed`，文本部分声明为 US-ASCII，每个文件以 `application/octet-stream` 形式附加，并带上其文件名。Gmail 在两种情况下都能正确显示 UTF-8 文本。对于必须在所有邮件客户端中都能正确阅读的告警，请使用纯 ASCII 文本。

### VRF

`/tool/e-mail` 中的 `vrf` 用于选择路由器打开到服务器连接时所使用的 VRF。

有关所有参数，请参阅 [`/tool/e-mail`](/docs/system-information-and-utilities/e-mail) 和 [`/tool/e-mail/send`](/docs/cli-reference/tool/e-mail/send) 的 CLI 参考。
