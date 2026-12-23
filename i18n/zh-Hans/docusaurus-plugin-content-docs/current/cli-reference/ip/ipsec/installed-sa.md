---
sidebar_key: "cli-reference/ip/ipsec/installed-sa"
title: "installed-sa"
source: https://manual.mikrotik.com/docs/cli-reference/ip/ipsec/installed-sa
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/ipsec/installed-sa 
**类型：** Directory

该菜单提供已安装的安全关联的信息，包括密钥。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="S" typ="seen-traffic">流量是否已通过该 SA。</ArgTableRow>
<ArgTableRow arg="H" typ="hw-aead">是否使用硬件 AEAD 加速。</ArgTableRow>
<ArgTableRow arg="A" typ="AH">SA 是否使用 AH 协议。</ArgTableRow>
<ArgTableRow arg="E" typ="ESP">SA 是否使用 ESP 协议。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="spi" typ="num">安全参数索引值。</ArgTableRow>
<ArgTableRow arg="state" typ="enum (larval | mature | dying | dead) { larval:0, mature:1, dying:2, dead:3 }">当前 SA 状态。</ArgTableRow>
<ArgTableRow arg="auth-algorithm" typ="enum (none | md5 | sha1 | sha256 | sha512) { none:0, md5:2, sha1:3, sha256:5, sha512:7 }">认证算法。</ArgTableRow>
<ArgTableRow arg="enc-algorithm" typ="enum (none | des | 3des | null | aes-cbc | aes-ctr | aes-gcm | blowfish | twofish | camellia | chacha20poly1305) { none:0, des:2, 3des:3, null:11, aes-cbc:12, aes-ctr:13, aes-gcm:20, blowfish:7, twofish:253, camellia:22, chacha20poly1305:254 }">加密算法。</ArgTableRow>
<ArgTableRow arg="enc-key-size" typ="num">加密密钥长度，单位为位。</ArgTableRow>
<ArgTableRow arg="auth-key" typ="string">身份验证密钥值。</ArgTableRow>
<ArgTableRow arg="enc-key" typ="string">加密密钥值。</ArgTableRow>
<ArgTableRow arg="addtime" typ="date">添加 SA 的时间。</ArgTableRow>
<ArgTableRow arg="expires-in" typ="time">SA 过期前剩余的时间。</ArgTableRow>
<ArgTableRow arg="add-lifetime" typ="composite { soft: time
, hard: time
 }">
添加的 SA 生存时间，格式为 soft/hard：
- soft：经过该时间段后，IKE 将尝试建立新的 SA；
- hard：经过该时间段后，SA 将被删除。
</ArgTableRow>
<ArgTableRow arg="current-bytes" typ="num">SA 处理的字节数。</ArgTableRow>
<ArgTableRow arg="current-packets" typ="num">SA 处理的数据包数。</ArgTableRow>
<ArgTableRow arg="invalid-packets" typ="num">无效数据包的数量。</ArgTableRow>
<ArgTableRow arg="replay" typ="num">重放窗口大小。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="src-address" typ="super { src-address: alt { ipv6: ip6Addr
, ip: ipAddr
 }
, [port] :num
 }">源地址和端口。</ArgTableRow>
<ArgTableRow arg="dst-address" typ="super { dst-address: alt { ipv6: ip6Addr
, ip: ipAddr
 }
, [port] :num
 }">目的地址和端口。</ArgTableRow>
</ArgTable>
