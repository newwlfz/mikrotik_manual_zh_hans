---
title: "代理"
description: "MikroTik RouterOS 的代理功能可实现 HTTP 和 FTP 缓存、透明代理、通过源/目标列表进行访问控制、URL 过滤和日志记录。它支持直接连接、父代理以及出于安全目的的内容扫描，并提供配置示例，包括常规代理和透明代理设置。"
tags:
  - 'proxy'
  - 'firewall'
  - 'caching'
source: https://manual.mikrotik.com/docs/7.24/network-management/proxy
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "代理"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

本节介绍代理功能。可用于配置反向代理行为以及相关的 RouterOS 代理服务。

<DocCardList />

MikroTik RouterOS 对 HTTP 和 HTTP 代理（用于 FTP 和 HTTP 协议）请求执行代理。代理服务器通过存储所请求的 Internet 对象来执行 Internet 对象缓存功能，即，将通过 HTTP 和 FTP 协议可获取的数据存储在更靠近接收方的系统上，从而以本地网络速度从代理缓存向客户端交付其请求的文件副本，加快客户端浏览速度。MikroTik RouterOS 实现以下代理服务器功能：

- 常规 HTTP 代理：客户端（自身）指定代理服务器为其提供什么服务。
- 透明代理：客户端不知道已启用代理，并且无需对客户端的 Web 浏览器进行任何额外配置。
- 基于源、目标、URL 和请求方法的访问列表（HTTP 防火墙）。
- 缓存访问列表，用于指定缓存哪些对象以及不缓存哪些对象。
- 直接访问列表：用于指定哪些资源应直接访问，哪些应通过另一台代理服务器访问。
- 日志功能：允许获取并存储有关代理运行的信息。
- 父代理支持：允许指定另一台代理服务器，*（如果它们没有所请求的对象，则向父代理或原始服务器请求）。*

代理服务器通常位于用户与 Internet 上的目标服务器（也称为源服务器）之间的各个位置。

![](/img/0a86ba2a141c09fa.webp)

*Web Proxy（缓存）* 会监视来自客户端的请求，并自行保存响应的副本。这样，当对同一 URL 再次出现请求时，它可以直接使用已有的响应，而无需再次向源服务器请求。如果代理尚未请求过某个文件，它会从原始服务器下载该文件。

代理服务器可能有许多用途：

- 提高资源的访问速度（客户端获取对象所需的时间更短）。
- 充当 HTTP 防火墙（拒绝访问不良网页）。

支持过滤 Web 内容（按特定参数，如源地址、目标地址、端口、URL、HTTP 请求方法），并扫描出站内容，例如用于数据泄露防护。

:::warning
即使不启用缓存，运行 Web Proxy 也可能很有用：当你只想将它用作类似 HTTP 和 FTP 防火墙的用途（例如，拒绝访问不需要的网页，或拒绝特定类型的文件，如 .mp3 文件），或者透明地将请求重定向到外部代理（可能是具有缓存功能的代理）时。
:::

## 配置示例 {#configuration-examples}

**子菜单：** `/ip/proxy`

在 MikroTik RouterOS 中，代理配置在 *`/ip/proxy`* 菜单中完成。下面介绍如何在 8080 端口启用代理，并将 192.168.88.254 设置为代理源地址：

```ros
[admin@MikroTik] > /ip/proxy/set enabled=yes port=8080 src-address=192.168.88.254
[admin@MikroTik] > /ip/proxy/print 
                 enabled: yes
             src-address: 192.168.88.254
                    port: 8080
               anonymous: no
            parent-proxy: ::
       parent-proxy-port: 0
     cache-administrator: webmaster
          max-cache-size: unlimited
   max-cache-object-size: 2048KiB
           cache-on-disk: no
  max-client-connections: 600
  max-server-connections: 600
          max-fresh-time: 3d
   serialize-connections: no
       always-from-cache: no
          cache-hit-dscp: 4
              cache-path: web-proxy
```

:::tip
设置常规代理服务时，请确保该服务仅服务于您的客户端，并通过创建防火墙（仅允许您的客户端使用代理）来防止未经授权的访问；否则，它可能被用作开放代理。
:::

### 透明代理配置示例 {#transparent-proxy-configuration-example}

RouterOS 还可以充当透明缓存服务器，而无需在客户的 Web 浏览器中做任何配置。透明代理不会修改请求的 URL 或响应内容。RouterOS 会接管所有 HTTP 请求，并将其重定向到本地代理服务。这一过程对用户完全透明（用户可能根本不知道在自己与原始服务器之间还存在一台代理服务器），对他们而言唯一的差别就是浏览速度的提升。

要启用透明模式，必须在 destination NAT 中添加防火墙规则，指定哪些连接（到哪些端口）应被透明地重定向到代理。请参考上文的代理设置，将用户（192.168.1.0/24）重定向到代理服务器：

```ros
[admin@MikroTik] /ip/firewall/nat> add chain=dstnat protocol=tcp src-address=192.168.1.0/24 dst-port=80 action=redirect to-ports=8080
[admin@MikroTik] /ip/firewall/nat> print
Flags: X - disabled, I - invalid, D - dynamic
 0   chain=dstnat protocol=tcp src-address=192.168.1.0/24 dst-port=80 action=redirect to-ports=8080
```

 Web 代理可以同时用作透明代理和普通 Web 代理。在透明模式下，也可以将其作为标准 Web 代理使用。但在这种情况下，代理用户可能无法访问那些通过透明方式访问的网页。

### 基于代理的防火墙 – 访问列表 {#proxy-based-firewall--access-list}

访问列表的实现方式与 MikroTik 防火墙规则相同，都是自上而下依次处理。第一条匹配的规则决定如何处理该连接。连接可根据源地址、目标地址、目标端口、所请求 URL（统一资源定位符）的子字符串或请求方法进行匹配。如果未指定上述任何参数，则每条连接都会匹配该规则。

如果连接被某条规则匹配，则该规则的 action 属性决定该连接是被允许还是被拒绝（deny）。如果连接不匹配任何规则，则会被允许。

在本示例中，假设已配置了透明代理服务器。它将屏蔽网站 [http://www.facebook.com](http://www.facebook.com/)。始终可以通过指定 src-address 来为不同网络屏蔽同一网站：

```ros
/ip/proxy/access/add src-address=192.168.1.0/24 dst-host=www.facebook.com action=deny
```

192.168.1.0/24 网络的用户将无法访问网站 [www.facebook.com](http://www.facebook.com/)。

还可以阻止 URL 中包含特定词语的网站：

```ros
/ip/proxy/access/add dst-host=:mail action=deny
```

此语句将阻止所有 URL 中包含“mail”一词的网站，例如 [www.mail.com](http://www.mail.com/)、[www.hotmail.com](http://www.hotmail.com/)、[mail.yahoo.com](http://mail.yahoo.com) 等。

***还可以阻止下载特定类型的文件，例如 .flv、.avi、.mp4、.mp3、.exe、.dat 等。***

```ros
 /ip/proxy/access
 add path=*.flv action=deny
 add path=*.avi action=deny
 add path=*.mp4 action=deny
 add path=*.mp3 action=deny
 add path=*.zip action=deny
 add path=*.rar action=deny
```

此外还提供不同的通配符，用于创建特定条件，并通过代理访问列表进行匹配。通配符属性（dst-host 和 path）匹配完整字符串（即，如果设置为“example”，则不会匹配“[example.com](http://example.com)”）。可用的通配符有 '\*'（匹配任意数量的任意字符）和 '?'（匹配任意单个字符）。

此处也接受正则表达式，但若要将属性视为正则表达式，则该属性应以冒号（':'）开头。

为表示给定模式之前不允许出现任何符号，在模式开头使用 ^ 符号。

为表示给定模式之后不允许出现任何符号，在模式末尾使用 $ 符号。

## Enabling RAM or Store-based caching

本示例假设您已配置好代理且代理可正常工作，只需启用缓存。如需详细的命令/参数说明，请参阅参考部分，该部分位于示例部分正下方。

- 基于 RAM 的缓存：
  - 如果设备有相当数量的 RAM 可用于缓存，则效果良好。在 RAM 为 256MB 或更少的设备上启用此功能不会给网络带来任何好处。
  - 缓存写入/读取速度远快于存储在 USB 或 SATA 连接介质上的缓存。

- 基于存储的缓存：
  - 由于介质容量差异，可提供更大的代理缓存。

### **RAM 代理缓存：** {#ram-proxy-cache}

## 重要命令 {#important-commands}

- max-cache-size=
- max-cache-object-size=
- cache-on-disk=

```ros
[admin@MikroTik] /ip/proxy> set max-cache-size=unlimited max-cache-object-size=50000KiB cache-on-disk=no 
...
[admin@MikroTik] /ip/proxy> print 
                 enabled: yes
             src-address: ::
                    port: 8080
               anonymous: no
            parent-proxy: 0.0.0.0
       parent-proxy-port: 0
     cache-administrator: webmaster
          max-cache-size: unlimited  <-------
   max-cache-object-size: 50000KiB  <-------
           cache-on-disk: no  <-------
  max-client-connections: 600
  max-server-connections: 600
          max-fresh-time: 3d
   serialize-connections: no 
       always-from-cache: no
          cache-hit-dscp: 4
              cache-path: proxy-cache
```

### **存储代理缓存：** {#store-proxy-cache}

重要命令：

- max-cache-size=
- max-cache-object-size=
- cache-on-disk=
- cache-path=

```ros
[admin@MikroTik] > /ip/proxy set cache-on-disk=yes cache-path=/usb1/proxy/cache

[admin@MikroTik] > /ip/proxy print                                                
                 enabled: yes
             src-address: ::
                    port: 8080
               anonymous: no
            parent-proxy: 0.0.0.0
       parent-proxy-port: 0
     cache-administrator: webmaster
          max-cache-size: unlimited  <-------
   max-cache-object-size: 50000KiB  <-------
           cache-on-disk: yes  <-------
  max-client-connections: 600
  max-server-connections: 600
          max-fresh-time: 3d
   serialize-connections: no
       always-from-cache: no
          cache-hit-dscp: 4
              cache-path: usb1/proxy/cache  <-------

[admin@MikroTik] > /file/print                                                    
 # NAME                                                           TYPE              
 0 skins                                                          directory        
 5 usb1/proxy                                                     directory           
 6 usb1/proxy/cache                                               web-proxy store   <-------      
 7 usb1/lost+found                                                directory  
```

### 检查缓存是否生效 {#check-if-a-cache-is-working}

```ros
[admin@MikroTik] > /ip/proxy/monitor 
                 status: running
                 uptime: 2w20h28m25s
     client-connections: 15
     server-connections: 7
               requests: 79772
                   hits: 30513
             cache-used: 481KiB
         total-ram-used: 1207KiB
  received-from-servers: 4042536KiB
        sent-to-clients: 4399757KiB
   hits-sent-to-clients: 176934KiB
```

## Reference

各菜单下所有可用参数和命令的列表。

#### 常规 {#general}

**子菜单：** `/ip/proxy`

| 属性 | 说明 |
| :-- | :-- |
| **always-from-cache** (*yes \| no*; Default: **no**) | 如果内容被视为新鲜，则忽略客户端刷新请求 |
| **anonymous** (*yes \| no*; Default: **no**) | 如果未设置，客户端 IP 地址将传入 X-Forwarded-For 头（在远程服务器中可通过 HTTP\_X\_FORWARDED\_FOR 环境变量访问） |
| **cache-administrator** (*string*; Default: **webmaster**) | 显示在代理错误页面上的管理员电子邮件地址 |
| **cache-hit-dscp** (*integer: 0..63*; Default: **4**) | 使用提供的 DSCP 值自动标记缓存命中 |
| **cache-on-disk** (*yes \| no*; Default: **no**) | 是否将缓存存储在磁盘上 |
| **cache-path** (*string*; Default: **web-proxy**) | 当启用 cache-on-disk 时，缓存存储的路径。 |
| **max-cache-object-size** (*integer: 0..4294967295[KiB]*; Default: **2048KiB**) | 指定最大缓存对象大小，单位为千字节 |
| **max-cache-size** (*none \| unlimited \| integer: 0..4294967295[KiB]*; Default: **unlimited**) | 指定最大缓存大小，单位为千字节 |
| **max-client-connections** (*integer: Dynamic*; Default: **600**) | 从客户端接受的最大连接数（任何更多连接都将被拒绝） |
| **max-fresh-time** (*time*; Default: **3d**) | 缓存对象的最长存储时间。对象的有效期通常由对象自身决定，但如果设置得过高，可以用此最大值覆盖 |
| **max-server-connections** (*integer: Dynamic*; Default: **600**) | 与服务器建立的最大连接数（来自客户端的任何更多连接都将被挂起，直到某些服务器连接终止） |
| **parent-proxy** (*Ip4 \| ip6*; Default: **0.0.0.0**) | 将所有请求重定向到的另一个 HTTP 代理的 IP 地址。如果设置为 **0.0.0.0**，则不使用父代理。 |
| **parent-proxy-port** (*integer: 0..65535*; Default: **0**) | 父代理监听的端口。 |
| **port** (*integer: 0..65535*; Default: **8080**) | 代理服务器将监听的 TCP 端口。所有要将该服务器用作 HTTP 代理的客户端都必须指定此端口。在 IP 防火墙中使用 destination NAT 功能将 HTTP 请求重定向到此端口，即可实现透明（客户端零配置）代理设置 |
| **serialize-connections** (*yes \| no*; Default: **no**) | 在可能的情况下（即服务器支持持久 HTTP 连接），不要为多个客户端连接建立多个到服务器的连接。客户端将按 FIFO 原则接受服务；当对前一个客户端的响应传输完成后，再处理下一个客户端。如果客户端空闲时间过长（默认最长 5 秒），它将放弃等待并打开另一个到服务器的连接 |
| **src-address** (*Ip4 \| Ip6*; Default: **0.0.0.0**) | 代理在连接父代理或网站时将使用指定的地址。如果设置为 **0.0.0.0**，则将从路由表中获取相应的 IP 地址。 |

#### 访问列表 {#access-list}

**子菜单：** `/ip/proxy/access`

访问列表的配置方式与普通防火墙规则相同。规则从上到下处理。第一条匹配的规则决定如何处理该连接。共有 6 个分类器用于指定匹配条件。如果未指定任何分类器，则该条规则将匹配所有连接。

如果连接与某条规则匹配，则该规则的 action 属性指定是否允许该连接。如果某个连接不匹配任何规则，则允许该连接。

| 属性 | 说明 |
| :-- | :-- |
| **action** (*allow \| deny*; 默认：**allow**) | 指定是放行还是拒绝匹配的数据包 |
| **dst-address** (*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*; 默认：) | 目标服务器的目的地址。 |
| **dst-host** (*string*; 默认：) | 用于连接目标服务器的 IP 地址或 DNS 名称（即用户在浏览器中指定特定网页的端口和路径之前输入的字符串） |
| **dst-port** (*integer[-integer[,integer[,...]]]: 0..65535*; 默认：) | 数据包的目的端口列表或范围 |
| **local-port** (*integer: 0..65535*; 默认：) | 指定接收该数据包的 Web Proxy 端口。该值应与 Web Proxy 监听的某个端口匹配。 |
| **method** (*any \| connect \| delete \| get \| head \| options \| post \| put \| trace*; 默认：) | 请求中使用的 HTTP 方法（请参阅本文档末尾的“HTTP 方法”部分） |
| **path** (*string*; 默认：) | 目标服务器中所请求页面的名称（即特定网页或文档的名称，不含其所在服务器的名称） |
| **redirect-to** (*string*; 默认：) | 如果此规则拒绝访问，则用户将被重定向到此处指定的 URL |
| **src-address** (*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*; 默认：) | 连接发起方的源地址。 |

只读属性：

| 属性 | 描述 |
| :-- | :-- |
| **hits** (*integer*) | 被此规则匹配的请求数量 |

通配符属性（dst-host 和 dst-path）匹配完整字符串（即，如果设置为“example”，则不会匹配“[example.com](http://example.com)”）。可用通配符为“\*”（匹配任意数量的任意字符）和“?”（匹配任意单个字符）。此处也接受正则表达式，但如果该属性应按正则表达式处理，则应以冒号（“:”）开头。

使用正则表达式的小提示：

- 在控制台中，使用 \\ 符号序列输入 \ 字符；
- \. 模式仅表示点号（在正则表达式中，模式中的单个点号表示任意符号）；
- 要表示给定模式之前不允许任何符号，请在模式开头使用 ^ 符号。
- 要指定给定模式之后不允许任何符号，请在模式末尾使用 $ 符号。
- 要输入 [ 或 ] 符号，应使用反斜杠对其进行转义："\["};

强烈建议拒绝除路由器后方地址之外的所有 IP 地址，因为代理仍可能被用于访问仅供内部使用（内网）的 Web 服务器。另请参阅防火墙手册中的示例，了解如何保护路由器。

#### 直接访问 {#direct-access}

**子菜单：** `/ip/proxy/direct`

如果指定了 **parent-proxy** 属性，则可以告知代理服务器：是尝试将请求传递给父代理，还是通过直接连接到所请求的服务器来解析该请求。除 action 参数外，直接访问列表的管理方式与上一章所述的代理访问列表完全相同。与访问列表不同，直接代理访问列表的默认 action 为 deny。当未指定任何规则，或某个特定请求不匹配任何规则时，该默认 action 即会生效。

| 属性 | 说明 |
| :-- | :-- |
| **action**（*allow \| deny*；默认：**allow**） | 指定对匹配的数据包执行的操作：<ul class="bullets"><li>allow - 始终直接解析匹配的请求，绕过父代理</li><li>deny - 通过父代理解析匹配的请求。若未指定父代理，则效果与 <strong>allow</strong> 相同。</li></ul> |
| **dst-address**（*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*；默认：） | 目标服务器的目的地址。 |
| **dst-host**（*string*；默认：） | 用于连接目标服务器的 IP 地址或 DNS 名称（即用户在浏览器中指定端口和特定网页路径之前输入的字符串） |
| **dst-port**（*integer[-integer[,integer[,...]]]: 0..65535*；默认：） | 连接目标服务器所用的端口列表或端口范围。 |
| **local-port**（*integer: 0..65535*；默认：） | 指定接收该数据包的 Web Proxy 端口。该值应与 Web Proxy 正在监听的端口之一匹配。 |
| **method**（*any \| connect \| delete \| get \| head \| options \| post \| put \| trace*；默认：） | 请求中使用的 HTTP 方法（请参阅本文档末尾的 [HTTP 方法](#http-methods) 一节） |
| **path**（*string*；默认：） | 目标服务器中所请求页面的名称（即特定网页或文档的名称，不包含其所在服务器的名称） |
| **src-address**（*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*；默认：） | 连接发起方的源地址。 |

只读属性：

| 属性 | 描述 |
| :-- | :-- |
| **hits** (*integer*) | 被此规则匹配的请求数量 |

#### 缓存管理 {#cache-management}

**子菜单：** `/ip/proxy/cache`

缓存访问列表用于指定哪些请求（域名、服务器、页面）需要由 Web Proxy 在本地缓存，哪些不需要。此列表的实现方式与 Web Proxy 访问列表完全相同。默认操作是缓存对象（如果未找到匹配的规则）。

| 属性 | 说明 |
| :-- | :-- |
| **action**（*allow \| deny*；默认：**allow**） | 指定对匹配的数据包执行的操作：<ul class="bullets"><li>allow - 缓存来自匹配请求的对象</li><li>deny - 不缓存来自匹配请求的对象</li></ul> |
| **dst-address**（*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*；默认：） | 目标服务器的目的地址 |
| **dst-host**（*string*；默认：） | 用于连接目标服务器的 IP 地址或 DNS 名称（即用户在浏览器中输入的、位于指定端口和具体网页路径之前的那段字符串） |
| **dst-port**（*integer[-integer[,integer[,...]]]: 0..65535*；默认：） | 数据包目的端口的列表或范围。 |
| **local-port**（*integer: 0..65535*；默认：） | 指定接收该数据包的 Web Proxy 端口。该值应与 Web Proxy 正在监听的端口之一保持一致。 |
| **method**（*any \| connect \| delete \| get \| head \| options \| post \| put \| trace*；默认：） | 请求中使用的 HTTP 方法（请参阅本文档末尾的 HTTP Methods 部分） |
| **path**（*string*；默认：） | 目标服务器内所请求页面的名称（即特定网页或文档的名称，不含其所在服务器的名称） |
| **src-address**（*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*；默认：） | 发起连接一方的源地址 |

只读属性：

| 属性 | 描述 |
| :-- | :-- |
| **hits** (*integer*) | 被此规则匹配的请求数量 |

#### Connections

**子菜单：** `/ip/proxy/connections`

此菜单列出了代理当前正在处理的连接。

只读属性：

| 属性 | 说明 |
| :-- | :-- |
| **client** () |  |
| **dst-address** (*Ip4 \| Ip6*) | 连接的 IPv4/Ipv6 目标地址 |
| **protocol** (*string*) | 协议名称 |
| **rx-bytes** (*integer*) | 客户端接收的字节数 |
| **server** () |  |
| **src-address** (*Ip4 \| Ip6*) | 连接发起方的 Ipv4/ipv6 地址 |
| **state** (*closing \| connecting \| converting \| hotspot \| idle \| resolving \| rx-header \| tx-body \| tx-eof \| tx-header \| waiting*) | 连接状态：<ul class="bullets"><li>closing - 数据传输已结束，连接正在完成收尾</li><li>connecting - 正在建立连接</li><li>converting - 正在替换响应或请求数据包中的头部和尾部字段</li><li>hotspot - 检查热点认证是否允许继续（用于热点代理）</li><li>idle - 保持空闲</li><li>resolving - 正在解析服务器的 DNS 名称</li><li>rx-header - 正在接收 HTTP 头部</li><li>tx-body - 正在向客户端传输 HTTP 正文</li><li>tx-eof - 正在写入分块结束标记（转换为分块响应时）</li><li>tx-header - 正在向客户端传输 HTTP 头部</li><li>waiting - 等待对端传输</li></ul> |
| **tx-bytes** (*integer*) | 客户端发送的字节数 |

#### 缓存插入 {#cache-inserts}

**子菜单：** `/ip/proxy/inserts`

此菜单显示缓存中存储对象的统计信息（缓存插入）。

只读属性：

| 属性 | 说明 |
| :-- | :-- |
| **denied** (*integer*) | 缓存列表拒绝的插入次数。 |
| **errors** (*integer*) | 磁盘错误或其他系统相关错误的数量 |
| **no-memory** (*integer*) | 因内存不足而未存储的对象数量 |
| **successes** (*integer*) | 成功插入缓存的次数。 |
| **too-large** (*integer*) | 因过大而无法存储的对象数量 |

#### 缓存查找 {#cache-lookups}

**子菜单：** `/ip/proxy/lookup`

该菜单显示从缓存中读取的对象（缓存查找）的统计数据。

只读属性：

| 属性 | 说明 |
| :-- | :-- |
| **denied** (*integer*) | 被访问列表拒绝的请求数。 |
| **expired** (*integer*) | 在缓存中找到但已过期，因而向外部服务器请求的请求数。 |
| **no-expiration-info** (*integer*) | 收到的条件请求所针对的页面没有可用于比较该请求的信息。 |
| **non-cacheable** (*integer*) | 无条件向外部服务器请求的请求数（因为缓存访问列表拒绝了这些请求的缓存）。 |
| **not-found** (*integer*) | 未在缓存中找到，因而向外部服务器（或按配置向父代理）请求的请求数。 |
| **successes** (*integer*) | 在缓存中找到的请求数。 |

#### 缓存内容 {#cache-contents}

**子菜单：** `/ip/proxy/cache-contents`

该菜单显示缓存的内容。

只读属性：

| 属性 | 说明 |
| :-- | :-- |
| **file-size** (*integer*) | 缓存对象大小 |
| **last-accessed** (*time*) |  |
| **last-accessed-time** (*time*) |  |
| **last-modified** (*time*) |  |
| **last-modified-time** (*time*) |  |
| **uri** (*string*) | 缓存对象的统一资源标识符 |

## HTTP 方法 {#http-methods}

##### 选项 {#options}

此方法用于请求有关客户端与由 **Request-URI** 标识的服务器之间链路上可用通信选项的信息。该方法允许客户端在不启动任何资源检索的情况下，确定与某个资源关联的选项和（或）要求。

##### GET

此方法检索由 Request-URI 标识的任何信息。如果 Request-URI 指向一个数据处理过程，则对 GET 方法的响应应包含该过程生成的数据，而不是该过程程序的源代码，除非源代码本身就是该过程的结果。

如果请求消息包含 If-Modified-Since、If-Unmodified-Since、If-Match、If-None-Match 或 If-Range 头字段，则 GET 方法可成为条件 GET。条件 GET 方法用于减少网络流量，它指定仅在条件头字段所描述的情况下才传输实体。

如果请求报文包含 Range 头字段，GET 方法可以变为部分 GET。部分 GET 方法旨在仅请求实体的部分内容，而不传输客户端已持有的数据，从而减少不必要的网络使用。

对 GET 请求的响应当且仅当满足 HTTP 缓存的要求时才可缓存。

##### HEAD

该方法具有 GET 方法的所有特性，区别在于服务器不得在响应中返回报文主体。该方法会获取请求所隐含实体的元信息，因此被广泛用于测试超文本链接的有效性、可访问性和最近修改情况。

HEAD 请求的响应可以缓存，因为响应中包含的信息可用于更新由该 Request-URI 标识的先前缓存的实体。

##### POST

此方法请求源服务器接受请求中封装的实体，并将其作为 Request-URI 所标识资源的新从属项。

POST 方法执行的实际操作由源服务器确定，并且通常取决于 Request-URI。

对 POST 方法的响应不可缓存，除非响应包含适当的 Cache-Control 或 Expires 首部字段。

##### PUT

此方法请求将封装的实体存储在所提供的 Request-URI 下。如果指定的 Request-URI 下已存在另一实体，则应将封装的实体视为源服务器上已有实体的更新（较新）版本。如果 Request-URI 未指向现有资源，则源服务器应使用该 URI 创建资源。

如果请求经过缓存，且 Request-URI 标识了一个或多个当前已缓存的实体，则这些条目应视为陈旧。对该方法的响应不可缓存。

##### TRACE

该方法在应用层远程回环请求报文。请求的最终接收方应将收到的报文作为 200 (OK) 响应的实体主体回送给客户端。最终接收方是源服务器，或是请求中第一个收到 Max-Forwards 值为 0 的代理或网关。TRACE 请求不得包含实体。

对该方法的响应不得缓存。
