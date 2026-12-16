---
title: "Port knocking"
description: 'Port knocking keeps the management ports of a RouterOS router closed until a client connects to a secret sequence of ports; the firewall then adds the client to a trusted address list. Covers the knock rules in the default firewall, knocking from a client, a blacklist against port scans, a passphrase knock with layer 7, and checking the lists.'
tags:
  - 'firewall'
  - 'port-knocking'
  - 'security'
source: https://manual.mikrotik.com/docs/7.25/firewall-and-quality-of-service/user-guides/port-knocking
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T05:31:34.796Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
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
可能封锁自身地址。启用这些规则后，在敲门前连接 SSH 或 WinBox 会将自身地址列入黑名单 1 分钟，且在此期间敲门请求将被丢弃。被封锁的客户端会在一段时间内持续重试连接，每次重试都可能延长该条目有效期：被封锁后等待 1 分钟，再重新敲门。仅在有其他方式访问路由器时，或在 [安全模式](/docs/getting-started/configuration-management#safe-mode) 中启用这些规则。
:::

准备就绪后，启用这些规则：

```ros
/ip/firewall/filter/enable [find comment~"^Port knocking"]
```

## 为每次敲门使用密码短语 {#use-a-passphrase-for-each-knock}

You can go further and require a passphrase with a knock. A layer 7 protocol entry matches the passphrase in the packet payload, and a UDP knock rule requires it. Use the UDP rule instead of the first TCP knock:

```ros
/ip/firewall/layer7-protocol/add name=pass regexp="^passphrase\$"
/ip/firewall/filter/add chain=input action=add-src-to-address-list \
    protocol=udp dst-port=888 in-interface-list=WAN \
    layer7-protocol=pass address-list=888 address-list-timeout=30s \
    comment="Port knocking: first knock with passphrase" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
/ip/firewall/filter/remove [find comment="Port knocking: first knock"]
```

The `$` in the regular expression must be escaped as `\$`, otherwise RouterOS reads it as the start of a variable name; the stored expression is `^passphrase$`. The expression matches only the exact payload: a wrong passphrase or a trailing newline does not count. Send the passphrase without a newline, with `printf` or `echo -n`, then knock on the other ports:

```bash
printf 'passphrase' | nc -u -w1 203.0.113.1 888
for x in 555 222; do nmap -p $x -Pn 203.0.113.1; done
```

:::warning
Layer 7 rules are very resource-intensive. Do not use them unless you know what you are doing.
:::

## Check the lists

See which addresses are in the middle of a knock sequence, which are trusted and which are blocked, with the time left for each entry:

```ros
/ip/firewall/address-list/print \
    where list~"^(888|555|secured|blacklist)\$"
```

To unblock an address, remove it from the blacklist:

```ros
/ip/firewall/address-list/remove \
    [find list=blacklist address=203.0.113.10]
```

## IPv6

These rules apply to IPv4. When the router is reachable over IPv6, add the TCP knock rules to `/ipv6/firewall/filter` in the same way, before the rule that drops IPv6 input from outside the LAN.

## Related topics

- [SSH brute-force protection](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention) limits repeated SSH connections from one address and uses the same `secured` list to exempt clients that knocked correctly.
- [DDoS protection](/docs/firewall-and-quality-of-service/user-guides/ddos-protection) detects floods of new connections towards hosts behind the router.

For all rule properties, see [`/ip/firewall/filter`](/docs/cli-reference/ip/firewall/filter), [`/ip/firewall/address-list`](/docs/cli-reference/ip/firewall/address-list) and [`/ip/firewall/layer7-protocol`](/docs/cli-reference/ip/firewall/layer7-protocol) in the CLI reference.
