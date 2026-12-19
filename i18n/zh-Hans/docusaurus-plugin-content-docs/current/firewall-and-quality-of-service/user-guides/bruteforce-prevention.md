---
sidebar_key: "firewall-and-quality-of-service/user-guides/bruteforce-prevention"
sidebar_position: 1
title: "SSH 暴力破解防护"
description: "通过防火墙规则保护 RouterOS 上面向互联网的 SSH 服务，该规则按源地址统计新连接，并阻止短时间内建立过多连接的源地址。本文涵盖将 SSH 对外开放前的准备事项、在默认防火墙中放置规则、豁免受信任地址、IPv6、检查与解除阻止，以及这些规则仍允许的密码猜测次数。"
tags:
  - 'ssh'
  - 'bruteforce-prevention'
  - 'security'
  - 'firewall'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:16:55.444Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "SSH 暴力破解防护"
---

每个公网 IP 地址都会持续收到自动登录尝试。RouterOS 会延迟对每次登录失败的响应，以减慢猜测速度，但不会阻止源地址。如果路由器上的 SSH 可从互联网访问，bot 就可以无限期地猜测密码。

本页防火墙规则统计来自每个源地址的新 SSH 连接数，并阻止在短时间内打开过多连接的源地址。使用[默认配置](/docs/getting-started/configuration-management/default-configurations)时，防火墙会丢弃 WAN 侧的所有管理访问，因此无需这些规则。

## 先降低暴露风险 {#reduce-the-exposure-first}

速率限制只能减慢攻击者。以下措施可以直接消除风险；在将 SSH 开放至互联网之前，请考虑这些措施：

- 通过 VPN 访问路由器，例如使用 [WireGuard](/docs/virtual-private-networks/wireguard)，并在 WAN 侧保持 SSH 关闭。
- 仅允许从用于管理路由器的地址通过 SSH 访问，具体见 [保护路由器安全](/docs/getting-started/securing-your-router#management-service-ports)。
- 使用 [SSH 密钥](/docs/management-tools/ssh#log-in-with-a-public-key) 登录，并通过 `/ip/ssh/set password-authentication=no` 关闭密码登录。这样密码猜测无从下手。默认设置为 `yes-if-no-key` 时，仅未配置密钥的用户可使用密码登录。
- 通过 [端口敲门](/docs/firewall-and-quality-of-service/user-guides/port-knocking) 隐藏端口，使 SSH 仅向知道敲门序列的客户端开放。

当 SSH 必须保持可从互联网访问时，或作为上述措施之外的额外防护层时，请使用本页的规则。

## 阻断重复建立 SSH 连接的源地址 {#block-sources-that-open-repeated-ssh-connections}

这些规则将源地址依次移入三个地址列表，每次新的 SSH 连接对应一个阶段，并在第四次连接时将其加入黑名单：

| 源地址的连接 | 条件 | 结果 |
|---|---|---|
| 第一次 | 无 | 添加到 `connection1`，有效期 5 分钟 |
| 第二次 | 在上一次连接后 5 分钟内 | 添加到 `connection2`，有效期 15 分钟 |
| 第三次 | 在上一次连接后 15 分钟内 | 添加到 `connection3`，有效期 1 小时 |
| 第四次 | 在上一次连接后 1 小时内 | 添加到 `bruteforce_blacklist`，有效期 1 天，连接被丢弃 |

示例假定使用默认配置：面向互联网的接口位于 `WAN` 接口列表中，input 链以规则 `defconf: drop all not coming from LAN` 结尾。规则必须位于该规则之前，否则来自 WAN 的连接将无法到达这些规则；`place-before` 可将每条规则放置在该位置：

```ros
/ip/firewall/filter
add chain=input action=add-src-to-address-list \
    protocol=tcp dst-port=22 connection-state=new \
    in-interface-list=WAN src-address-list=connection3 \
    address-list=bruteforce_blacklist address-list-timeout=1d \
    comment="SSH brute force: blacklist" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=add-src-to-address-list \
    protocol=tcp dst-port=22 connection-state=new \
    in-interface-list=WAN src-address-list=connection2 \
    address-list=connection3 address-list-timeout=1h \
    comment="SSH brute force: third connection" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=add-src-to-address-list \
    protocol=tcp dst-port=22 connection-state=new \
    in-interface-list=WAN src-address-list=connection1 \
    address-list=connection2 address-list-timeout=15m \
    comment="SSH brute force: second connection" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=add-src-to-address-list \
    protocol=tcp dst-port=22 connection-state=new \
    in-interface-list=WAN \
    address-list=connection1 address-list-timeout=5m \
    comment="SSH brute force: first connection" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=accept \
    protocol=tcp dst-port=22 in-interface-list=WAN \
    src-address-list=!bruteforce_blacklist \
    comment="SSH brute force: accept" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
add chain=input action=drop \
    protocol=tcp dst-port=22 in-interface-list=WAN \
    comment="SSH brute force: drop blacklisted" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

规则的工作原理：

- 前四条规则仅将源地址添加到列表；`add-src-to-address-list` 不会阻止数据包，因此数据包继续进入下一条规则。规则采用逆序排列，每次连接都会使源地址前进一个阶段。
- 除非源地址位于黑名单中，否则 `accept` 规则允许该连接通过；最后一条规则则丢弃该连接。如果没有最后一条规则，已列入黑名单的连接将继续沿链向下处理，而在后续不丢弃它的防火墙上，黑名单不会阻止任何连接。
- 这些规则统计新建连接（`connection-state=new`）。已打开的会话保持打开状态，因为默认配置已在链的靠前位置接受已建立的连接。
- `in-interface-list=WAN` 可避免这些规则处理来自 LAN 的连接。
- 如果 SSH 监听其他端口，请修改每条规则中的 `dst-port`。
- 如果命令失败并返回 `no such item`，说明路由器中不存在带 `defconf: drop all not coming from LAN` 注释的规则。在没有默认防火墙的路由器上，请省略 `place-before`，或将规则放在自己的丢弃规则之前。

:::warning
您可能会封锁自身地址。该规则统计连接数，而非登录失败次数：成功登录同样计入计数，成功登录也不会将源地址从列表中移除。当脚本或备份工具再增加一个连接时，一个 SSH 会话、一次使用 `scp` 的文件复制和第二个会话已足以使该地址被封锁一天。将管理路由器的源地址加入豁免，具体方法见下一节。
:::

### 豁免受信任的地址 {#exempt-trusted-addresses}

在计数规则之前，接受来自受信任地址的 SSH 连接。列表名称 `secured` 是[端口敲门](/docs/firewall-and-quality-of-service/user-guides/port-knocking)示例中为正确敲门客户端所用的名称，因此，当其接受规则位于这些规则之前时，该规则已将这些客户端豁免。将固定地址添加到同一列表：

```ros
/ip/firewall/address-list/add list=secured address=198.51.100.7 \
    comment="Office"
/ip/firewall/filter/add chain=input action=accept \
    protocol=tcp dst-port=22 src-address-list=secured \
    comment="SSH brute force: trusted" \
    place-before=[find comment="SSH brute force: blacklist"]
```

### IPv6

这些规则适用于 IPv4。当可通过 IPv6 访问 SSH 时，将相同规则添加到 `/ipv6/firewall/filter`，并置于丢弃来自 LAN 外部的 IPv6 输入的规则之前。

## 检查和解除封锁 {#check-and-unblock}

列出规则正在跟踪的源地址及各条目的剩余时间，并查看有多少数据包命中每个规则：

```ros
/ip/firewall/address-list/print where list~"^connection|^bruteforce"
/ip/firewall/filter/print stats where comment~"SSH brute force"
```

登录失败会记录在日志中，形式为 `login failure for user <name> from <address> via ssh`：

```ros
/log/print where message~"login failure"
```

被封锁的地址将保持封锁状态，持续至其未尝试连接满一天为止：来自黑名单源地址的新连接尝试会续订其条目。要解除某地址的封锁，请从全部四个列表中删除其条目，例如在控制台中操作，或从其他地址操作：

```ros
/ip/firewall/address-list/remove \
    [find list~"^connection|^bruteforce" address=203.0.113.10]
```

## 规则允许的密码猜测次数 {#how-many-guesses-the-rules-allow}

RouterOS SSH 服务器在同一连接上最多接受 9 次密码尝试，之后关闭该连接。使用示例中的超时设置：

- 快速连接的来源可以建立 3 个连接，最多尝试 27 次密码，之后被封禁一整天。
- 在各次连接之间等待超过 5 分钟的来源永远不会进入第一阶段，也永远不会被封禁：每 5 分钟最多尝试 9 次，每天约 2,600 次。

递增的超时时间使这些规则有效。如果 3 个列表都使用 1 分钟超时，来源每分钟可以打开 3 个连接而不被封禁，每分钟最多可猜测 27 次。为进一步减缓有耐心的攻击者，提高 `connection1` 的超时时间：设置为 30 分钟时，限制将降为每 30 分钟 9 次。第一阶段持续时间更长，也更容易封禁自己。

即使遵循这些规则，弱密码最终仍可能被猜出。密钥或长且唯一的密码才是真正的防护手段。

## 相关主题 {#related-topics}

- [DDoS 防护](/docs/firewall-and-quality-of-service/user-guides/ddos-protection) 使用相同的 address-list 技术并结合 `dst-limit`，检测针对路由器后方主机的新建连接泛洪。
- [端口敲门](/docs/firewall-and-quality-of-service/user-guides/port-knocking) 保持 SSH 关闭，直到客户端发送正确的连接尝试序列。
- [连接速率](/docs/firewall-and-quality-of-service/user-guides/connection-rate) 匹配器测量单个连接的吞吐量；它不统计连接数。

所有规则属性请参阅 CLI 参考中的 [`/ip/firewall/filter`](/docs/firewall-and-quality-of-service/firewall/filter) 和 [`/ip/firewall/address-list`](/docs/cli-reference/ip/firewall/address-list)。
