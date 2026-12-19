---
sidebar_key: "network-management/socks/socksify"
sidebar_position: 1
title: "Socksify"
description: "Socksify 通过上游 SOCKS5 服务器转发由防火墙 NAT 规则选择的流量，因此不支持 SOCKS 的应用程序也能使用 SOCKS 代理。包含一个 Tor 代理示例。"
tags:
  - 'socksify'
  - 'firewall'
  - 'nat'
source: https://manual.mikrotik.com/docs/network-management/socks/socksify
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:45:35.955Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "memory"
---

Socksify 通过上游 SOCKS5 服务器转发由防火墙规则选中的流量，适用于自身不支持 SOCKS 的应用。带有 `action=socksify` 的目标 NAT 规则会将匹配的连接重定向到该服务，该服务再请求 SOCKS 服务器连接到该连接的原始目标地址。

可同时配置多个 socksify 服务，每个服务转发至各自的上游服务器，因此不同类别的流量可以使用不同的代理。

Prerequisites:

- 上游服务器必须支持 SOCKS5。RouterOS SOCKS 服务器在设置为 `version=5` 时可用；使用默认的 `version=4` 时会拒绝 SOCKS5 客户端。
- `socks5-server` 仅接受 IPv4 地址。
- 新记录创建时处于禁用状态。记录的设置更改需在禁用并重新启用该记录后生效，运行期间不会生效。
- 上游凭据在 `print detail` 输出中以明文显示。

该服务拒绝代理指向 LAN 目标（RFC 1918 私有地址）的连接；日志在 `socksify` 主题下显示 `cannot socksify LAN destination`。

:::warning
使用 NAT 规则匹配器仔细选择需要重定向的流量。始终使用 `dst-address-type=!local` 排除路由器自身的地址：否则，匹配范围过大的规则会将路由器自身的服务（例如 SSH 或 WebFig）重定向到代理，从而切断管理访问。
:::

## 与 Tor 代理配合使用 {#use-in-combination-with-a-tor-proxy}

Socksify 可通过 Tor 转发流量以保护隐私。该配置通过 Tor SOCKS5 代理服务器转发 HTTP 和 HTTPS 流量。

首先创建 socksify 服务：

```ros
/ip/socksify
add connection-timeout=10 disabled=no name=Tor_socksify socks5-port=9050 socks5-server=<TOR_SOCKS_PROXY_IP>
```

然后配置防火墙，对选定流量执行 Socksify 处理，并允许其到达该服务：

```ros
/ip/firewall/filter
add action=accept chain=input dst-port=952 protocol=tcp src-address=<SOCKS_CLIENT_IP>
/ip/firewall/nat
add action=socksify chain=dstnat dst-address-type=!local dst-port=80,443 protocol=tcp socksify-service=Tor_socksify src-address=<SOCKS_CLIENT_IP>
```

需要 input accept 规则，因为重定向的连接会到达路由器本身（Socksify 服务的端口 952）；当 input 过滤器丢弃来自客户端的流量时，服务将无法看到这些连接。`dst-address-type=!local` 匹配器会将发往路由器自身地址的流量排除在代理之外。

## Tor Container 和安全 DNS 教程 {#tor-container-and-secure-dns-tutorial}

RouterOS 也可以在 Container 中运行 Tor 代理。使用 Tor 浏览网页时，也请考虑保护 DNS 请求。

详细的分步操作说明，请观看 [Tor Container 与安全 DNS 教程视频](https://www.youtube.com/watch?v=ECRjxpb5IgE&lc=Ugy6V6EEAwyu2UC8ZJB4AaABAg)。
