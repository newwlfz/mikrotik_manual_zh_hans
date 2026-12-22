---
sidebar_key: "cli-reference/ip/ipsec/proposal"
sidebar_position: 9
title: "proposal"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ipsec/proposal
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/ipsec/proposal 
**类型：** 目录

IKE 守护进程为特定策略建立 SA 时将发送的提议信息。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">项目是否已禁用。</ArgTableRow>
<ArgTableRow arg="*" typ="default">是否为默认项。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">提议名称。</ArgTableRow>
<ArgTableRow arg="auth-algorithms" typ="ubit (sha512, sha256, sha1, md5, null)">允许的认证算法。MD5 使用 128 位密钥，SHA1 使用 160 位密钥。</ArgTableRow>
<ArgTableRow arg="enc-algorithms" typ="ubit (chacha20poly1305, aes-256-cbc, aes-256-ctr, aes-256-gcm, camellia-256, aes-192-cbc, aes-192-ctr, aes-192-gcm, camellia-192, aes-128-cbc, aes-128-ctr, aes-128-gcm, camellia-128, 3des, blowfish, twofish, des, null)">允许的加密算法。</ArgTableRow>
<ArgTableRow arg="lifetime" typ="time">阶段 2 生命周期。</ArgTableRow>
<ArgTableRow arg="pfs-group" typ="enum (none | ecp256 | ecp384 | ecp521 | modp6144 | modp4096 | modp3072 | modp2048 | modp1536 | modp1024 | modp768) { none:0 }">完美前向保密组。</ArgTableRow>
</ArgTable>
