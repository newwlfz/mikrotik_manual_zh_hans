---
title: "DDoS protection"
description: 'Limit denial-of-service attacks with RouterOS firewall rules: count new connections per source and destination with dst-limit, put pairs that exceed the rate on address lists and drop them in the raw table. Covers how the detection works, its limits, protecting the router itself, SYN floods with TCP SYN cookies and why SYN-ACK floods are dropped as invalid.'
tags:
  - 'firewall'
  - 'ddos'
  - 'syn-flood'
source: https://manual.mikrotik.com/docs/7.25/firewall-and-quality-of-service/user-guides/ddos-protection
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T05:31:34.796Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

拒绝服务（DoS）攻击或分布式拒绝服务（DDoS）攻击是一种恶意行为：攻击者以大量 Internet 流量淹没目标或其周边基础设施，从而中断目标服务器、服务或网络的正常流量。DDoS 攻击有多种类型，例如 HTTP 泛洪、SYN 泛洪和 DNS 放大。

![Diagram of a DDoS attack: an attacker controls a botnet of several computers, and all of them send traffic through the gateway to one victim server](/img/d7c46fdda6459931.jpg)

本页的防火墙规则统计每个源地址与目标地址之间新建连接的数量。当某一地址对新建连接的速率超过配置速率时，两个地址都会加入地址列表，raw 表中的规则会在连接跟踪之前丢弃两者之间的流量，从而尽可能降低泛洪对路由器的开销。

路由器上的任何规则都无法应对占满 Internet 连接本身的攻击：流量抵达时带宽已被占用。此类攻击必须由 ISP 在上游进行过滤。

这些规则是正确配置的防火墙的补充，不能替代防火墙。基本配置请参阅 [保护路由器安全](/docs/getting-started/securing-your-router)。

## 检测并丢弃连接洪泛 {#detect-and-drop-connection-floods}

```ros
/ip/firewall/filter
add chain=forward action=jump jump-target=detect-ddos \
    connection-state=new
add chain=detect-ddos action=return \
    dst-limit=32,32,src-and-dst-addresses/10s
add chain=detect-ddos action=add-dst-to-address-list \
    address-list=ddos-targets address-list-timeout=10m
add chain=detect-ddos action=add-src-to-address-list \
    address-list=ddos-attackers address-list-timeout=10m
/ip/firewall/raw
add chain=prerouting action=drop \
    src-address-list=ddos-attackers dst-address-list=ddos-targets
```

地址列表无需预先存在：当规则添加第一条条目时，RouterOS 会创建 `ddos-attackers` 和 `ddos-targets`。

在采用默认配置的路由器上，可将 jump 规则添加到 forward 链的末尾。已建立的连接会在链的靠前位置被接受，因此只有新连接会到达该规则：来自 LAN 的连接，以及来自互联网并经 destination NAT 规则转发到路由器后方主机的连接。

对于此类端口转发服务，raw 规则不匹配。raw 表在 destination NAT 之前处理数据包，因此将路由器的公网地址识别为目标地址，而 `ddos-targets` 中保存的是路由器后方主机的地址。如需同时丢弃此类洪泛，请在 NAT 之后、默认 fasttrack 规则之前添加一条 filter 规则，丢弃列表中列出的地址组合：

```ros
/ip/firewall/filter/add chain=forward action=drop \
    src-address-list=ddos-attackers dst-address-list=ddos-targets \
    comment="drop DDoS pairs after destination NAT" \
    place-before=[find comment="defconf: fasttrack"]
```

### 检测的工作原理 {#how-the-detection-works}

1. 第一条规则将通过路由器的每个新连接发送到 `detect-ddos` 链。
2. `return` 规则在该地址对未超过 `dst-limit=32,32,src-and-dst-addresses/10s` 的限制时，将连接返回 forward 链。格式为 `rate[/time],burst,mode[/expire]`：
   - `32` - 速率：每秒 32 个新连接（时间间隔默认为 1 秒）。
   - `32` - 突发量：一个地址对可以不等待地打开 32 个连接；配额按该速率重新补充，上限为该突发量。
   - `src-and-dst-addresses` - 每一个源地址和目标地址的组合均单独计数。
   - `10s` - 一个地址对在 10 秒内没有发送任何数据即被遗忘。
3. 当一个地址对超过限制时，`return` 规则不再匹配。接下来的两条规则将目标地址添加到 `ddos-targets`，将源地址添加到 `ddos-attackers`，有效期均为 10 分钟。
4. raw 规则在条目过期前丢弃列表中任意攻击者发往列表中任意目标的全部流量。对于端口转发目标，则由上一节的 filter 规则丢弃该流量。

使用这些规则时，一个源地址尽可能快地向一个目标地址打开新连接，可通过的连接数会略多于 32 个：突发量加上突发期间该速率允许的连接数。下一个连接会将两个地址都加入列表，此后 raw 规则将丢弃它们之间的全部流量。

### 检测的局限性 {#limits-of-the-detection}

- 速率按源地址与目标地址配对统计。来自多个源地址、每个源地址均低于每秒 32 个新建连接的攻击不会被检测到。
- 繁忙的合法客户端（例如代理或办公室的 NAT 网关）对单个服务器的连接速率可能超过每秒 32 个新建连接。调高该速率，或在 jump 规则之前放行此类地址的连接。
- 这些规则仅监视转发流量（`chain=forward`）。如需同时监视发往路由器本机的连接，请将相同的 jump 规则添加到 input 链：

  ```ros
  /ip/firewall/filter/add chain=input action=jump \
      jump-target=detect-ddos connection-state=new
  ```

### 检查并取消封禁 {#check-and-unblock}

列出已检测到的地址对及每条记录的剩余时间，并查看 raw 规则（以及针对端口转发服务，filter 规则）丢弃了多少数据包：

```ros
/ip/firewall/address-list/print where list~"^ddos-"
/ip/firewall/raw/print stats
/ip/firewall/filter/print stats where comment~"DDoS pairs"
```

如需释放误列入的地址，请从两个列表中删除其记录：

```ros
/ip/firewall/address-list/remove \
    [find list~"^ddos-" address=198.51.100.7]
```

## 防御 SYN 泛洪攻击 {#protect-against-syn-floods}

SYN 泛洪是一种 DoS 攻击形式，攻击者向目标系统连续发送 SYN 请求，试图耗尽服务器资源，使系统无法响应合法流量。对于路由器自身的 TCP 服务，请启用 TCP SYN cookies（默认值为 `no`）：

```ros
/ip/settings/set tcp-syncookies=yes
```

RouterOS 随后在套接字的 SYN backlog 队列溢出时发送 SYN cookies。SYN cookie 是一种包含小型加密哈希的 SYN-ACK 数据包，响应客户端会通过其 ACK 数据包回显该哈希。如果路由器未在回复数据包中看到此 cookie，则将该连接视为伪造连接并丢弃。SYN cookies 会阻止使用 TCP 扩展，可能降低某些服务的性能，例如 SMTP 中继。

## SYN-ACK 泛洪攻击 {#syn-ack-floods}

A SYN-ACK flood is an attack method that involves sending a target server spoofed SYN-ACK packets at a high rate. The server requires significant resources to process such packets out-of-order (outside the usual SYN, SYN-ACK, ACK TCP three-way handshake). It can become so busy handling the attack traffic that it cannot handle legitimate traffic, and the attackers achieve a DoS/DDoS condition.

A SYN-ACK that belongs to no tracked connection has `connection-state=invalid`, also with `loose-tcp-tracking=yes`, the default. Such packets never reach the `detect-ddos` chain, which only sees new connections. The default configuration drops invalid packets in the input and forward chains; keep those rules to stop SYN-ACK floods.

## Related topics

- [SSH brute-force protection](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention) uses address lists in the same way to protect the router's own SSH service against password guessing.
- [Port knocking](/docs/firewall-and-quality-of-service/user-guides/port-knocking) keeps management ports closed until a client sends the right sequence of connection attempts.
- [Connection tracking](/docs/firewall-and-quality-of-service/connection-tracking) explains the connection states the rules match on.

For all rule properties, see [`/ip/firewall/filter`](/docs/cli-reference/ip/firewall/filter), [`/ip/firewall/raw`](/docs/cli-reference/ip/firewall/raw) and [`/ip/settings`](/docs/cli-reference/ip/settings) in the CLI reference.
