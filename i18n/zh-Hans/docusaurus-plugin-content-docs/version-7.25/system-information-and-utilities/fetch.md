---
title: "Fetch"
description: 'Fetch transfers files over HTTP, HTTPS, FTP, TFTP and SFTP and makes HTTP requests from the console or scripts: downloads, uploads, POST data and webhooks, certificate checks, redirects, result variables and VRF support.'
tags:
  - 'fetch'
source: https://manual.mikrotik.com/docs/7.25/system-information-and-utilities/fetch
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T08:43:47.904Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Fetch 可通过 HTTP、HTTPS、FTP、TFTP 和 SFTP 下载和上传文件，并向远程服务器发起 HTTP 请求（GET、POST、PUT 等）。它可在控制台和脚本中运行，实时打印状态，并将结果保存到文件或返回到脚本变量。

在 WinBox 中，从左侧菜单选择 **New Terminal** 以运行本页中的命令。终端会显示传输状态；当命令将结果保存到路由器时，打开 **Files** 即可找到下载的文件。

## 下载和上传文件 {#download-and-upload-files}

通过 FTP 从另一台 RouterOS 设备复制文件。该设备需要启用 FTP 服务（`/ip/service`），并有一个带密码的账户：

```ros
/tool/fetch mode=ftp address=192.168.88.2 user=admin \
    password=mypassword src-path=conf.rsc dst-path=backup.rsc
```

如需改为上传文件，请设置 `upload=yes` 并交换路径：`src-path` 为本地路由器上的文件，`dst-path` 为远程设备上的名称：

```ros
/tool/fetch mode=ftp address=192.168.88.2 user=admin \
    password=mypassword src-path=backup.rsc dst-path=conf.rsc upload=yes
```

相同的传输也可通过端口 22 上的 `mode=sftp` 进行。SFTP 使用远程设备的 SSH 服务，RouterOS 默认启用该服务。上传（`upload=yes`）仅在 `ftp` 和 `sftp` 模式下可用；如需将数据发送到 Web 服务器，请使用带有 `http-data` 的 HTTP 请求。未指定 `user` 时，FTP 以 `anonymous` 登录。

可以将地址、凭据和路径合并到一个 URL 中；此时会根据 URL 的协议方案自动识别模式：

```ros
/tool/fetch url="ftp://admin:mypassword@192.168.88.2/conf.rsc" \
    dst-path=backup.rsc
```

`mode=tftp` 从 TFTP 服务器下载，例如另一台路由器上的 [`/ip/tftp`](/docs/cli-reference/ip/tftp)：

```ros
/tool/fetch address=192.168.88.2 mode=tftp src-path=conf.rsc \
    dst-path=backup.rsc
```

:::note
在新安装的系统上，SFTP 主机密钥验证处于启用状态，而在升级的路由器上则保持禁用（[`/ip/ssh`](/docs/cli-reference/ip/ssh) 中的 `known-hosts-validation` 设置）。启用验证后，若目标服务器的密钥不在 [`/ip/ssh/known-hosts`](/docs/cli-reference/ip/ssh/known-hosts) 中，fetch 将失败并提示 `host key not trusted`；`sftp-known-hosts-ignore=yes` 可在单次传输中绕过此检查，`known-hosts-trusted-subnets` 则对整个子网跳过该检查。
:::

## 发起 HTTP 请求 {#make-http-requests}

使用 `url` 参数时，fetch 会根据 URL 中的协议方案判断协议，并以 URL 中的名称保存文件，除非通过 `dst-path` 覆盖该名称：

```ros
[admin@MikroTik] > /tool/fetch check-certificate=yes \
    url="https://download.mikrotik.com/routeros/7.19/CHANGELOG"
  status: connecting

      status: finished
        code: 200
  downloaded: 18KiB
       total: 18KiB
    duration: 1s
```

默认情况下，fetch 不验证 TLS 证书：未设置 `check-certificate` 时，即使服务器的证书已过期或是自签名证书，fetch 仍会连接。对于你所依赖的 HTTPS 下载，请设置 `check-certificate=yes`；在导入或运行所下载的内容之前，更应如此。RouterOS 自带包含公共根证书的内置信任存储（`/certificate/settings` 中的 `builtin-trust-store`），因此访问公共站点无需额外导入。对于使用自有证书颁发机构证书的服务器，请通过 `/certificate/import` 导入该机构的证书；详情请参阅[证书](/docs/authentication-authorization-accounting/certificates)。该检查还会验证 URL 中的主机名，并将证书日期与路由器的时钟进行比较，因此在依赖该检查之前，请先设置时钟（例如使用 [NTP 客户端](/docs/system-information-and-utilities/ntp)）。证书无效会导致 fetch 失败：

```text
failure: SSL: ssl: cert not valid (after: Sun Apr 12 23:59:59 2015 < now: Tue Sep 29 06:51:00 2026) - "OU=PositiveSSL Wildcard, CN=*.badssl.com" (6)
```

对于使用 HTTP 认证的服务器，请设置 `user` 和 `password`。默认使用基本认证，并在首次请求时发送凭据；如需摘要认证，请设置 `http-auth-scheme=digest`。

HTTP 重定向会被自动跟随。`http-max-redirect-count` 限制 fetch 跟随的重定向次数：默认值为 2 时，会跟随由两次重定向组成的链，而第三次重定向会使请求失败并返回重定向状态，例如 `failure: Status 302, Found (Location: "https://mikrotik.com/download")`。

### 向服务器发送数据 {#send-data-to-a-server}

对于 API 端点，请使用 `http-method`、`http-header-field` 和 `http-data`：

```ros
/tool/fetch url="https://192.0.2.10/collector" http-method=post \
    http-header-field="Content-Type: application/json" \
    http-data="{\"lat\":\"56.12\",\"lon\":\"25.12\"}"
```

如果 `http-header-field` 中没有 `Content-Type`，正文将以 `application/x-www-form-urlencoded` 格式发送。多个头字段之间用逗号分隔（`"X-One: a,X-Two: b"`）。当设置 `http-content-encoding=gzip`（或 `deflate`）时，POST 或 PUT 的正文会被压缩发送，并带有相应的 `Content-Encoding` 头。

如需发送动态生成的内容，请先将其保存到文件中，再把文件内容读入变量，并将该变量作为 `http-data` 传入。请将相关命令放在同一个命令块中，因为 `:local` 变量只在其所在块内有效，同时用 `find` 定位文件：

```ros
{
    /export file=export.rsc
    :local data [/file/get [find name=export.rsc] contents]
    /tool/fetch url="https://192.0.2.10/collector" http-method=put \
        http-data=$data
}
```

该方式适用于不超过 60000 字节的文件，即在 `http-data` 的 64 KB 上限之内。更大的文件请改用 FTP 或 SFTP 上传。如需调用另一台 RouterOS 设备的 REST API，请参阅 [REST API](/docs/developer-guides/rest-api)。

## 自动化常见任务 {#automate-common-tasks}

### 将备份上传到服务器 {#upload-a-backup-to-a-server}

保存加密备份并将其上传到 SFTP 服务器。`/system/backup/save` 会在下一条命令运行前完成。若要在路由器之外保留每晚的副本，请在 [scheduler](/docs/system-information-and-utilities/scheduler) 脚本中运行这些命令：

```ros
/system/backup/save name=nightly password="backup-file-password"
/tool/fetch url="sftp://192.168.88.2/nightly.backup" upload=yes \
    src-path=nightly.backup user=backup password="server-password"
```

有关备份包含哪些内容以及如何恢复，请参阅 [备份](/docs/getting-started/configuration-management/backup)。

### 下载并运行脚本 {#download-and-run-a-script}

从服务器 Fetch 配置脚本并导入。`check-certificate=yes` 确保文件来自你的服务器；`/import` 会执行文件中的每条命令，因此只从你控制的服务器 Fetch 脚本。在一个块中，下载失败会中止该块，因此不会导入该文件的旧副本：

```ros
{
    /tool/fetch url="https://config.example.com/branch.rsc" \
        check-certificate=yes dst-path=branch.rsc
    /import file-name=branch.rsc
}
```

### 向 webhook 发送通知 {#send-a-notification-to-a-webhook}

聊天服务、监控和自动化工具通过 webhook URL 接收 JSON 消息；字段名取决于具体服务，因此请查阅该服务的 webhook 文档。`$[...]` 会把命令的输出插入消息中，此处是路由器的名称。插入的文本不会被转义：其中的引号或反斜杠会破坏 JSON。

```ros
/tool/fetch url="https://hooks.example.com/notify" http-method=post \
    http-header-field="Content-Type: application/json" \
    check-certificate=yes output=none \
    http-data="{\"text\":\"$[/system/identity/get name]: backup done\"}"
```

当身份为 `branch-office-1` 时，服务器会收到 `{"text":"branch-office-1: backup done"}`。`output=none` 会丢弃回复。

## 在脚本中使用 fetch {#use-fetch-in-scripts}

使用 `as-value` 时，fetch 返回数组，而不是打印到控制台。有关 `:local` 变量、`{ }` 代码块和 `:onerror` 的说明，请参阅 [Scripting](/docs/developer-guides/scripting)。`output` 决定响应正文的输出位置：

- `file`（默认）- 文件，即 `dst-path` 或 URL 中的名称。
- `none` - 不输出。
- `user` - `data` 键，最大 64512 字节（63 KiB）。
- `user-with-headers` - `data` 键，最大 20480 字节（20 KiB），以及 `http-headers` 中的响应头。

更长的正文会被截断且不报错：当 `[:len ($result->"data")]` 等于该上限时，正文很可能更长。

以下脚本在网页以 `0` 开头时禁用 `ether5`，否则启用。`:pick` 取第一个字符，因为文本文件通常以换行符结尾。fetch 失败会引发错误，`:onerror` 会捕获并记录日志，端口保持原状：

```ros
{
    :local url "http://192.0.2.10/state.txt"
    :onerror e in={
        :local result [/tool/fetch url=$url as-value output=user]
        :if ([:pick ($result->"data") 0 1] = "0") do={
            /interface/ethernet/set [find name=ether5] disabled=yes
        } else={
            /interface/ethernet/set [find name=ether5] disabled=no
        }
    } do={:log warning "state check failed: $e"}
}
```

`:onerror` 将错误消息放入第一个变量；对于 HTTP 错误，第二个变量保存状态 `code` 和返回的 `http-headers`：

```ros
:onerror err,attr in={
    /tool/fetch url=http://192.168.88.2/nonexistent as-value
} do={
    :put $err; :put ($attr->"code"); :put ($attr->"http-headers")
}
```

```text
failure: Status 404, Not Found (/tool/fetch; line 2)
404
Cache-Control: no-store;Connection: Keep-Alive;Content-Length: 99;Content-Type: text/html;Date: Tue, 29 Sep 2026 07:05:39 GMT;Expires: 0;Pragma: no-cache;X-Frame-Options: sameorigin
```

## 在 VRF 中运行 fetch {#run-fetch-in-a-vrf}

要让 fetch 使用 [VRF](/docs/user-guides/routing-and-networking-protocols/vrf)，请在 `@` 之后将 VRF 名称追加到 `address` 参数。两种形式均可用：

```ros
/tool/fetch url="ftp://admin:mypassword@192.168.88.2/conf.rsc" \
    address=@vrf1 dst-path=backup.rsc
/tool/fetch mode=ftp address=192.168.88.2@vrf1 user=admin \
    password=mypassword src-path=conf.rsc dst-path=backup.rsc
```

The VRF cannot be written into the URL itself: in `url="http://192.168.88.2@vrf1/…"` everything after `@` is treated as the host name, and the request fails with a resolving error.

## Technical details

- Fetch prints interim status lines such as `status: connecting` or `status: requesting`, and a summary with `status`, `code`, transfer sizes and `duration` when done. The sizes are shown in KiB, rounded down and at least 1 when data arrived, and the `as-value` fields `downloaded`, `uploaded` and `total` contain the same values.
- Every HTTP request carries `User-Agent: RouterOS <version>` and `Accept-Encoding: deflate, gzip`.
- For HTTPS on ARM64 and x86/CHR devices, `http-version=http2` is available; HTTP/2 responses present their headers with HTTP/2 pseudo headers such as `:status`.
- When a script combines `as-value` with `address=` and `src-path=`, fetch fails with `Conflicting remote paths provided in URI and parameter`. Use the `url` form, or drop `as-value`.

For all properties, see [`/tool/fetch`](/docs/cli-reference/tool/fetch) in the CLI reference.
