---
title: "Proxy"
description: 'MikroTik RouterOS proxy features enable HTTP and FTP caching, transparent proxying, access control via source/destination lists, URL filtering, and logging. It supports direct connections, parent proxying, and content scanning for security, with configuration examples including regular and transparent proxy setups.'
tags:
  - 'proxy'
  - 'firewall'
  - 'caching'
source: https://manual.mikrotik.com/docs/7.24/network-management/proxy
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T21:08:49.953Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

If a connection is matched by a rule, the action property of this rule specifies whether a connection will be allowed or not. If the particular connection does not match any rule, it will be allowed.

| Property | Description |
| :-- | :-- |
| **action** (*allow \| deny*; Default: **allow**) | Specifies whether to pass or deny matched packets |
| **dst-address** (*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*; Default: ) | The destination address of the target server. |
| **dst-host** (*string*; Default: ) | IP address or DNS name used to make a connection to the target server (this is the string the user wrote in a browser before specifying the port and path to a particular web page) |
| **dst-port** (*integer[-integer[,integer[,...]]]: 0..65535*; Default: ) | List or range of ports the packet is destined to |
| **local-port** (*integer: 0..65535*; Default: ) | Specifies the port of the web proxy via which the packet was received. This value should match one of the ports the web proxy is listening on. |
| **method** (*any \| connect \| delete \| get \| head \| options \| post \| put \| trace*; Default: ) | The HTTP method used in the request (see the HTTP Methods section at the end of this document) |
| **path** (*string*; Default: ) | The name of the requested page within the target server (i.e. the name of a particular web page or document without the name of the server it resides on) |
| **redirect-to** (*string*; Default: ) | In case access is denied by this rule, the user shall be redirected to the URL specified here |
| **src-address** (*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*; Default: ) | The source address of the connection originator. |

Read-only properties:

| Property | Description |
| :-- | :-- |
| **hits** (*integer*) | Count of requests that were matched by this rule |

Wildcard properties (dst-host and dst-path) match a complete string (i.e., they will not match "[example.com](http://example.com)" if they are set to "example"). Available wildcards are '\*' (match any number of any characters) and '?' (match any one character). Regular expressions are also accepted here, but if the property should be treated as a regular expression, it should start with a colon (':').

Small hints in using regular expressions:

- \\ symbol sequence is used to enter a \ character in the console;
- \. pattern means only (in regular expressions, a single dot in a pattern means any symbol);
- To show that no symbols are allowed before the given pattern, we use the ^ symbol at the beginning of the pattern.
- To specify that no symbols are allowed after the given pattern, we use the $ symbol at the end of the pattern.
- To enter [ or ] symbols, you should escape them with a backslash "\["};

It is strongly recommended to deny all IP addresses except those behind the router as the proxy still may be used to access your internal-use-only (intranet) web servers. Also, consult examples in the Firewall Manual on how to protect your router.

#### Direct Access

**Sub-menu:** `/ip/proxy/direct`

If a **parent-proxy** property is specified, it is possible to tell the proxy server whether to try to pass the request to the parent proxy or to resolve it by connecting to the requested server directly. The direct Access List is managed just like the Proxy Access List described in the previous chapter except for the action argument. Unlike the access list, the direct proxy access list has a default action equal to deny. It takes place when no rules are specified or a particular request does not match any rule.

| Property | Description |
| :-- | :-- |
| **action** (*allow \| deny*; Default: **allow**) | Specifies the action to perform on matched packets:<ul class="bullets"><li>allow - always resolves matched requests directly bypassing the parent proxy</li><li>deny - resolves matched requests through the parent proxy. If none is specified this has the same effect as <strong>allow</strong>.</li></ul> |
| **dst-address** (*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*; Default: ) | The destination address of the target server. |
| **dst-host** (*string*; Default: ) | IP address or DNS name used to make a connection to the target server (this is the string the user wrote in a browser before specifying port and path to a particular web page) |
| **dst-port** (*integer[-integer[,integer[,...]]]: 0..65535*; Default: ) | List or range of ports used by the connection to the target server. |
| **local-port** (*integer: 0..65535*; Default: ) | Specifies the port of the web proxy via which the packet was received. This value should match one of the ports the web proxy is listening on. |
| **method** (*any \| connect \| delete \| get \| head \| options \| post \| put \| trace*; Default: ) | The HTTP method used in the request (see [HTTP Methods](#http-methods) section at the end of this document) |
| **path** (*string*; Default: ) | Name of the requested page within the target server (i.e. the name of a particular web page or document without the name of the server it resides on) |
| **src-address** (*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*; Default: ) | The source address of the connection originator. |

Read-only properties:

| Property | Description |
| :-- | :-- |
| **hits** (*integer*) | Count of requests that were matched by this rule |

#### Cache Management

**Sub-menu:** `/ip/proxy/cache`

The cache access list specifies which requests (domains, servers, pages) have to be cached locally by web proxy, and which do not. This list is implemented exactly the same way as the web proxy access list. The default action is to cache an object (if no matching rule is found).

| Property | Description |
| :-- | :-- |
| **action** (*allow \| deny*; Default: **allow**) | Specifies the action to perform on matched packets:<ul class="bullets"><li>allow - cache objects from matched request</li><li>deny - do not cache objects from matched request</li></ul> |
| **dst-address** (*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*; Default: ) | The destination address of the target server |
| **dst-host** (*string*; Default: ) | IP address or DNS name used to make a connection to the target server (this is the string the user wrote in a browser before specifying port and path to a particular web page) |
| **dst-port** (*integer[-integer[,integer[,...]]]: 0..65535*; Default: ) | List or range of ports the packet is destined to. |
| **local-port** (*integer: 0..65535*; Default: ) | Specifies the port of the web proxy via which the packet was received. This value should match one of the ports the web proxy is listening on. |
| **method** (*any \| connect \| delete \| get \| head \| options \| post \| put \| trace*; Default: ) | The HTTP method used in the request (see HTTP Methods section at the end of this document) |
| **path** (*string*; Default: ) | Name of the requested page within the target server (i.e. the name of a particular web page or document without the name of the server it resides on) |
| **src-address** (*Ip4[-Ip4 \| /0..32] \| Ip6/0..128*; Default: ) | The source address of the connection originator |

Read-only properties:

| Property | Description |
| :-- | :-- |
| **hits** (*integer*) | Count of requests that were matched by this rule |

#### Connections

**Sub-menu:** `/ip/proxy/connections`

This menu contains the list of current connections the proxy is serving.

Read-only properties:

| Property | Description |
| :-- | :-- |
| **client** () |  |
| **dst-address** (*Ip4 \| Ip6*) | IPv4/Ipv6 destination address of the connection |
| **protocol** (*string*) | Protocol name |
| **rx-bytes** (*integer*) | The number of bytes received by the client |
| **server** () |  |
| **src-address** (*Ip4 \| Ip6*) | Ipv4/ipv6 address of the connection originator |
| **state** (*closing \| connecting \| converting \| hotspot \| idle \| resolving \| rx-header \| tx-body \| tx-eof \| tx-header \| waiting*) | Connection state:<ul class="bullets"><li>closing - the data transfer is finished, and the connection is being finalized</li><li>connecting - establishing the connection</li><li>converting - replacing header and footer fields in response or request packet</li><li>hotspot - check if hotspot authentication allows continuing (for hotspot proxy)</li><li>idle - staying idle</li><li>resolving - resolving the server's DNS name</li><li>rx-header - receiving HTTP header</li><li>tx-body - transmitting HTTP body to the client</li><li>tx-eof - writing chunk-end (when converting to chunked response)</li><li>tx-header - transmitting HTTP header to the client</li><li>waiting - waiting for transmission from a peer</li></ul> |
| **tx-bytes** (*integer*) | The number of bytes sent by the client |

#### Cache Inserts

**Sub-menu:** `/ip/proxy/inserts`

This menu shows statistics on objects stored in a cache (cache inserts).

Read-only properties:

| Property | Description |
| :-- | :-- |
| **denied** (*integer*) | A number of inserts were denied by the caching list. |
| **errors** (*integer*) | Number of disk or other system-related errors |
| **no-memory** (*integer*) | Number of objects not stored because there was not enough memory |
| **successes** (*integer*) | A number of successful cache inserts. |
| **too-large** (*integer*) | Number of objects too large to store |

#### Cache Lookups

**Sub-menu:** `/ip/proxy/lookup`

This menu shows statistics on objects read from cache (cache lookups).

Read-only properties:

| Property | Description |
| :-- | :-- |
| **denied** (*integer*) | Number of requests denied by the access list. |
| **expired** (*integer*) | Number of requests found in cache, but expired, and, thus, requested from an external server |
| **no-expiration-info** (*integer*) | Conditional request received for a page that does not have the information to compare the request with |
| **non-cacheable** (*integer*) | Number of requests requested from the external servers unconditionally (as their caching is denied by the cache access list) |
| **not-found** (*integer*) | Number of requests not found in the cache, and, thus, requested from an external server (or parent proxy if configured accordingly) |
| **successes** (*integer*) | Number of requests found in the cache. |

#### Cache Contents

**Sub-menu:** `/ip/proxy/cache-contents`

This menu shows cached contents.

Read-only properties:

| Property | Description |
| :-- | :-- |
| **file-size** (*integer*) | Cached object size |
| **last-accessed** (*time*) |  |
| **last-accessed-time** (*time*) |  |
| **last-modified** (*time*) |  |
| **last-modified-time** (*time*) |  |
| **uri** (*string*) | Uniform Resource Identifier of the cached object |

## HTTP Methods

##### Options

This method is a request for information about the communication options available on the chain between the client and the server identified by the **Request-URI**. The method allows the client to determine the options and (or) the requirements associated with a resource without initiating any resource retrieval.

##### GET

This method retrieves whatever information is identified by the Request-URI. If the Request-URI refers to a data processing process then the response to the GET method should contain data produced by the process, not the source code of the process procedure(-s), unless the source is the result of the process.

The GET method can become a conditional GET if the request message includes an If-Modified-Since, If-Unmodified-Since, If-Match, If-None-Match, or If-Range header field. The conditional GET method is used to reduce network traffic by specifying that the transfer of the entity should occur only under circumstances described by conditional header field(s).

The GET method can become a partial GET if the request message includes a Range header field. The partial GET method intends to reduce unnecessary network usage by requesting only parts of entities without transferring data already held by the client.

The response to a GET request is cacheable if and only if it meets the requirements for HTTP caching.

##### HEAD

This method shares all features of the GET method except that the server must not return a message-body in the response. This retrieves the metainformation of the entity implied by the request which leads to its wide usage for testing hypertext links for validity, accessibility, and recent modification.

The response to a HEAD request may be cacheable in the way that the information contained in the response may be used to update the previously cached entity identified by that Request-URI.

##### POST

This method requests that the origin server accept the entity enclosed in the request as a new subordinate of the resource identified by the Request-URI.

The actual action performed by the POST method is determined by the origin server and is usually Request-URI dependent.

Responses to the POST method are not cacheable, unless the response includes appropriate Cache-Control or Expires header fields.

##### PUT

This method requests that the enclosed entity be stored under the supplied Request-URI. If another entity exists under the specified Request-URI, the enclosed entity should be considered as an updated (newer) version of that residing on the origin server. If the Request-URI is not pointing to an existing resource, the origin server should create a resource with that URI.

If the request passes through a cache and the Request-URI identifies one or more currently cached entities, those entries should be treated as stale. Responses to this method are not cacheable.

##### TRACE

This method invokes a remote, application-layer loop-back of the request message. The final recipient of the request should reflect the message received back to the client as the entity-body of a 200 (OK) response. The final recipient is either the origin server or the first proxy or gateway to receive a Max-Forwards value of 0 in the request. A TRACE request must not include an entity.

Responses to this method MUST NOT be cached.
