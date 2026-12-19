---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/dynamic-dns"
sidebar_position: 18
title: "DNS 更新"
description: "DNS 更新工具向区域的权威 DNS 服务器发送使用 TSIG hmac-md5 密钥签名的 RFC 2136 动态更新，以将名称指向 IPv4 地址。"
tags:
  - 'dns-updates'
  - 'dynamic-ip'
  - 'hmac-md5'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/dynamic-dns
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "DNS 更新"
---

`/tool/dns-update` 命令向某个区域的权威 DNS 服务器发送一条动态更新（RFC 2136），并将该区域中的一个名称指向一个 IPv4 地址。该更新使用 TSIG 密钥（RFC 8945）签名，服务器可据此验证更新源自您，如同安全动态更新（RFC 3007）。将该命令用于自行运行的区域，例如 BIND 服务器上的区域。

以下两种常见情况无需使用该命令：

- 无需运行 DNS 服务器、但需要名称跟随路由器自身的公网地址时，请使用 [IP Cloud](/docs/network-management/cloud#ddns) 的 DDNS 服务。
- 通过 HTTP 更新的动态 DNS 服务（如 DynDNS），请改用 [Fetch](/docs/system-information-and-utilities/fetch) 更新。

## 前提条件 {#prerequisites}

- 一台对该区域具有权威性的 DNS 服务器，且支持通过 TCP 端口 53 进行动态更新。
- 服务器接受用于更新该区域的 TSIG 密钥，算法为 hmac-md5。RouterOS 仅使用 hmac-md5 签名；该命令没有算法设置项。
- 密钥名称及其以 base64 编码的密钥值，与服务器上的配置一致。例如，在 BIND 上使用 `tsig-keygen -a hmac-md5 dns-update-key` 创建密钥，因为 BIND 默认使用其他算法创建密钥，并通过 `update-policy` 仅允许该密钥更新所需名称。
- 路由器时钟与服务器时钟的差值小于 5 分钟。签名允许 300 秒的差值，因此请通过 [NTP](/docs/system-information-and-utilities/ntp) 保持时钟同步。
- 服务器端防火墙允许来自路由器的 TCP 端口 53 流量。

## 将名称指向地址 {#point-a-name-at-an-address}

将 `office.example.com` 在 DNS 服务器 192.0.2.53 上指向 198.51.100.20，并使用密钥 `dns-update-key`。将该密钥替换为您密钥的 base64 密钥值，并保留引号，因为 base64 值可能以 `=` 结尾：

```ros
/tool/dns-update dns-server=192.0.2.53 zone=example.com \
    name=office address=198.51.100.20 ttl=300 \
    key-name=dns-update-key key="c2VjcmV0LWtleS1mb3ItZXhhbXBsZQ=="
```

`ttl=300` 使记录在其他 DNS 服务器的缓存中保留 5 分钟，以便尽快获取已更改的地址。不设置 `ttl` 时，记录保留一天。

服务器接受更新时，该命令不输出任何内容。服务器拒绝更新时，该命令会显示 `failure:` 消息并停止；Troubleshoot 章节列出了每条消息的含义。

参数的工作方式：

- `name` 相对于 `zone`：当 `zone=example.com` 时，`name=office` 会更新 `office.example.com`。使用完整名称时，名称会被重复拼接：`name=office.example.com` 会更新 `office.example.com.example.com`。名称末尾带点时会被拒绝，并返回 `failure: bad name`。
- 更新操作会先删除该名称的所有 A 记录，然后添加新记录，因此会替换地址，而不是添加第二个地址。
- `ttl` 以秒为单位设置记录的生存时间。未指定 `ttl` 时，该记录的生存时间为 86400 秒（一天）。该时间对会变化的地址而言过长。
- `address` 只能指定一个 IPv4 地址。指定两个地址会失败，并返回 `failure: only one address allowed`；指定 IPv6 地址会被拒绝。该命令仅更新 A 记录。

## 保持名称最新 {#keep-the-name-current}

该命令每次运行都会发送一次更新。要使名称始终指向变化的地址，请在地址变化时通过脚本运行该命令，例如在 WAN 接口的 [DHCP Client](/docs/network-management/dhcp/client) 租约脚本中运行，或定期在 [调度程序](/docs/system-information-and-utilities/scheduler) 条目中运行。脚本会读取当前地址并去除前缀长度（参见 [去除子网掩码](/docs/developer-guides/scripting/scripting-examples#strip-netmask)），然后将该地址传递给 `/tool/dns-update`。

此类脚本需注意以下事项：

- 每次更新都会更改服务器上的区域。将地址与名称当前指向的地址（`:resolve`）进行比较，仅在两者不同时发送更新。
- 在启动时，请等待 [NTP](/docs/system-information-and-utilities/ntp) 同步时钟，以确保服务器接受签名。
- 若路由器位于 NAT 或运营商级 NAT 之后，WAN 接口上的地址不是公网地址。路由器的公网地址见 [IP Cloud](/docs/network-management/cloud) 中的 `public-address`。
- 密钥包含在命令中，因此有权读取该脚本的每个用户都能读取该密钥。

## 故障排查 {#troubleshoot}

| 消息 | 含义 |
| :-- | :-- |
| `failure: update send failed` | 路由器无法打开到服务器 53 端口的 TCP 连接：服务器未运行、未监听 TCP，或防火墙阻止了该连接。 |
| `failure: reply not signed` | 服务器拒绝了签名，例如密钥名称错误或密钥不正确。 |
| `failure: refused` | 服务器拒绝更新，例如密钥没有更新该区域的权限，或未使用密钥发送更新。 |
| `failure: name not within zone` | 名称不在该区域内。请检查 `zone` 和 `name`。 |
| `failure: bad name` | `name` 无效，例如以点号结尾。 |

## 技术细节 {#technical-details}

### Protocol

更新发送至 `dns-server` 的 TCP 端口 53。该消息是针对该区域的 DNS UPDATE（区域段 `example.com. IN SOA`）。其更新段会删除该名称的 A 记录（`office.example.com. ANY A`），并添加新记录（`office.example.com. 86400 IN A 198.51.100.20`）。

### Signature

若同时设置 `key-name` 和 `key`，消息将携带 TSIG 记录，其算法为 `hmac-md5.sig-alg.reg.int`，fudge（允许的时钟偏差）为 300 秒。`key` 为该密钥的 base64 编码值。若未设置 `key-name` 和 `key`，更新将以未签名方式发送，多数服务器会拒绝该更新。

所有参数详情请参阅 [`/tool/dns-update`](/docs/cli-reference/tool/dns-update) 的 CLI 参考。
