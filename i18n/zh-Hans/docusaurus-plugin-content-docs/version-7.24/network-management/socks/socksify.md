---
title: "Socksify"
description: "Socksify 可将特定流量通过 SOCKS 代理服务器进行路由，使不具备原生代理支持的应用程序也能使用代理。它支持多种服务，并可配合防火墙过滤器进行配置，从而实现精确的流量管理，其中还包含使用 TOR 的示例。"
tags:
  - 'socksify'
  - 'firewall'
  - 'nat'
source: https://manual.mikrotik.com/docs/7.24/network-management/socks/socksify
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T21:08:49.953Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

[*Socksify CLI Reference*](/docs/cli-reference/ip/socksify)

Socksify 是一项服务，允许路由器通过 SOCKS 代理服务器发送特定流量，即使应用程序本身不原生支持代理连接。  
它拦截网络调用，并通过已配置的 SOCKS 代理重定向这些调用。

Socksify 服务与 [NAT](/docs/firewall-and-quality-of-service/firewall/nat) action=`socksify` 结合使用。可使用所有可用的防火墙过滤器，精确选择仅需通过 SOCKS 代理重定向的按应用/源流量。

可同时配置多个 Socksify 服务，从而允许连接到多个 SOCKS 服务器，以便更好地管理流量。

### 属性说明 {#property-description}

**子菜单：** `/ip/socksify`

| 属性 | 说明 |
| :-- | :-- |
| **disabled** (*yes* \| *no*; Default: yes) | Socksify 记录是否启用。 |
| **socks5-password** (*string*; Default: ) | 用于访问 SOCKS5 代理服务器的密码。 |
| **socks5-user**(*string*; Default: ) | 用于访问 SOCKS5 代理服务器的用户名。 |
| **connection-timeout** (*integer:* 0..3000; Default: 60) | 以秒为单位的时间，指定在建立连接时等待 SOCKS 代理或目标响应的时长，超时后将以错误中止。将该值设为 0 将禁用连接超时。 |
| **name**(*string*; Default: ) | Socksify 服务的名称。 |
| **socks5-port**(*integer*: 1..65535; Default: 1080) | SOCKS5 代理服务器的监听端口。 |
| **socks5-server**(*IPv4;* Default: 0.0.0.0 ) | SOCKS5 代理服务器的 IP 地址。（仅支持 IPv4 地址） |
| **port** (*integer*: 1..65535; Default: 952) | Socksify 服务将使用的 TCP 端口。 |

## 配置示例 {#configuration-examples}

### 与 TOR SOCKS5 代理服务器配合使用 {#use-in-combination-with-tor-socks5-proxy-server}

对于没有集成 SOCKS 支持的应用程序，可将 Socksify 与 TOR 配合使用，以获得更好的隐私性和匿名性。  
以下配置可让您通过 TOR SOCKS5 代理服务器转发 HTTP/s 流量。  
首先，您需要配置 socksify 服务。

```ros
/ip/socksify 
add connection-timeout=10 disabled=no name=TOR_socksify socks5-port=9050 socks5-server=<TOR_SOCKS_proxy_IP>
```

之后，您需要配置防火墙，确保对正确的流量进行 socksify 处理，并允许 SOCKS 流量通过。

```ros
/ip/firewall/filter
add action=accept chain=input dst-port=952 protocol=tcp src-address=<SOCKS_client_IP> 
/ip/firewall/nat
add action=socksify chain=dstnat dst-port=80,443 protocol=tcp socksify-service=TOR_socksify src-address=<SOCKS_client_IP> 
```

### TOR Container 和安全 DNS 教程 {#tor-container-and-secure-dns-tutorial}

由于 RouterOS 支持运行 Container，你也可以在 Container 中设置 Tor 代理。此外，如果你要使用 Tor 浏览网页，应考虑保护 DNS 请求。

详细的分步操作说明请观看视频 [此处](https://www.youtube.com/watch?v=ECRjxpb5IgE&lc=Ugy6V6EEAwyu2UC8ZJB4AaABAg)。
