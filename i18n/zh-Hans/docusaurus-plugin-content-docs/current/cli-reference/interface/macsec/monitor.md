---
sidebar_key: "cli-reference/interface/macsec/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/macsec/monitor
captured_at: '2026-12-23T17:12:36.472Z'
---

-----------

## interface/macsec/monitor
**条件：** !smips
**类型：** 命令

显示 MACsec 接口的 key-server 角色和当前加密套件。有关协商和故障排除，请参阅 [MACsec](../../../bridging-and-switching.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="key-server" typ="bool">该接口是否为密钥服务器，负责为点对点链路生成并分发安全关联密钥。</ArgTableRow>
<ArgTableRow arg="cipher-suite" typ="enum (aes-gcm-128 | aes-gcm-256 | aes-gcm-xpn-128 | aes-gcm-xpn-256)">
为活动 MACsec 会话选择的密码套件。密钥服务器按自身配置文件顺序选择第一个双方共有的套件。
- `aes-gcm-128` - 使用 128 位密钥的 AES-GCM。
- `aes-gcm-xpn-128` - 使用 128 位密钥和扩展数据包编号（XPN）的 AES-GCM。
</ArgTableRow>

</ArgTable>
