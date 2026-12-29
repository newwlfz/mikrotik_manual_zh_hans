---
sidebar_key: "cli-reference/ip/ipsec/profile"
sidebar_position: 8
title: "profile"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ipsec/profile
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

-----------

## ip/ipsec/profile
**类型：** 目录

配置文件定义了在 Phase 1 期间用于 IKE 协商的参数集。这些参数可与其他对等体配置共享。

<ArgTable c1="标志" c2="名称" c3="描述">
<ArgTableRow arg="*" typ="default">是否为默认项。</ArgTableRow>
</ArgTable>

<ArgTable c1="参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string" mandatory="1">配置文件名称。</ArgTableRow>
<ArgTableRow arg="hash-algorithm" typ="enum (md5 | sha1 | sha256 | sha384 | sha512)">哈希算法。</ArgTableRow>
<ArgTableRow arg="prf-algorithm" typ="enum (auto | sha1 | sha256 | sha384 | sha512)">PRF 算法（仅 IKEv2）。</ArgTableRow>
<ArgTableRow arg="enc-algorithm" typ="ubit (aes-256, aes-192, aes-128, 3des, des)">加密算法。</ArgTableRow>
<ArgTableRow arg="dh-group" typ="ubit (x25519, ecp256, ecp384, ecp521, modp6144, modp4096, modp3072, modp2048, modp1536, modp1024, modp768)">Diffie-Hellman 组。</ArgTableRow>
<ArgTableRow arg="lifetime" typ="time">第 1 阶段生存时间（仅 IKEv1）。</ArgTableRow>
<ArgTableRow arg="lifebytes" typ="num">第 1 阶段生存时间（以字节计，仅 IKEv1）。它仅作为管理值添加到提议中。用于远程对等方要求特定 lifebytes 值才能建立第 1 阶段的场景。</ArgTableRow>
<ArgTableRow arg="proposal-check" typ="enum (obey | strict | claim | exact) { obey:1, strict:2, claim:3, exact:4 }">
第 2 阶段生存时间检查逻辑：
- `claim` - 取提议的生存时间和配置的生存时间中较短者，并通知发起方。
- `exact` - 要求生存时间相同。
- `obey` - 接受发起方发送的任何值。
- `strict` - 如果提议的生存时间比默认值长，则拒绝该提议，否则接受提议的生存时间。
</ArgTableRow>
<ArgTableRow arg="nat-traversal" typ="bool">使用 Linux NAT-T 机制解决 IPsec 对等体之间因 NAT 路由器而导致的 IPsec 不兼容问题。该机制仅可用于 ESP 协议（AH 在设计上不受支持，因为它会对包括 IP 头在内的整个数据包进行签名，而 NAT 会修改 IP 头，导致 AH 签名失效）。该方法将 IPsec ESP 流量封装到 UDP 流中，以克服导致 ESP 与 NAT 不兼容的一些小问题。</ArgTableRow>
<ArgTableRow arg="ppk" typ="enum (no | psk | qkd | psk-ike-initial)">后量子预共享密钥（仅 IKEv2）。也接受 `/system/keymat-provider` 中某条目的名称，由该条目提供密钥。</ArgTableRow>
<ArgTableRow arg="dpd-interval" typ="alt { special: enum (disable-dpd) { disable-dpd:0 }
, num: time [ .. 3600]
 }">对等体失效检测间隔。</ArgTableRow>
<ArgTableRow arg="dpd-maximum-failures" typ="num">在对等体被视为失效之前允许的最大 DPD 失败次数（仅适用于 IKEv1）。</ArgTableRow>
</ArgTable>
