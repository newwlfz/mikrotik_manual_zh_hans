---
sidebar_key: "cli-reference/interface/macsec/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/macsec/monitor
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-18T00:04:46.611Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

-----------

## interface/macsec/monitor
**条件：** !smips
**类型：** 命令

显示 MACsec 接口的 key-server 角色和当前加密套件。有关协商和故障排除，请参阅 [MACsec](/docs/bridging-and-switching)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-server" typ="bool">Whether this interface is the key server that generates and distributes Secure Association Keys for the point-to-point link.</ArgTableRow>
<ArgTableRow arg="cipher-suite" typ="enum (aes-gcm-128 | aes-gcm-256 | aes-gcm-xpn-128 | aes-gcm-xpn-256)">
Cipher suite selected for the active MACsec session. The key server selects the first common suite in its own profile order.

- `aes-gcm-128` - AES-GCM with a 128-bit key.
- `aes-gcm-xpn-128` - AES-GCM with a 128-bit key and extended packet numbering (XPN).
</ArgTableRow>

</ArgTable>
