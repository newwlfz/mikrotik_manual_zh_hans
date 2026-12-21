---
sidebar_key: "network-management/cloud"
title: "云"
description: "RouterOS 中的 MikroTik 云服务：路由器的 DDNS 名称、启动时的时钟和时区、云备份、Back To Home（远程回家） VPN 和 File Share。哪些服务默认启用，以及路由器如何连接 MikroTik 云服务器。"
tags:
  - 'cloud'
  - 'ddns'
  - 'ntp'
source: https://manual.mikrotik.com/docs/network-management/cloud
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "云"
---

MikroTik 为 RouterOS 设备提供免费的云服务。这些服务可为路由器分配 DNS 名称、设置时钟和时区、存储备份，并让你在路由器没有公网 IP 地址时，也能访问家庭网络或共享路由器上的文件。路由器始终主动向 MikroTik 服务器发起连接，因此这些服务都不需要在其他设备上配置端口转发。

## Services

| 服务 | 菜单 | 默认启用 | 用途 |
| :-- | :-- | :-- | :-- |
| DDNS | `/ip/cloud` | 否 | 获取一个随路由器公网 IP 地址变化的 DNS 名称。 |
| 时间更新 | `/ip/cloud`、`/system/clock` | 是 | 在路由器启动时设置时钟和时区。 |
| [云备份](/docs/network-management/cloud/cloud-backup) | `/system/backup/cloud` | 否 | 在 MikroTik 服务器上存储加密备份。 |
| [Back To Home](/docs/network-management/cloud/back-to-home) | `/ip/cloud` | 否 | 通过手机或计算机上的 WireGuard VPN 访问家庭网络。 |
| [文件共享](/docs/network-management/cloud/file-share) | `/ip/cloud/back-to-home-file` | 否 | 通过 HTTPS 链接共享路由器存储中的文件。 |

[与 MikroTik 云服务通信](/docs/network-management/cloud/communication-mikrotik-cloud-servers)列出了 RouterOS 到 MikroTik 服务器的所有连接，以及如何逐一关闭它们。

:::info
云服务适用于 MikroTik 设备，以及拥有付费永久许可证的 Cloud Hosted Router (CHR)。在 x86 平台的 RouterOS 中不提供这些服务。
:::

## DDNS

动态 DNS（DDNS）为路由器提供一个位于 `sn.mynetname.net` 下的 DNS 名称，该名称会跟随其公网 IP 地址。当 ISP 更改地址时，可通过该名称访问路由器。

要启用 DDNS 并查看该名称：

```ros
[admin@MikroTik] > /ip/cloud/set ddns-enabled=yes
[admin@MikroTik] > /ip/cloud/print
          ddns-enabled: yes
  ddns-update-interval: none
           update-time: yes
        public-address: 203.0.113.10
              dns-name: hf1234abcd5.sn.mynetname.net
                status: updated
      back-to-home-vpn: revoked-and-disabled
```

该设备的名称保持不变，路由器会自动更新它。要立即发送更新（例如在更改互联网连接后）：

```ros
/ip/cloud/force-update
```

该名称仅使路由器更易于查找。它不会开放任何访问：默认防火墙会丢弃来自互联网的连接。如需远程访问路由器，请使用 [Back To Home](/docs/network-management/cloud/back-to-home)，或[通过 VPN 开放远程访问](/docs/getting-started/securing-your-router#remote-access-from-the-internet-advanced)。也可为该名称获取 [Let's Encrypt 证书](/docs/authentication-authorization-accounting/certificates#lets-encrypt-certificate)。

要让该名称解析为路由器自身的地址而非公网地址，例如在您的网络内通过名称访问路由器：

```ros
/ip/cloud/advanced/set use-local-address=yes
```

关闭 DDNS：

```ros
/ip/cloud/set ddns-enabled=auto
```

随后，路由器会请求云服务器删除该名称。使用 `auto` 时，只要启用了 Back To Home，DDNS 就会保持开启；因此，如果您使用 Back To Home，请先将其关闭。

## 时间更新 {#time-update}

路由器启动时，会从云服务器设置时钟和时区，除非已启用 [NTP 客户端](/docs/system-information-and-utilities/ntp)。此功能不需要 DDNS。云时间为近似值：如需准确的时钟，请使用 NTP 客户端。

要阻止路由器向云服务器请求时间和时区：

```ros
/ip/cloud/set update-time=no
/system/clock/set time-zone-autodetect=no
```

## 技术细节 {#technical-details}

### 路由器如何连接到云 {#how-the-router-reaches-the-cloud}

路由器通过 UDP 端口 15252 向 `cloud2.mikrotik.com` 发送加密请求。云服务器会回复收到请求的来源地址，路由器会将其显示在 `public-address` 中；当路由器也通过 IPv6 连接到服务器时，还会显示在 `public-address-ipv6` 中。在 NAT 后面，这是 NAT 设备的公网地址，而不是路由器上的地址。对于具有多条互联网连接的路由器，该地址是通往 `cloud2.mikrotik.com` 的路由所使用的那条连接的地址。

当无法从互联网直接访问路由器时，Back To Home 和 File Share 会通过 MikroTik 中继服务器建立连接。路由器会与最近的中继服务器保持连接，客户端通过该连接访问路由器。流量始终保持端到端加密：密钥只存在于路由器和客户端上，因此中继服务器无法读取数据。

### DDNS 更新 {#ddns-updates}

- 该名称由设备序列号的小写形式后接 `.sn.mynetname.net` 组成。它会解析为 `public-address`，生存时间（TTL）为 60 秒；当路由器还具有 `public-address-ipv6` 时，也会解析为该地址。
- 在 NAT 后面，路由器无法在自己的接口上看到其公网地址，此时路由器每分钟发送一次更新。
- 当 DDNS 关闭时（`ddns-enabled=auto` 且未启用 Back To Home），`force-update` 不起作用。
- 当 DDNS 关闭时，路由器会向云服务器发送删除请求，该名称会在几分钟内停止解析。
- 使用 `use-local-address=yes` 时，该名称解析为路由器发送请求所用的源地址，而 `public-address` 仍显示公网地址。
- 当云服务器无响应时，`status` 显示 `updating...`，路由器会以逐渐延长的间隔重试。`failed to connect` 表示请求未收到回复。

### 启动时的时间更新 {#time-update-at-startup}

- 路由器启动后，会向云服务器请求一次时间，使用 `ddns-enabled=auto` 时也是如此。DDNS 更新和 `force-update` 不会再次设置时钟。
- 当 NTP 客户端启用时，路由器不会使用云时间，即使 NTP 客户端无法访问任何服务器也是如此。
- 路由器会记录时钟的每次更改，例如：

  ```text
  system,critical,info cloud change time Sep/24/2026 03:01:57 => Sep/24/2026 06:25:50
  ```

- 对于 `time-zone-autodetect`，云服务器会查询路由器公网 IP 地址的位置，路由器随后应用该时区，包括夏令时。

有关所有属性，请参阅 CLI 参考中的 [`/ip/cloud`](/docs/network-management/cloud) 和 [`/ip/cloud/advanced`](/docs/cli-reference/ip/cloud/advanced)。
