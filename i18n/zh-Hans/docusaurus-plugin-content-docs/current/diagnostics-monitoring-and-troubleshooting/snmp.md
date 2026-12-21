---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/snmp"
sidebar_position: 12
title: "SNMP"
description: "启用 SNMP 代理，控制哪些 community 可以读取路由器以及可以更改哪些内容，并接收 trap。涵盖 community 访问模型、SNMPv3 安全、查找 OID、trap，以及通过 SNMP 写入路由器设置（identity、scripts、reboot）。"
tags:
  - 'snmp'
  - 'monitoring'
  - 'security'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/snmp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

简单网络管理协议（SNMP）是一种互联网标准协议，用于监控和管理 IP 网络上的设备。RouterOS 运行一个 SNMP 代理，用于回答有关路由器及其接口的查询。诸如 [The Dude](https://mikrotik.com/product/the-dude)、LibreNMS、Zabbix、Cacti 或 MRTG 等工具会使用这些回答来收集、可视化系统数据并将其绘制成图表。

该代理在启用之前处于禁用状态。使用 `/snmp/set enabled=yes` 启用它；随后路由器会在 UDP 端口 161 上回答 SNMP 查询。默认情况下，单个团体 `public` 可以读取任何内容，因此在将路由器接入不受信任的网络之前，请限制该团体。

![RRDtool graph of the download traffic of a router interface, polled over SNMP](/img/fe8232db58ae1400.webp)

:::tip
启用 SNMP 即可开始监控：路由器会在 UDP 端口 161 上回答，且默认团体 `public` 对所有内容具有读取权限，因此同一网络上的收集器可以立即读取路由器。这也意味着该配置对该网络上的任何人开放，因此在路由器上线之前，请限制或删除 `public`（[限制团体](/docs/diagnostics-monitoring-and-troubleshooting/snmp#restrict-a-community)）。
:::

## Enable SNMP for a collector

启用代理，并为收集器分配一个限制在其网络内的团体。团体名称用作 SNMPv1 和 v2c 的密码，并且在每次轮询路由器时都以明文传输。示例使用文档地址范围 `192.0.2.0/24`；请将其替换为你的收集器网络，并将 `192.0.2.1` 替换为路由器地址。

```ros
/snmp/set enabled=yes contact="NOC" location="Server room"
/snmp/community/add name=monit addresses=192.0.2.0/24 \
    security=none read-access=yes
```

```text
           enabled: yes
           contact: NOC
          location: Server room
  engine-id-suffix:
         engine-id: 80003a8c04cca063f65a2d89956b75a4daa36094f61e08c68fc99350599b77b4
       src-address: ::
       trap-target:
    trap-community: public
      trap-version: 1
   trap-generators: temp-exception
               vrf: main
```

社区打印输出显示采集器可以使用哪些地址以及它能执行哪些操作：

```ros
[admin@MikroTik] /snmp/community> print detail where name=monit or name=public
```

```text
Flags: * - DEFAULT
0  * name="public" addresses=::/0 security=none read-access=yes write-access=no
     denied-oids="" authentication-protocol=MD5 encryption-protocol=DES
 
1    name="monit" addresses=192.0.2.0/24 security=none read-access=yes
     write-access=no denied-oids="" authentication-protocol=MD5
     encryption-protocol=DES
```

从采集器验证路由器是否有响应，例如使用 `snmpwalk`（Linux 和 macOS 上 net-snmp 的一部分；其他操作系统有等效的 SNMP 工具）：

```bash
snmpwalk -v2c -c monit 192.0.2.1 1.3.6.1.4.1.14988.1.1.4.1.0
```

```text
SNMPv2-SMI::enterprises.14988.1.1.4.1.0 = STRING: "QMBK-S7GS"
```

该值是路由器的软件 ID，因路由器而异。

默认的 `public` 社区从任何地址都可读取（`addresses=::/0`）。请将其删除并仅保留你创建的社区，或将其范围缩小到你的管理网络：

```ros
/snmp/community/set [find name=public] addresses=192.0.2.0/24
```

## 限制团体 {#restrict-a-community}

所有属性均涵盖在 [`/snmp` CLI 参考](/docs/diagnostics-monitoring-and-troubleshooting/snmp) 和 [`/snmp/community` CLI 参考](/docs/cli-reference/snmp/community) 中。

每个团体都是一组访问规则：允许哪些源地址（`addresses`）、使用哪种安全级别（`security`），以及只能读取、只能写入还是两者兼有。只有当请求来自 `addresses` 范围内的地址，并且使用的团体具有匹配的规则时，才会得到应答；其他所有请求都**完全不会收到回复**，在采集器看来就像是主机已宕机。当多个采集器共享同一网络时，请使用前缀而不是单个主机，并为 IPv6 采集器配置 IPv6 前缀。

读取访问（`read-access=yes`）允许采集器遍历代理所实现的每个 MIB。写入访问（`write-access=yes`）还额外允许更改系统标识、运行[脚本](/docs/developer-guides/scripting)以及重启路由器；写入团体是一种高权限凭据，应使用难以猜测的名称和范围较窄的 `addresses`。请参阅 [SNMP 写入](/docs/diagnostics-monitoring-and-troubleshooting/snmp#snmp-write) 一节。

`denied-oids` 将特定 OID 或子树列入黑名单，使某个 community 无法读取它们：直接 GET 被列入黑名单的 OID 会返回 "No Such Object"，而 walk 会跳过被阻止的子树，因此轮询不会失败。该设置按 community 生效，因此要在每个可能查询该 OID 的 community 上进行设置。当监控工具在路由器上遍历开销很大或不相关的内容时使用它，例如空表或另一个工具已覆盖的子树。以逗号分隔的列表传入多个 OID：

```ros
/snmp/community/set [find name=monit] \
    denied-oids=1.3.6.1.4.1.14988.1.1.13,1.3.6.1.4.1.14988.1.1.7.1.0
```

### SNMPv3 安全性 {#snmpv3-security}

对于 `security=none` 的 community，community 名称是唯一的保护措施，v1 和 v2c 客户端可以直接使用它。`authorized` 和 `private` 级别使用 SNMPv3，它对客户端进行身份验证（`authorized`），或进行身份验证并加密（`private`）。与级别不匹配的请求会被忽略，因此使用相同名称的 v1/v2c 轮询从这些 community 得不到应答。

| 安全级别 | 含义 | 协议 |
| :-- | :-- | :-- |
| `none` | 无身份验证，无加密（`noAuthNoPriv`） | 仅 community 名称 |
| `authorized` | 需要身份验证（`authNoPriv`） | MD5、SHA1、SHA256、SHA384、SHA512 |
| `private` | 需要身份验证和加密（`authPriv`） | MD5、SHA1、SHA256、SHA384、SHA512，配合 DES、AES 或 AES256 |

密码长度必须至少为 8 个字符。路由器会拒绝更短的密码，并提示 `failure: authentication password minimum length is 8 symbols`。

要添加 `private` 团体，请选择一个认证协议（SHA256 是不错的默认值）、一个加密协议和两个密码：

```ros
/snmp/community/add name=monit-v3 security=private \
    addresses=192.0.2.0/24 authentication-protocol=SHA256 \
    encryption-protocol=AES \
    authentication-password=change-me-a1 \
    encryption-password=change-me-b2
```

用 `/tool/snmp-get` 进行测试，其语法与监控工具使用的语法相同。请在该网络中的路由器上运行（路由器也可以通过自身地址轮询自己）；测试地址必须位于该团体的 `addresses` 中（如果不在，请添加）：

```ros
/tool/snmp-get address=192.0.2.1 oid=1.3.6.1.2.1.1.5.0 version=3 \
    security=private community=monit-v3 authentication-protocol=SHA256 \
    authentication-password=change-me-a1 encryption-protocol=AES \
    encryption-password=change-me-b2
```

```text
OID                            TYPE             VALUE
1.3.6.1.2.1.1.5.0              octet-string     MikroTik
```

## 查找 OID {#find-an-oid}

代理能够应答的每个值都有一个对象标识符（OID）。RouterOS 会直接在控制台中打印页面中每个参数的 OID，因此无需读取 MIB 文件即可构建采集器模板。在任何菜单中运行带有 `oid` 关键字的同一 `print` 命令：

```ros
[admin@MikroTik] /interface> print oid where name=ether1
```

末尾的数字（`.4`）是该接口在此路由器上的索引；在你的路由器上，索引以及由此得到的 OID 会有所不同。开头的点是绝对 OID 的标记；监控工具无论是否包含该点都可以接受。`S` 标志仅将接口标记为网桥从属接口，不影响 OID。

```text
Flags: S - SLAVE
0 S name=.1.3.6.1.2.1.2.2.1.2.4 actual-mtu=.1.3.6.1.2.1.2.2.1.4.4
    mac-address=.1.3.6.1.2.1.2.2.1.6.4 admin-status=.1.3.6.1.2.1.2.2.1.7.4
    oper-status=.1.3.6.1.2.1.2.2.1.8.4 bytes-in=.1.3.6.1.2.1.31.1.1.1.6.4
    packets-in=.1.3.6.1.2.1.31.1.1.1.7.4 discards-in=.1.3.6.1.2.1.2.2.1.13.4
    errors-in=.1.3.6.1.2.1.2.2.1.14.4 bytes-out=.1.3.6.1.2.1.31.1.1.1.10.4
    packets-out=.1.3.6.1.2.1.31.1.1.1.11.4 discards-out=.1.3.6.1.2.1.2.2.1.19.4
    errors-out=.1.3.6.1.2.1.2.2.1.20.4
```

在任何其他菜单中执行相同的命令，都会列出该菜单的 OID。[MIKROTIK-MIB 文件](https://mikrotik.com/download/tools)随每个 RouterOS 版本一同发布，其中定义了 `1.3.6.1.4.1.14988` 之下 RouterOS 专用的 OID。大多数监控工具所期望的标准 MIB（MIB-2、IF-MIB、HOST-RESOURCES-MIB、IP-MIB、IP-FORWARD-MIB、IPv6-MIB、BRIDGE-MIB）由其 IETF 文档定义，代理会与 MIKROTIK-MIB 一同响应；确切列表见[技术细节](/docs/diagnostics-monitoring-and-troubleshooting/snmp#technical-details)。

## 接收 trap {#receive-traps}

SNMP trap 使路由器能够将事件推送到收集器，而无需等待轮询。收集器监听 UDP 端口 162；路由器通过可到达目标的接口将 trap 发送到该端口。

```ros
/snmp/set trap-target=192.0.2.50,192.0.2.51 \
    trap-community=monit \
    trap-version=2 \
    trap-generators=interfaces
```

- `trap-target` - 接收 trap 的采集器的 IP 地址。
- `trap-community` - 用于 trap 的 community。它必须存在于 `/snmp/community` 下；其安全级别决定 trap 的保护方式（`none` 时为明文，`authorized` 或 `private` 时为认证或加密）。community 的 `addresses` 限制谁可以查询 SNMP 代理，不影响 trap 的发送目的地，因此采集器不必出现在该列表中。
- `trap-version` - trap 的协议版本：`1`、`2` 或 `3`。
- `trap-generators` - 生成 trap 的事件。`interfaces` 在接口状态变化时发送 `linkDown`/`linkUp`，`start-trap` 在 SNMP 服务启动时发送 trap，`temp-exception` 在 CPU 温度达到 [`/system/health`](/docs/diagnostics-monitoring-and-troubleshooting/health) 中的值时发送 trap。默认情况下 `trap-generators` 为 `temp-exception`，因此只要设置了 `trap-target`，温度 trap 就会启用。

使用 `trap-interfaces` 将 `interfaces` 缩小到需要关注其状态变化的接口：仅对列出的接口生成 trap，其他接口保持静默。`interfaces` 通知是标准的 `linkDown`/`linkUp` trap，并携带受影响接口的索引，因此采集器可以得知哪个端口断开。

```ros
/snmp/set trap-interfaces=ether1,ether2
```

要在不改动运行中接口的情况下检查采集器和 trap 发送路径，可使用 `send-trap` 手动发送一个 trap：

```ros
/snmp/send-trap oid=1.3.6.1.2.1.1.5.0 type=string value="test trap"
```

采集器会收到来自路由器的数据包，其中包含 community，负载中包含 MikroTik trap OID `1.3.6.1.4.1.14988.1.1.9.0.1`，后跟所传递的 OID 和值（`trap-version=1` 时，该数据包是经典的 v1 enterprise trap，不带该封装）。在采集器上使用抓包工具确认，例如用 Wireshark 过滤 `udp port 162`。

## SNMP 写入 {#snmp-write}

写访问权限允许管理系统更改路由器，而不仅仅是读取它。这要求团体设置 `write-access=yes`，并且仅对一组固定的 OID 生效：系统身份、脚本执行条目和重启控制，如本节所述。

将写团体限制到监控网络，并为其指定难以猜测的名称，因为该名称就是密码。本节中的命令假定存在一个名为 `monit-admin` 的此类团体。

```ros
/snmp/community/add name=monit-admin addresses=192.0.2.0/24 \
    security=none read-access=yes write-access=yes
```

:::danger
拥有写访问权限的团体使任何知道其名称的人都能更改路由器身份、运行脚本并重启路由器。请勿在同时可从不受信任网络读取的团体上启用写访问权限，并尽可能对写团体使用 SNMPv3。
:::

### 更改身份 {#change-the-identity}

通过写入 `sysName.0`（`1.3.6.1.2.1.1.5.0`）来经 SNMP 设置路由器标识，例如在 Linux 或 macOS 上使用 `snmpset`：

```bash
snmpset -v 1 -c monit-admin 192.0.2.1 1.3.6.1.2.1.1.5.0 s Branch-GW
```

```text
SNMPv2-MIB::sysName.0 = STRING: Branch-GW
```

在示例中，`-v 1` 选择协议版本，`-c monit-admin` 指定团体名，`s` 表示该值为字符串（`snmpset` 的参数类型不是 OID 类型；这些 OID 接受字符串值）。

没有写访问权限的 `public` 团体以 `readOnly` 拒绝同一请求。具有写访问权限的团体还可以更改其他设置并重启路由器，因此需要前述的限制条件。从控制台和 WinBox 执行相同操作的方法请参阅 [Identity](/docs/system-information-and-utilities/identity)。

### 运行脚本 {#run-a-script}

采集器可以在路由器上运行脚本，这种方式让监控系统无需登录即可执行维护或报告步骤。脚本必须已存在于 [system scripts](/docs/developer-guides/scripting) 中：

```ros
/system/script/add name=status-report owner=admin \
    policy=read,write,test source=":put \"status ok\""
```

运行脚本需要使用具有写权限的团体（如 `monit-admin`），因为脚本可以更改路由器。脚本通过对 `1.3.6.1.4.1.14988.1.1.18.1.1.2.<N>` 执行 SNMP GET 来启动，其中 `<N>` 是脚本的内部 ID，而非其在 `/system/script/print` 中的位置，且添加或删除其他脚本时该 ID 不会改变。GET 返回脚本打印的任何内容：

```bash
snmpget -v2c -c monit-admin 192.0.2.1 1.3.6.1.4.1.14988.1.1.18.1.1.2.1
```

```text
SNMPv2-SMI::enterprises.14988.1.1.18.1.1.2.1 = STRING: "status ok"
```

脚本及其 ID 的列表可通过 SNMP 表 `1.3.6.1.4.1.14988.1.1.8` 获取，因此采集器可以通过 walk 发现 ID，而不必固定该数字。在下面的示例中，脚本 `status-report` 的 ID 为 1。

```bash
snmpwalk -v2c -c monit-admin 192.0.2.1 1.3.6.1.4.1.14988.1.1.8
```

```text
iso.3.6.1.4.1.14988.1.1.8.1.1.2.1 = STRING: "status-report"
iso.3.6.1.4.1.14988.1.1.8.1.1.3.1 = INTEGER: 0
```

同一脚本也可以通过向 `1.3.6.1.4.1.14988.1.1.8.1.1.3.<N>` 执行 SET 来启动。写入的值无关紧要——`0` 与其他任何值的效果完全相同：

```bash
snmpset -v2c -c monit-admin 192.0.2.1 1.3.6.1.4.1.14988.1.1.8.1.1.3.1 s 1
```

SNMP 仅使用一组有限的策略运行脚本：`ftp`、`reboot`、`read`、`write`、`test` 和 `romon`。需要其他策略（例如 `password`、`sniff` 或 `sensitive`）的脚本会被拒绝执行，并且 GET 返回 `error: not enough permissions`。通过 SNMP 运行的脚本只能使用上述策略。

### 重启路由器 {#reboot-the-router}

向 reboot OID `1.3.6.1.4.1.14988.1.1.7.1.0` 写入值 `1` 可重启路由器：

```bash
snmpset -v 1 -c monit-admin 192.0.2.1 1.3.6.1.4.1.14988.1.1.7.1.0 s 1
```

在路由器启动期间，这会断开所有客户端，包括发送请求的管理系统。

:::note
默认的 `public` 团体没有写入权限，因此保留默认配置的路由器无法通过 SNMP 更改或重启。

要查看哪些路由器菜单会通过管理通道暴露类似密码的值，请参阅[包含敏感参数的菜单列表](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)。
:::

## 检查与故障排除 {#check-and-troubleshoot}

- 查看代理记录的日志：添加 `snmp` 主题（`/system/logging/add topics=snmp`）。`snmp,debug` 级别还会记录请求和响应；在繁忙的路由器上，日志会变得非常冗长。
- 采集器超时：除后续的代理检查外，请确保没有 [防火墙](/docs/firewall-and-quality-of-service/firewall) 规则或其他过滤器丢弃来自采集器的 UDP 161（以及用于 trap 的 UDP 162）。
- 所有设置均正确但采集器仍超时：检查代理是否已启用、请求是否来自团体名 `addresses` 范围内的地址，以及团体名拼写是否完全正确。未满足上述任一条件的请求不会得到任何响应，看起来就像主机已宕机。
- v1/v2c 采集器无法读取 `security=authorized` 或 `private` 的团体名：这些级别要求使用 SNMPv3。请为 v1/v2c 采集器创建 `security=none` 的团体名，并将其限制为采集器的地址。
- 设置 `src-address` 后轮询中断：此后路由器仅响应发往该地址的请求（且对于 IPv4 值，不响应 IPv6 请求），因此查询其他地址的采集器会超时。请清除 `src-address`，或将其设置为采集器所轮询的地址。
- 当某个服务繁忙或某个 OID 的响应开销较大时（例如在大型路由器上遍历整个路由表），路由器执行 walk 会很慢，并记录 `snmp,warning` 条目，例如 `timeout while waiting for program` 或 `SNMP did not get OID data within expected time, ignoring OID`。代理会记录该 OID，暂时跳过它，并照常响应后续请求。请从采集器中排除此类 OID，或按团体名一节所述使用 `denied-oids` 将其列入黑名单，而不要持续轮询它们。

## 技术细节 {#technical-details}

### SNMP engine ID

代理使用 engine ID 向 SNMPv3 客户端标识自身，`/snmp/print` 将其显示为 `engine-id`。可配置的 `engine-id-suffix` 只是该值的尾部：路由器会把后缀以 ASCII 十六进制形式写入 engine ID，因此 `engine-id-suffix=1234` 会生成 engine ID `80003a8c0431323334`。将后缀留空即可使用自动生成的 engine ID，它在每台路由器上各不相同，并且重启后保持不变；大多数 SNMPv3 采集器都能发现它，因此很少需要固定后缀。

### 应答源地址与 `src-address` {#reply-source-and-src-address}

默认情况下，代理使用接收请求的接口地址进行应答，因此应答的源地址与采集器发送请求时所指向的地址相同。设置 `src-address` 会强制代理使用该地址：此后它只应答发往所设置值的请求，并且当该值为 IPv4 时不再通过 IPv6 应答。仅当轮询通过采集器上无法更改的地址到达路由器时，才设置该项，并将采集器指向同一地址。

### SNMP 写入 OID {#snmp-write-oids}

写访问涵盖一组固定的 OID：系统标识（`1.3.6.1.2.1.1.5.0`）、`1.3.6.1.4.1.14988.1.1.8` 和 `1.3.6.1.4.1.14988.1.1.18` 下的脚本执行条目，以及重启控制（`1.3.6.1.4.1.14988.1.1.7.1.0`）。其他 MIB 对象均为只读。

### 代理实现的 MIB {#mibs-the-agent-implements}

代理响应标准 MIB-2 组（system、interfaces、IP、IP forwarding、IPv6、ICMP、TCP、UDP）以及 [HOST-RESOURCES-MIB](https://datatracker.ietf.org/doc/html/rfc2790)、[IF-MIB](https://datatracker.ietf.org/doc/html/rfc2863)、[IP-MIB](https://datatracker.ietf.org/doc/html/rfc4293)、[IP-FORWARD-MIB](https://datatracker.ietf.org/doc/html/rfc4292)、[IPV6-MIB](https://datatracker.ietf.org/doc/html/rfc4293)、[BRIDGE-MIB](https://datatracker.ietf.org/doc/html/rfc4188)，还包括 [UPS-MIB](https://datatracker.ietf.org/doc/html/rfc1628) 和 [Web Proxy](/docs/network-management/proxy/web-proxy) 使用的 SQUID-MIB。专有的 [MIKROTIK-MIB](https://mikrotik.com/download/tools) 包含不属于任何标准 MIB 的 RouterOS 值，例如软件 ID、健康状态值和脚本表。

LLDP-MIB 远程表（`lldpRemTable`）包含与 [`/ip/neighbor/lldp`](/docs/cli-reference/ip/neighbor/lldp) 相同的由 LLDP 发现的邻居。仅通过 CDP 或 MNDP 发现的邻居不包含在内。

#### BRIDGE-MIB

代理实现以下组：

- `dot1dBase` —— 网桥地址、端口数量和类型，以及将每个网桥端口号映射到接口索引的基础端口表。
- `dot1dStp` —— 完整的标量组：协议规范、优先级、指定根、根成本和根端口、拓扑变更计数器以及自上次拓扑变更以来的时间、定时器，以及网桥定时器。
- `dot1dStpPortTable` —— 每个网桥端口一行，包含其优先级、状态、路径成本、指定根、网桥和端口，以及转发转换次数。
- `dot1dTp` —— 老化时间和转发数据库表。
- Q-BRIDGE-MIB —— 转发数据库和端口 VLAN 表。

`dot1dStatic` 和 `dot1dTpPortTable` 未实现。

当存在多个网桥时，BRIDGE-MIB 只报告一个网桥接口，且标量和端口表描述的是同一个网桥。

以下对象报告的值与 [`/interface/bridge/monitor`](/docs/diagnostics-monitoring-and-troubleshooting/docs/cli-reference/interface/bridge/monitor) 相同：

- `dot1dStpMaxAge`、`dot1dStpHelloTime` 和 `dot1dStpForwardDelay` — 当前使用的 `max-age`、`hello-time` 和 `forward-delay` 计时器；如果本网桥是根网桥，则这些计时器为本地配置的值，否则为从根网桥学习到的值。
- `dot1dStpTopChanges` — `topology-changes` 计数器。
- `dot1dStpTimeSinceTopologyChange` — `last-topology-change` 的时长。

计时器以百分之一秒为单位报告，因此默认的 `max-message-age=20s` 显示为 `2000`。正在使用的计时器与可设置的 `dot1dStpBridgeMaxAge`、`dot1dStpBridgeHelloTime` 和 `dot1dStpBridgeForwardDelay` 对象不同，后者反映本地配置。

`/snmp` 和 `/snmp/community` 的所有参数以及 `/snmp/send-trap` 命令的说明，请参阅 [SNMP CLI reference](/docs/diagnostics-monitoring-and-troubleshooting/snmp)。
