---
sidebar_key: "firewall-and-quality-of-service/user-guides/port-knocking"
sidebar_position: 5
title: "端口敲门"
description: "端口敲门使 RouterOS 路由器的管理端口保持关闭，直到客户端按秘密端口序列发起连接；随后防火墙将该客户端加入受信任地址列表。本文包括默认防火墙中的敲门规则、客户端敲门、针对端口扫描的黑名单、使用 layer 7 的口令敲门，以及如何检查列表。"
tags:
  - 'firewall'
  - 'port-knocking'
  - 'security'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/user-guides/port-knocking
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "端口敲门"
---

每个公网 IP 地址都会被机器人和 Shodan 等服务持续扫描，任何人都可以利用扫描结果针对开放端口尝试暴力破解攻击或已知漏洞利用。端口敲击则保持端口关闭：路由器仅监视对一组秘密端口序列的连接尝试。按正确顺序敲击正确端口的客户端会被加入 `secured` 地址列表，防火墙会接受其连接。

典型用例是管理远程站点的路由器，其管理地址不断变化，固定的允许源地址列表无法使用。

端口敲击是一层额外防护，不能替代真正的身份验证。敲击均为明文数据包，任何能够观察您与路由器之间流量的人员都可以重放这些数据包。如条件允许，应通过 VPN 访问管理服务，例如 [WireGuard](/docs/virtual-private-networks/wireguard)；其他措施请参阅 [保护路由器安全](/docs/getting-started/securing-your-router)。

## 通过敲击序列开放访问 {#open-access-with-a-knock-sequence}

示例基于默认配置：面向互联网的接口位于 `WAN` 接口列表中，input 链以规则 `defconf: drop all not coming from LAN` 结尾。敲门规则必须位于该规则之前，否则来自 WAN 侧的敲门流量无法到达这些规则；`place-before` 可将每条规则置于该位置：

```ros
/ip/firewall/filter
add chain=input action=add-src-to-address-list \
    protocol=tcp dst-port=888 in-interface-list=WAN \
    address-list=888 address-list-timeout=30s \
    comment="Port knocking: first knock" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=add-src-to-address-list \
    protocol=tcp dst-port=555 in-interface-list=WAN \
    src-address-list=888 address-list=555 address-list-timeout=30s \
    comment="Port knocking: second knock" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=add-src-to-address-list \
    protocol=tcp dst-port=222 in-interface-list=WAN \
    src-address-list=555 address-list=secured address-list-timeout=30m \
    comment="Port knocking: last knock" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=accept \
    in-interface-list=WAN src-address-list=secured \
    comment="Port knocking: accept knocked clients" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

规则的工作原理：

- 第一次敲门（向 TCP 端口 888 发起连接尝试）会将源地址加入 `888` 列表，有效期为 30 秒。
- 第二次敲门（访问端口 555）仅当源地址位于 `888` 列表时有效，并将该地址加入 `555` 列表。按此方式可任意串联多次敲门：每条规则都要求地址位于上一次敲门的列表中。
- 最后一次敲门（访问端口 222）将地址移至 `secured` 列表，有效期为 30 分钟。
- `accept` 规则接受来自 `secured` 列表中地址的所有传入流量。如仅开放管理端口，请向该规则添加 `protocol=tcp dst-port=22,8291`。
- 顺序错误的敲门无法获得访问权限：仅当地址已位于上一次敲门的列表中时，该次敲门才有效。
- 地址位于 `secured` 列表期间建立的会话在条目过期后仍保持打开状态，因为默认配置在链的前部接受已建立的连接。新的连接需要重新执行敲门序列。

## 从客户端敲门 {#knock-from-a-client}

专用的 port-knocking 客户端可以完成该操作，但使用 `nmap` 的 shell 单行命令同样可行。每次运行 `nmap` 都会向一个端口发送一次连接尝试；整个序列耗时几秒：

```bash
for x in 888 555 222; do nmap -p $x -Pn 203.0.113.1; done
```

将 `203.0.113.1` 替换为路由器的公网地址。端口在 `nmap` 输出中显示为 closed 或 filtered，具体取决于防火墙设置；这是预期行为，因为没有任何服务在这些端口上监听。完成最后一次敲门后，在 30 分钟内按常规方式连接路由器。

## 添加黑名单 {#add-a-blacklist}

如果端口扫描恰好按正确顺序命中敲门端口，就会开放路由器访问；敲门次数较少时，这种情况并非不可能。黑名单可在扫描器成功之前将其阻止。以下规则添加时默认禁用，因此添加过程中不会将你锁定在路由器之外：

```ros
/ip/firewall/filter
add chain=input action=drop \
    in-interface-list=WAN src-address-list=blacklist \
    comment="Port knocking: drop blacklisted" disabled=yes \
    place-before=([find chain=input]->0)
add chain=input action=add-src-to-address-list \
    protocol=tcp dst-port=666 in-interface-list=WAN \
    address-list=blacklist address-list-timeout=1000m \
    comment="Port knocking: bad port" disabled=yes \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=add-src-to-address-list \
    protocol=tcp dst-port=21,22,23,8291,10000-60000 \
    in-interface-list=WAN src-address-list=!secured \
    address-list=blacklist address-list-timeout=1m \
    comment="Port knocking: slow down scans" disabled=yes \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

- 丢弃规则放置在 input 链第一条规则之前（`place-before=([find chain=input]->0)`），被列入黑名单的地址将完全无法敲门或建立连接。在粘贴的命令中，使用 `find` 引用规则：例如 `place-before=0` 的纯数字写法仅在同一会话中执行 `print` 后有效，否则将报错 `item referred by 'place-before' does not exist`。
- 坏端口是指受信任的用户从不使用的端口。对该端口的任何连接尝试都会将源地址列入黑名单，时长为 1000 分钟。
- 第二条规则使端口扫描变慢直至失去意义，同时不会长时间锁定实际用户：对所列端口之一发起连接尝试，会将源地址列入黑名单 1 分钟。该列表可包含除敲门端口以外的所有端口。该规则跳过 `secured` 列表中的地址，因此敲门成功后即可使用这些端口。

:::warning
可能封锁自身地址。启用这些规则后，在敲门前连接 SSH 或 WinBox 会将自身地址列入黑名单 1 分钟，且在此期间敲门请求将被丢弃。被封锁的客户端会在一段时间内持续重试连接，每次重试都可能延长该条目有效期：被封锁后等待 1 分钟，再重新敲门。仅在有其他方式访问路由器时，或在 [安全模式](/docs/getting-started/configuration-management#work-safely-with-safe-mode) 中启用这些规则。
:::

准备就绪后，启用这些规则：

```ros
/ip/firewall/filter/enable [find comment~"^Port knocking"]
```

## 为每次敲门使用密码短语 {#use-a-passphrase-for-each-knock}

还可以进一步要求敲门时提供口令。Layer 7 协议条目匹配数据包载荷中的口令，UDP 敲门规则要求提供该口令。使用 UDP 规则替代第一个 TCP 敲门：

```ros
/ip/firewall/layer7-protocol/add name=pass regexp="^passphrase\$"
/ip/firewall/filter/add chain=input action=add-src-to-address-list \
    protocol=udp dst-port=888 in-interface-list=WAN \
    layer7-protocol=pass address-list=888 address-list-timeout=30s \
    comment="Port knocking: first knock with passphrase" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
/ip/firewall/filter/remove [find comment="Port knocking: first knock"]
```

正则表达式中的 `$` 必须转义为 `\$`，否则 RouterOS 会将其视为变量名的开头；存储的表达式为 `^passphrase$`。该表达式仅匹配完全一致的载荷：口令错误或末尾带有换行符均不匹配。使用 `printf` 或 `echo -n` 发送不带换行符的口令，然后再敲其他端口：

```bash
printf 'passphrase' | nc -u -w1 203.0.113.1 888
for x in 555 222; do nmap -p $x -Pn 203.0.113.1; done
```

:::warning
Layer 7 规则非常消耗资源。除非明确了解其影响，否则不要使用。
:::

## 检查列表 {#check-the-lists}

查看处于敲击序列中间阶段的地址、已受信任的地址和已封锁的地址，并查看每个条目的剩余时间：

```ros
/ip/firewall/address-list/print \
    where list~"^(888|555|secured|blacklist)\$"
```

要解除地址封锁，将该地址从黑名单中删除：

```ros
/ip/firewall/address-list/remove \
    [find list=blacklist address=203.0.113.10]
```

## IPv6

以下规则适用于 IPv4。当路由器可通过 IPv6 访问时，以相同方式将 TCP 敲击规则添加到 `/ipv6/firewall/filter`，并置于丢弃来自 LAN 外部的 IPv6 输入的规则之前。

## 相关主题 {#related-topics}

- [SSH 暴力破解防护](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention) 限制来自同一地址的重复 SSH 连接，并使用同一 `secured` 列表豁免已正确完成端口敲门的客户端。
- [DDoS 防护](/docs/firewall-and-quality-of-service/user-guides/ddos-protection) 检测针对路由器后主机的新建连接泛洪。

有关所有规则属性，请参阅 CLI 参考中的 [`/ip/firewall/filter`](/docs/firewall-and-quality-of-service/firewall/filter)、[`/ip/firewall/address-list`](/docs/cli-reference/ip/firewall/address-list) 和 [`/ip/firewall/layer7-protocol`](/docs/cli-reference/ip/firewall/layer7-protocol)。
