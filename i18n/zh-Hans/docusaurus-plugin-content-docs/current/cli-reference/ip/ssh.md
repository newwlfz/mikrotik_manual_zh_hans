---
sidebar_key: "cli-reference/ip/ssh"
title: "ssh"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ssh
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/ssh
**类型：** 设置目录

SSH 服务器设置（加密算法、转发、身份验证）以及路由器作为 SSH 客户端连接时如何验证远程服务器的设置。完整指南请参阅 [SSH](./ssh.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="ciphers" typ="multi { array-id, cipher: enum (aes-gcm | aes-ctr | aes-cbc | 3des-cbc | null | auto)
 }">允许的加密算法列表。</ArgTableRow>
<ArgTableRow arg="forwarding-enabled" typ="enum (no | local | remote | both)">控制允许的 SSH 转发方法：`no` - 禁用 SSH 转发；`local` - 允许 SSH 客户端从服务器（路由器）发起连接，此项还控制动态转发；`remote` - 允许 SSH 客户端在服务器（路由器）上监听并转发传入连接；`both` - 同时允许本地转发和远程转发方法。</ArgTableRow>
<ArgTableRow arg="password-authentication" typ="enum (yes | no | yes-if-no-key)">当为用户配置了公钥认证时，是否允许密码登录。</ArgTableRow>
<ArgTableRow arg="publickey-authentication-options" typ="enum (none | touch-required | verify-required)">公钥认证选项。`touch-required` 选项使使用 FIDO 身份验证器算法的公钥认证始终要求签名证明有物理在场的用户明确确认了认证（通常通过触摸身份验证器）。`verify-required` 选项要求 FIDO 密钥签名证明用户已验证，例如通过使用 PIN 码。</ArgTableRow>
<ArgTableRow arg="strong-crypto" typ="bool">使用更强的加密、HMAC 算法，采用更大的 DH 素数并禁用较弱的算法：使用 256 位和 192 位加密替代 128 位加密，禁用 null 加密，使用 sha256 进行哈希替代 sha1，禁用 md5，在 Diffie-Hellman 交换中使用 2048 位素数替代 1024 位素数，停止提供 `ssh-rsa` 主机密钥签名，并在 `rsa-sha2-256` 之外提供 `rsa-sha2-512`。</ArgTableRow>
<ArgTableRow arg="known-hosts-validation" typ="bool">当路由器作为 SSH 客户端连接时（fetch SFTP、[`/system/ssh`](./ssh/known-hosts.md)、[`/system/ssh-exec`](./ssh.md)），根据 [`known-hosts`](../system/ssh-exec.md) 中存储的密钥验证服务器的主机密钥。启用验证且未存储匹配的密钥时，交互式客户端会显示服务器的指纹并询问 `do you want to trust this host key?`，而非交互式命令会失败并提示 `host key not trusted`。新安装默认启用验证；升级的路由器保留之前的值。默认：yes。</ArgTableRow>
<ArgTableRow arg="known-hosts-trusted-subnets" typ="object { subnets: ip6Prefix
 }">即使启用了 `known-hosts-validation`，对于地址属于这些子网的服务器也跳过主机密钥验证。所列子网之外的主机仍会被验证。</ArgTableRow>
<ArgTableRow arg="host-key-size" typ="enum (1024 | 1536 | 2048 | 4096 | 8192) { 1024:1024, 1536:1536, 2048:2048, 4096:4096, 8192:8192 }">重新生成主机密钥时的 RSA 密钥大小。</ArgTableRow>
<ArgTableRow arg="host-key-type" typ="enum (rsa | ed25519 | secp256r1 | secp384r1 | secp521r1)">主机密钥类型：`rsa`、`ed25519`、`secp256r1`、`secp384r1` 或 `secp521r1`。ECDSA 值表示曲线名称，不接受通用值 `ecdsa`。更改类型会立即生成该类型的新主机密钥。`host-key-size` 仅适用于 RSA 密钥。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="host-key-fingerprint" typ="string">当前主机密钥的指纹。可用于验证是否正在连接到正确的路由器。</ArgTableRow>
</ArgTable>
