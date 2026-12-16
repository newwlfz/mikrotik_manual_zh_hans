---
title: "SSH brute-force protection"
description: 'Protect an internet-facing SSH service on RouterOS with firewall rules that count new connections per source address and block a source that opens too many in a short time. Covers what to do before exposing SSH, placing the rules in the default firewall, exempting trusted addresses, IPv6, checking and unblocking, and how many password guesses the rules still allow.'
tags:
  - 'ssh'
  - 'bruteforce-prevention'
  - 'security'
  - 'firewall'
source: https://manual.mikrotik.com/docs/7.25/firewall-and-quality-of-service/user-guides/bruteforce-prevention
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T05:03:03.322Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

每个公网 IP 地址都会持续收到自动登录尝试。RouterOS 会延迟对每次登录失败的响应，以减慢猜测速度，但不会阻止源地址。如果路由器上的 SSH 可从互联网访问，bot 就可以无限期地猜测密码。

本页防火墙规则统计来自每个源地址的新 SSH 连接数，并阻止在短时间内打开过多连接的源地址。使用[默认配置](/docs/getting-started/configuration-management/default-configurations)时，防火墙会丢弃 WAN 侧的所有管理访问，因此无需这些规则。

## 先降低暴露风险 {#reduce-the-exposure-first}

速率限制只能减慢攻击者。以下措施可以直接消除风险；在将 SSH 开放至互联网之前，请考虑这些措施：

- Reach the router through a VPN, for example [WireGuard](/docs/virtual-private-networks/wireguard), and keep SSH closed on the WAN side.
- Allow SSH only from the addresses you manage the router from, as described in [Securing your router](/docs/getting-started/securing-your-router#opening-management-access-from-wan-advanced).
- Log in with [SSH keys](/docs/management-tools/ssh#log-in-with-a-public-key) and turn off password logins with `/ip/ssh/set password-authentication=no`. Password guessing then has nothing to find. With the default setting, `yes-if-no-key`, only users without a key can log in with a password.
- Hide the port behind [port knocking](/docs/firewall-and-quality-of-service/user-guides/port-knocking), so that SSH opens only for a client that knows the knock sequence.

Use the rules on this page when SSH must stay reachable from the internet, or as an extra layer on top of these measures.

## Block sources that open repeated SSH connections

The rules move a source address through three address lists, one stage per new SSH connection, and put it on a blacklist at the fourth connection:

| Connection from the source | Condition | Result |
|---|---|---|
| First | None | Added to `connection1` for 5 minutes |
| Second | Within 5 minutes of the previous connection | Added to `connection2` for 15 minutes |
| Third | Within 15 minutes of the previous connection | Added to `connection3` for 1 hour |
| Fourth | Within 1 hour of the previous connection | Added to `bruteforce_blacklist` for 1 day, connection dropped |

The example assumes the default configuration: the internet-facing interfaces are in the `WAN` interface list, and the input chain ends with the rule `defconf: drop all not coming from LAN`. The rules must come before that rule, otherwise connections from the WAN side never reach them; `place-before` puts each rule there:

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

How the rules work:

- The first four rules only add the source to a list; `add-src-to-address-list` does not stop the packet, so it continues to the next rule. The rules are in reverse order, so each connection moves the source one stage further.
- The `accept` rule lets the connection through unless the source is on the blacklist, and the last rule drops it. Without the last rule, a blacklisted connection continues down the chain, and on a firewall that does not drop it later, the blacklist blocks nothing.
- The rules count new connections (`connection-state=new`). A session that is already open stays open, because the default configuration accepts established connections earlier in the chain.
- `in-interface-list=WAN` keeps the rules away from connections from your LAN.
- If SSH listens on a different port, change `dst-port` in every rule.
- If a command fails with `no such item`, the router has no rule with the `defconf: drop all not coming from LAN` comment. On a router without the default firewall, leave out `place-before`, or place the rules before your own drop rule.

:::warning
You can block yourself. The rules count connections, not failed logins: successful logins count too, and a successful login does not remove the source from the lists. An SSH session, a file copy with `scp` and a second session can be enough when a script or backup tool adds one more connection, and that address is then blocked for a day. Exempt the addresses you manage the router from, as described in the next section.
:::

### Exempt trusted addresses

Accept SSH from trusted addresses before the counting rules. The list name `secured` is the one the [port knocking](/docs/firewall-and-quality-of-service/user-guides/port-knocking) example uses for clients that knocked correctly, so its accept rule already exempts those clients when it comes before these rules. Add fixed addresses to the same list:

```ros
/ip/firewall/address-list/add list=secured address=198.51.100.7 \
    comment="Office"
/ip/firewall/filter/add chain=input action=accept \
    protocol=tcp dst-port=22 src-address-list=secured \
    comment="SSH brute force: trusted" \
    place-before=[find comment="SSH brute force: blacklist"]
```

### IPv6

These rules apply to IPv4. When SSH is reachable over IPv6, add the same rules to `/ipv6/firewall/filter`, before the rule that drops IPv6 input from outside the LAN.

## Check and unblock

List the sources the rules are tracking, with the time left for each entry, and see how many packets reached each rule:

```ros
/ip/firewall/address-list/print where list~"^connection|^bruteforce"
/ip/firewall/filter/print stats where comment~"SSH brute force"
```

Failed logins appear in the log as `login failure for user <name> from <address> via ssh`:

```ros
/log/print where message~"login failure"
```

A blocked address stays blocked until it has not tried to connect for a day: new connection attempts from a blacklisted source renew its entry. To unblock an address, remove its entries from all four lists, for example from the console or from another address:

```ros
/ip/firewall/address-list/remove \
    [find list~"^connection|^bruteforce" address=203.0.113.10]
```

## How many guesses the rules allow

The RouterOS SSH server accepts up to nine password attempts on one connection before it closes the connection. With the timeouts of the example:

- A source that connects quickly gets three connections, up to 27 password guesses, before it is blocked for a day.
- A source that waits more than 5 minutes between connections never leaves the first stage and is never blocked: up to 9 guesses every 5 minutes, about 2,600 guesses per day.

The growing timeouts are what makes the rules effective. If all three lists used a 1-minute timeout, a source could open three connections every minute without being blocked, up to 27 guesses per minute. To slow down a patient attacker further, raise the timeout of `connection1`: with 30 minutes, the limit falls to 9 guesses every 30 minutes. A longer first stage also makes it easier to block yourself.

Even with these rules, a weak password can be guessed over time. Keys or long, unique passwords remain the real protection.

## Related topics

- [DDoS protection](/docs/firewall-and-quality-of-service/user-guides/ddos-protection) uses the same address-list technique with `dst-limit` to detect floods of new connections towards hosts behind the router.
- [Port knocking](/docs/firewall-and-quality-of-service/user-guides/port-knocking) keeps SSH closed until a client sends the right sequence of connection attempts.
- The [connection rate](/docs/firewall-and-quality-of-service/user-guides/connection-rate) matcher measures the throughput of a single connection; it does not count connections.

For all rule properties, see [`/ip/firewall/filter`](/docs/cli-reference/ip/firewall/filter) and [`/ip/firewall/address-list`](/docs/cli-reference/ip/firewall/address-list) in the CLI reference.
