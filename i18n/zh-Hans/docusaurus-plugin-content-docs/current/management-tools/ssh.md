---
sidebar_key: "management-tools/ssh"
sidebar_position: 7
title: "SSH"
description: "RouterOS 内置 SSH 服务器和客户端。服务器支持自定义（加密算法、密钥类型、转发、密码和公钥认证），其主机密钥可导出、导入和重新生成。客户端（`ssh` 和 `ssh-exec`）会根据存储的已知主机验证远程主机密钥。"
tags:
  - 'ssh'
source: https://manual.mikrotik.com/docs/management-tools/ssh
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

RouterOS 提供用于远程管理路由器的 SSH（SSH v2）服务器，以及用于从路由器连接到其他设备的 SSH 客户端。客户端有两个命令：[`/system/ssh`](/docs/management-tools/ssh) 用于交互式会话和手动命令，[`/system/ssh-exec`](/docs/cli-reference/system/ssh-exec) 用于在脚本和计划任务中非交互式使用。

## SSH 服务器 {#ssh-server}

SSH 服务器默认启用，并在 TCP/22 端口监听传入连接。可在 [Services](/docs/system-information-and-utilities/services) 菜单下更改端口并禁用该服务器。

参数说明请参阅 [`/ip/ssh`](/docs/management-tools/ssh) CLI 参考。

### 服务器主机密钥 {#server-host-key}

路由器会自动生成 SSH 主机密钥。使用以下命令查看当前密钥的指纹：

```ros
/ip/ssh/print
```

只读的 `host-key-fingerprint` 值可让管理员确认自己连接的是正确的路由器。

创建新的主机密钥对，例如在旧密钥泄露后，可使用：

```ros
/ip/ssh/regenerate-host-key
```

更改 `host-key-type` 也会立即重新生成密钥。每次重新生成后，固定了旧密钥的 SSH 客户端都会报告指纹不匹配；请分发新指纹（`/ip/ssh/print`），或更新已固定的条目。

:::info
如果主机密钥是公钥指数较弱（7 或更低）的 RSA 密钥，则会自动重新生成 SSH 主机密钥并记录该事件：

```text
ssh,critical host key uses insecure RSA public exponent! Host key will be regenerated!
```
:::

全新安装时，默认主机密钥类型为 Ed25519；从旧版 RouterOS 升级的路由器保留其 RSA 密钥。将 `host-key-type` 设置为 `rsa`、`ed25519`、`secp256r1`、`secp384r1` 或 `secp521r1` 以使用其他类型。ECDSA 值为曲线名称，不接受通用值 `ecdsa`，且 `host-key-size` 仅适用于 RSA 密钥。

使用 [`export-host-key`](/docs/cli-reference/ip/ssh/export-host-key) 和 [`import-host-key`](/docs/cli-reference/ip/ssh/import-host-key) 将主机密钥移动到另一台路由器（例如更换硬件时）。导出的文件以 `key-file-prefix` 命名，例如对于 `key-file-prefix=bbu` 的 RSA 密钥为 `bbu_rsa.pem` 和 `bbu_rsa_pub.pem`，或对于任意 ECDSA 曲线为 `bbu_ecdsa.pem` 和 `bbu_ecdsa_pub.pem`。

### 使用公钥登录 {#log-in-with-a-public-key}

要启用传入连接的 PKI 身份验证，请导入连接用户的公钥。先在连接设备上生成密钥对（参见[使用 SSH 密钥登录](/docs/management-tools/ssh#log-in-with-an-ssh-key)），将公钥文件上传到路由器，然后为用户导入该公钥：

```ros
/user/ssh-keys/import public-key-file=id_rsa.pub user=admin
```

当为用户分配至少一个密钥后，该用户的密码登录会被拒绝（默认 `password-authentication=yes-if-no-key`）。支持的密钥格式详情请参阅[用户 SSH 密钥](/docs/authentication-authorization-accounting/user#ssh-keys)章节。

## SSH 客户端 {#ssh-client}

交互式 [`/system/ssh`](/docs/management-tools/ssh) 命令通过 SSH 将路由器连接到远程主机。该命令在控制台中使用；对于脚本和 scheduler，请使用 [`ssh-exec`](/docs/management-tools/ssh#run-remote-commands-from-scripts)。

### 登录远程主机 {#log-in-to-a-remote-host}

连接到远程主机并启动 SSH 会话。该地址可用于 IPv4 和 IPv6：

```ros
/system/ssh 192.168.88.3
/system/ssh 2001:db8:add:1337::beef
```

该命令会传递你当前登录的路由器账户的用户名。使用 `user=<username>` 以其他用户身份登录：

```ros
/system/ssh 192.168.88.3 user=noc
/system/ssh 2001:db8:add:1337::beef user=noc
```

### 从路由器的特定地址登录 {#log-in-from-a-specific-address-of-the-router}

要从特定源地址登录主机（例如用于防火墙规则或测试），请使用 `src-address=<ip address>` 参数。该地址适用于 IPv4 和 IPv6：

```ros
/system/ssh 192.168.88.3 src-address=192.168.89.2
/system/ssh 2001:db8:add:1337::beef src-address=2001:db8:bad:1000::2
```

在这种情况下，SSH 客户端会绑定到指定地址，然后向远程主机发起 SSH 连接。

### 使用 SSH 密钥登录 {#log-in-with-an-ssh-key}

RouterOS 无法自行生成用户密钥对，因此密钥对需来自其他位置。可在管理设备上生成 RSA、Ed25519 或 ECDSA 密钥对，或复用路由器自身的主机密钥对：使用 [`/ip/ssh/export-host-key`](/docs/cli-reference/ip/ssh/export-host-key) 将其导出，再导入导出的私钥文件。

将私钥文件上传到路由器（在 WinBox 中使用 Files 菜单，或通过 SFTP），并为发起出站连接的用户导入该文件：

```ros
/user/ssh-keys/private/import user=admin private-key-file=id_rsa
```

只有对路由器拥有完全权限的用户，才能更改 `/user/ssh-keys/private` 下的 `user` 属性值。

密钥文件必须采用 PEM 格式（PKCS#1、PKCS#8 或加密的 PKCS#8），并且可包含 RSA、Ed25519 或 ECDSA 密钥。使用 OpenSSH 私钥格式（“BEGIN OPENSSH PRIVATE KEY”）的密钥会被拒绝；请使用 `ssh-keygen -m PEM` 生成密钥，或使用 `ssh-keygen -p -m PEM` 转换现有密钥。

相应的公钥必须安装在 SSH 服务器侧（对于 RouterOS 服务器，请参阅[使用公钥登录](/docs/management-tools/ssh#log-in-with-a-public-key)）。导入私钥后，SSH 会话无需密码即可登录：

```ros
/system/ssh 192.168.88.3
```

观看如何使用 [RSA 密钥](http://youtube.com/watch?v=8tt7fSvdFRM) 或 [Ed25519 密钥](http://youtube.com/watch?v=be-pBwhjRWA) 登录。

### 验证远程主机密钥 {#verify-remote-host-keys}

如果不进行验证，SSH 客户端会接受任何主机密钥，从而使连接容易受到中间人攻击者的攻击。客户端的主机密钥验证由 [`/ip/ssh`](/docs/management-tools/ssh) 中的 `known-hosts-validation` 控制：在新安装的环境中默认启用；从旧版 RouterOS 升级的路由器会保留原有设置，因此在您启用之前，这些设备上的验证仍处于关闭状态。

受信任的服务器密钥保存在 [`/ip/ssh/known-hosts`](/docs/cli-reference/ip/ssh/known-hosts) 中。

启用验证后，交互式客户端在首次连接到新服务器时会进行询问，并在确认后固定该密钥：

```text
host key not trusted: SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
do you want to trust this host key? <y/n>
```

当服务器之后出示的密钥与已固定的密钥不同时，客户端不会静默继续，而是询问是否更新已存储的密钥：

```text
host key mismatch for 192.168.88.3
old fingerprint: SHA256:aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
new fingerprint: SHA256:bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
do you want to update the host key? <y/n>
```

非交互式命令无法询问：对于未知或密钥不匹配的服务器，`ssh-exec`（以及通过 SFTP 的 fetch）会因 `host key not trusted` 而失败。对于脚本化连接，请提前固定服务器密钥，传入 `known-hosts-ignore=yes` 以仅对该条命令跳过验证，或设置 `known-hosts-trusted-subnets` 以对整个子网（例如管理网络）跳过验证。

使用服务器的公钥预先固定其密钥。密钥为一行 OpenSSH 格式内容，`<type> <base64>`：服务器上的 `ssh_host_ed25519_key.pub` 文件，或在不含前导地址的工作站上执行 `ssh-keyscan -t ed25519 192.168.88.3` 的输出。支持 RSA、Ed25519 和 ECDSA 密钥，若该行仍以主机地址开头，则会失败并提示 `failure: key import failed!`。密钥后允许附带注释。添加密钥：

```ros
/ip/ssh/known-hosts/add host=192.168.88.3 comment="backup server" \
    key="ssh-ed25519 AAAA..."
```

将 `/ip/ssh/known-hosts/print` 中的指纹与服务器自身的指纹进行比对：在 OpenSSH 服务器上执行 `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`，或在 RouterOS 服务器的 `/ip/ssh/print` 中使用 `host-key-fingerprint`。

在交互式客户端的信任提示中回答 `y` 也会以相同方式固定密钥，因此，因 `host key not trusted` 而失败的脚本化 `ssh-exec`，在一次确认该密钥的交互式 `/system/ssh` 登录之后即可正常工作。

每个地址保存一个密钥，该条目适用于该地址的所有端口。条目无法编辑：当服务器获得新密钥时，删除其条目并添加新密钥，或者在交互式客户端中确认更新提示。固定密钥属于配置导出的一部分，因此会随导出的配置迁移到另一台路由器。

禁用验证后，不会询问或存储任何主机密钥，并且接受任何密钥。

### 在远程主机上运行命令 {#run-a-command-on-a-remote-host}

要执行远程命令，请将其放在登录行的末尾：

```ros
/system/ssh 192.168.88.3 "/ip/address/print"
/system/ssh 192.168.88.3 command="/ip/address/print"
/system/ssh 2001:db8:add:1337::beef "/ip/address/print"
/system/ssh 2001:db8:add:1337::beef command="/ip/address/print"
```

:::note
MikroTik SSH 服务器不提供伪终端（pseudo-tty，即 OpenSSH 中的 `ssh -T` 模式）。多行命令（例如 `"/ip/address \n add address=1.1.1.1/24"`）在较旧的 RouterOS 版本上会失败；RouterOS 7.25 及更高版本可执行这些命令。
:::

如果希望通过**脚本**或**调度器**执行远程命令，请使用 [`ssh-exec`](/docs/cli-reference/system/ssh-exec) 命令。

## 从脚本运行远程命令 {#run-remote-commands-from-scripts}

`ssh-exec` 命令是一种非交互式 SSH 命令，允许你通过脚本和 scheduler 在远程设备上执行命令。参数说明请参阅 [`ssh-exec`](/docs/cli-reference/system/ssh-exec) CLI 参考。

### 获取信息 {#retrieve-information}

该命令返回两个值：

* **exit-code**：远程命令 shell 报告的退出码：命令执行时为 `0`；命令执行 `exit` 时会设置该退出码。RouterOS 命令失败时，错误文本则会改为在 `output` 中返回
* **output**：返回远程执行命令的输出；远程命令失败时，还包括类似 `input does not match any value...` 的错误消息

**示例：** 以下代码从设备 10.10.10.1 获取 ether1 的链路状态，并将结果输出到 "Log"。该示例假设已为用户 `remote` 配置公钥认证（命令行中不含 `password=`），并且已按新安装时[主机密钥验证](/docs/management-tools/ssh#verify-remote-host-keys)的要求固定服务器的主机密钥：

```ros
:local res ([/system/ssh-exec address=10.10.10.1 user=remote \
    command=":put ([/interface ethernet monitor ether1 once as-value]->\"status\")" \
    as-value])
:log info ($res->"output")
```

:::warning
不要在命令行的 `password` 参数中填入明文密码；否则密码会留在脚本和命令历史记录中。请改为在两端为用户使用 SSH PKI 认证。

执行该命令的用户组和脚本策略需要 **test** 权限。
:::

观看如何[通过 SSH 执行命令](http://youtube.com/watch?v=JfGfPSicTzs)。

所有参数请参阅 [`/ip/ssh`](/docs/management-tools/ssh)、[`/system/ssh`](/docs/management-tools/ssh) 和 [`/system/ssh-exec`](/docs/cli-reference/system/ssh-exec) 的 CLI 参考。
