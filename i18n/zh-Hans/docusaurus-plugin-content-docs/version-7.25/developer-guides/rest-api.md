---
title: "REST API"
description: 'RouterOS REST API: enable HTTPS access with a least-privilege user, read and change the configuration with GET, PUT, PATCH and DELETE, run any console command with POST, work within the 60-second limit and per-user sessions, and build scripts, integrations and dashboards on it.'
tags:
  - 'api'
  - 'management'
  - 'rest-api'
source: https://manual.mikrotik.com/docs/7.25/developer-guides/rest-api
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T03:08:17.167Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "llm"
---

REST API 通过 HTTP 提供对 RouterOS 命令行的访问。每个菜单对应 `/rest` 下的 URL：`/ip/address` 菜单为 `https://192.168.88.1/rest/ip/address`。JSON 请求可读取、创建、更改和删除配置，并可运行任意控制台命令。脚本、监控系统、自动化工具和 Web 仪表板使用该 API 在不依赖 WinBox 或 SSH 的情况下管理路由器。

REST API 是 [API](/docs/developer-guides/api) 的 JSON 封装：Web 服务器以已认证用户的身份登录 API，并将每个请求作为 API 命令运行。因此，REST API 提供与控制台相同的菜单、参数和权限，[CLI 参考](/docs/cli-reference)对此进行了说明。Web 服务器通过 `www-ssl` 服务（`https://<router>/rest`）经 HTTPS 提供 REST API，并通过 `www` 服务（`http://<router>/rest`）经 HTTP 提供 REST API。

使用 cURL 发起第一个请求。该请求使用[配置 HTTPS](#set-up-https)中的 `rest-ca.crt` 文件，并提示输入[创建 REST 用户](#create-a-rest-user)中 `monitoring` 用户的密码：

```bash
curl --cacert rest-ca.crt -u monitoring -G \
    https://192.168.88.1/rest/system/resource \
    -d .proplist=board-name,cpu-load,free-memory,uptime
```

```json
{"board-name":"hAP ax^2","cpu-load":"7","free-memory":"687116288","uptime":"1d7h44m20s"}
```

任意 HTTP 客户端均可使用：cURL、wget、编程语言的 HTTP 库，以及另一台 RouterOS 设备上的 [`/tool/fetch`](/docs/system-information-and-utilities/fetch)。

## Enable REST access

REST 客户端需要在路由器上具备三项配置：运行中的 Web 服务（`www-ssl` 用于 HTTPS，`www` 用于 HTTP）、HTTPS 证书，以及用户组允许 REST API 访问的用户。

### 设置 HTTPS {#set-up-https}

REST API 使用 [HTTP 基本身份验证](https://en.wikipedia.org/wiki/Basic_access_authentication) 进行身份验证：每个请求都会携带用户名和密码。使用 HTTP 时，任何能够查看流量的人员都能读取用户名和密码。仅在攻击者无法访问的网络或加密隧道内使用 HTTP，其他情况下使用 HTTPS。

如需使用自有证书颁发机构提供 HTTPS 服务，请创建并签发该颁发机构证书和路由器地址对应的服务器证书，导出该颁发机构的证书，并将服务器证书分配给 `www-ssl`。在路由器终端中运行这些命令（WinBox Terminal 或 SSH）：

```ros
/certificate/add name=rest-ca common-name=rest-ca \
    key-usage=key-cert-sign,crl-sign days-valid=3650
/certificate/sign rest-ca
:delay 3s
/certificate/add name=rest-https common-name=192.168.88.1 \
    subject-alt-name=IP:192.168.88.1 days-valid=365
/certificate/sign rest-https ca=rest-ca
:delay 3s
/certificate/export-certificate rest-ca file-name=rest-ca
/ip/service/set www-ssl certificate=rest-https disabled=no
```

已签名证书在 `sign` 报告 `done` 后片刻即可供其他命令使用；`:delay` 行负责等待这一过程。没有这些行，下一条命令可能因 `input does not match any value of ca`（或 `of certificate`）而失败；重新运行该命令。

将路由器文件中的 `rest-ca.crt` 复制到客户端（例如使用 `scp admin@192.168.88.1:rest-ca.crt .`），并使客户端信任该证书：cURL 中使用 `--cacert rest-ca.crt`，Python 中使用 `verify="rest-ca.crt"`。在 URL 中使用证书中命名的地址访问路由器，此处为 `192.168.88.1`；客户端会拒绝为其他名称或地址签发的证书。服务器证书有效期为一年（`days-valid=365`）；在过期前创建新证书。

对于具有公共 DNS 名称的路由器，可以改用 Let's Encrypt 证书；参阅 [证书](/docs/authentication-authorization-accounting/certificates)。如需快速测试，cURL 中的 `-k` 和 wget 中的 `--no-check-certificate` 会跳过检查，同时也失去证书提供的保护。

`www-ssl` 接受 TLS 1.0、1.1 和 1.2。设置 `tls-version=only-1.2` 以拒绝旧版本。未配置证书（`certificate=none`）时，`www-ssl` 仅提供匿名密码套件，浏览器和 cURL 不接受此类密码套件，因此 HTTPS 请求会失败。有关全部服务设置，请参阅 [`/ip/service`](/docs/cli-reference/ip/service)。

### 创建 REST 用户 {#create-a-rest-user}

REST API 代表用户登录 API，因此该用户的用户组需要同时包含 `rest-api` 和 `api` 策略。该用户组还需要包含与用户操作对应的策略：读取需要 `read`，更改配置需要 `write`，执行 `ping` 需要 `test`，写入文件（通过 `export` 导出到文件）需要 `ftp`，使用 `/file/read` 读取文件需要 `ftp` 和 `test`，查看密码和密钥需要 `sensitive`，更改自身密码需要 `password`。默认的 `read`、`write` 和 `full` 用户组包含 `api` 和 `rest-api`，同时也包含 `reboot`、`sensitive` 以及用于 WinBox、SSH 和 WebFig 登录的策略，因此请为 REST 客户端创建专用用户组。

为每个客户端创建独立用户，仅授予其所需的策略。监控系统或仪表板仅执行读取操作：

```ros
/user/group/add name=rest-read policy=read,api,rest-api
/user/add name=monitoring group=rest-read \
    password="use-a-long-random-password"
```

本页中涉及更改配置的示例使用 `admin`。对于脚本，请根据任务所需的策略创建用户；例如，封禁地址需要 `read,write,api,rest-api`，配置备份需要 `read,write,ftp,test,api,rest-api`。

`/user/group/add` 会撤销未列出的所有策略。`/user/group/set` 仅更改列出的策略，因此使用 `!` 撤销策略，例如 `policy=!write`。有关全部策略，请参阅 [`/user/group`](/docs/cli-reference/user/group) 和 [用户](/docs/authentication-authorization-accounting/user)。

### 限制访问 {#restrict-access}

默认防火墙会丢弃不来自 `LAN` 接口列表的路由器连接，这也会阻止通过互联网访问 REST API。保持该设置：通过 VPN（例如 [WireGuard](/docs/virtual-private-networks/wireguard)）访问远程路由器，而不是将 Web 服务开放到互联网。参阅 [保护路由器安全](/docs/getting-started/securing-your-router)。REST API 不使用 `api` 服务：禁用 `api` 或限制其 `available-from` 不会影响 REST。

限制可使用该服务的客户端（如果 VPN 客户端使用 REST，请包含其地址），并关闭通过 HTTP 提供的 REST API：

```ros
/ip/service/set www-ssl available-from=192.168.88.0/24
/ip/service/webserver/set rest-plain=no
```

- 使用 `available-from` 时，路由器直接关闭来自其他地址的连接，不提供服务。端口仍然可见，因此请使用防火墙防御不可信网络。`available-from` 适用于该服务的所有用户；如需将单个用户绑定到单个客户端，请改用该用户的 `address` 参数，例如 `/user/set monitoring address=192.168.88.10/32`。来自其他地址的请求此时返回 `401 Unauthorized`。
- `rest-plain=no` 关闭 HTTP 上的 REST API（回复为 `403 Forbidden`），而 HTTP 上的 WebFig 继续可用。如需完全关闭 HTTP，请禁用 `www` 服务。
- 如需仅通过 HTTPS 提供 REST API，还应设置 `index-secure=no webfig-secure=no graphs-secure=no`。此时，通过 HTTPS 访问主页、WebFig、graphs 和静态文件均返回 `403 Forbidden`。

Web 服务器设置请参阅 [`/ip/service/webserver`](/docs/cli-reference/ip/service/webserver)。

## 读取数据 {#read-data}

`GET` 请求读取菜单，作用类似于控制台中的 `print`。回复为记录列表：

```bash
curl --cacert rest-ca.crt -u monitoring -G \
    https://192.168.88.1/rest/ip/address \
    -d .proplist=.id,address,interface
```

```json
[{".id":"*1","address":"192.168.88.1/24","interface":"bridge"}]
```

读取单条记录时，将该记录的 ID 添加到 URL 末尾。记录带有名称的菜单中，也可使用名称：

```bash
curl --cacert rest-ca.crt -u monitoring -G \
    "https://192.168.88.1/rest/ip/address/*1" \
    -d .proplist=address,network,interface
curl --cacert rest-ca.crt -u monitoring -G \
    https://192.168.88.1/rest/interface/ether1 \
    -d .proplist=name,type,running,mtu
```

```json
{"address":"192.168.88.1/24","interface":"bridge","network":"192.168.88.0"}
{"mtu":"1500","name":"ether1","running":"false","type":"ether"}
```

- ID 以 `*` 开头。对包含 ID 的 URL 加引号，以防 shell 展开星号。按原样发送星号：路由器不解码 `%2A`。
- 编码名称中的其他保留字符，例如将空格编码为 `%20`，将文件夹中文件的斜杠编码为 `%2F`（`/rest/file/flash%2Fbackup.rsc`）。
- 没有记录列表的菜单（例如 `/system/identity` 或 `/ip/dns`）返回单个对象。

查询参数用于筛选记录。记录必须同时匹配所有查询参数，且参数值必须完全一致。例如，存在链路的以太网接口（`running=true` 或 `yes`）：

```bash
curl --cacert rest-ca.crt -u monitoring -G \
    https://192.168.88.1/rest/interface \
    -d type=ether -d running=true -d .proplist=name
```

```json
[{".id":"*5","name":"ether2"}]
```

- `.proplist` 用于选择响应中包含的属性。对列表执行 `GET` 请求时，响应始终包含 `.id`。
- 无匹配记录时，响应为空列表 `[]`。
- 对于其他条件（或、非、小于），请在 `print` 命令的请求体中使用 `.query`，具体参见[选择记录和属性](#select-records-and-properties)。在 URL 中，`.query` 不是查询参数。

## 更改配置 {#change-the-configuration}

HTTP 方法选择控制台命令：

| 方法 | 控制台命令 | 成功时的响应 |
| :-- | :-- | :-- |
| `GET` | `print` | `200 OK`，附带一条记录或记录列表 |
| `PUT` | `add` | `201 Created`，附带新记录；`Location` 标头包含其 URL |
| `PATCH` | `set` | `200 OK`，附带已更改的记录 |
| `DELETE` | `remove` | `204 No Content`，响应体为空 |
| `POST` | 任意命令 | `200 OK`，附带命令响应 |

使用 `Content-Type: application/json` 标头以 JSON 对象形式发送参数。缺少该标头时，路由器返回 `415 Unsupported Media Type`。

### 创建记录 {#create-a-record}

向该菜单发送 `PUT` 请求时，每请求创建一条记录，此处在访客网络网桥 `guest` 上创建地址：

```bash
curl --cacert rest-ca.crt -u admin -X PUT \
    https://192.168.88.1/rest/ip/address \
    -H "Content-Type: application/json" \
    --data '{"address":"192.168.99.1/24","interface":"guest"}'
```

```json
{".id":"*18","actual-interface":"guest","address":"192.168.99.1/24","disabled":"false","dynamic":"false","interface":"guest","invalid":"false","network":"192.168.99.0","slave":"false","vrf":"main"}
```

### 修改记录 {#change-a-record}

向记录的 URL 发送 `PATCH` 请求，可更改请求体中的参数，并返回完整记录：

```bash
curl --cacert rest-ca.crt -u admin -X PATCH \
    "https://192.168.88.1/rest/ip/address/*18" \
    -H "Content-Type: application/json" \
    --data '{"comment":"guest network"}'
```

```json
{".id":"*18","actual-interface":"guest","address":"192.168.99.1/24","comment":"guest network","disabled":"false","dynamic":"false","interface":"guest","invalid":"false","network":"192.168.99.0","slave":"false","vrf":"main"}
```

没有 `write` 策略的用户使用 `PATCH` 时将失败，返回 `400` 和 `missing or invalid resource identifier`。要在一次请求中更改多条记录，请将 ID 用逗号分隔，并向菜单的 `set` 命令发送 `POST` 请求：`{".id":"*12,*13","comment":"imported"}`。

`PATCH` 仅适用于记录。若要更改不包含记录的菜单（如 `/system/identity`、`/ip/dns` 或 `/ip/service/webserver`），请使用 `POST` 执行其 `set` 命令。`set` 返回空列表：

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/system/identity/set \
    -H "Content-Type: application/json" \
    --data '{"name":"branch-office-1"}'
curl --cacert rest-ca.crt -u monitoring \
    https://192.168.88.1/rest/system/identity
```

```json
[]
{"name":"branch-office-1"}
```

### 删除记录 {#delete-a-record}

向某条记录的 URL 发送 `DELETE` 可删除该记录，并返回空响应正文。再次使用同一 ID 发送 `DELETE` 将返回 `404`；这是这两条命令的唯一输出：

```bash
curl --cacert rest-ca.crt -u admin -X DELETE \
    "https://192.168.88.1/rest/ip/address/*18"
curl --cacert rest-ca.crt -u admin -X DELETE \
    "https://192.168.88.1/rest/ip/address/*18"
```

```json
{"error":404,"message":"Not Found"}
```

### Values

- 响应将每个值编码为字符串，包括数字和布尔值（`"true"`、`"false"`）。
- 请求可以以字符串或 JSON 数字和布尔值形式发送值：`"disabled":"yes"` 和 `"disabled":true` 作用相同。
- 没有值的命令标志（例如 `once`、`compact` 或 `as-string`）使用空字符串：`"once":""`。
- 控制台的未命名参数（例如 `/interface/ethernet/monitor ether2` 中的接口）为 `numbers`：`{"numbers":"ether2","once":""}`。

## 运行命令 {#run-commands}

`POST` 运行任意控制台命令。URL 为菜单路径和命令名称，JSON 请求体包含命令参数。例如，要修改已验证用户自身的密码（该用户需要 `password` 策略）：

```text
POST https://192.168.88.1/rest/password
{"old-password":"old","new-password":"N3w","confirm-new-password":"N3w"}
```

响应结构与 [API](/docs/developer-guides/api) 响应相同：

- 返回记录的命令（`print`、`ping`、`monitor-traffic`）返回一个对象列表，每条记录对应一个对象（`!re` 句子）。
- 在 `!done` 句子中返回数据的命令返回一个包含这些数据的对象，通常在 `ret` 中包含一个值：新增记录的 ID（用于 `add`）、记录数（用于 `print count-only`）、配合 `as-string` 使用的 `execute` 输出。
- 不返回任何数据的命令返回一个空列表 `[]`，某些命令则返回 `[{}]`。
- 报告进度的命令（`bandwidth-test`、`fetch`、`check-for-updates`）在其回复中用 `.section` 编号。

回复在命令结束时返回；REST API 不支持流式输出。

### 选择记录和属性 {#select-records-and-properties}

两个特殊键用于选择命令的返回内容：`.proplist` 用于选择属性，适用于任何返回记录的命令；`.query` 用于选择记录，适用于 `print`。`.proplist` 为逗号分隔的字符串或字符串列表：

```bash
curl --cacert rest-ca.crt -u monitoring -X POST \
    https://192.168.88.1/rest/ip/address/print \
    -H "Content-Type: application/json" \
    --data '{".proplist":"address,interface"}'
```

```json
[{"address":"192.168.88.1/24","interface":"bridge"}]
```

`.query` 是不带前导 `?` 的 API 查询词列表，按栈求值：`type=ether` 匹配一个值，`<l2mtu=1600` 和 `>` 进行比较，`#|!` 对前两个结果进行 OR 运算并取反。例如，`{".query":["type=ether","type=vlan","#|!"]}` 对应的 API 语句如下：

```text
/interface/print
?type=ether
?type=vlan
?#|!
```

[API 查询](/docs/developer-guides/api#queries) 一节说明查询词和运算符。以下请求返回既不是以太网接口也不是 VLAN 接口的接口：

```bash
curl --cacert rest-ca.crt -u monitoring -X POST \
    https://192.168.88.1/rest/interface/print \
    -H "Content-Type: application/json" \
    --data '{".proplist":"name,type",
        ".query":["type=ether","type=vlan","#|!"]}'
```

```json
[{"name":"bridge","type":"bridge"},{"name":"guest","type":"bridge"},
{"name":"lo","type":"loopback"},{"name":"wifi1","type":"wifi"},
{"name":"wifi2","type":"wifi"}]
```

`count-only` 则返回记录数量：

```bash
curl --cacert rest-ca.crt -u monitoring -X POST \
    https://192.168.88.1/rest/ip/address/print \
    -H "Content-Type: application/json" --data '{"count-only":""}'
```

```json
{"ret":"1"}
```

### 将命令执行时间限制在 60 秒以内 {#keep-commands-within-60-seconds}

路由器会在请求运行 60 秒后终止该请求，并返回 `400 Bad Request`，详情为 `Session closed`。设置 duration 参数无法延长该限制：要求运行一小时的带宽测试仍会在 60 秒后结束。

在手动停止前持续运行的命令，如未指定 `count` 的 `ping`、`monitor` 命令和未指定 `duration` 的 `bandwidth-test`，始终会达到该限制：

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/ping \
    -H "Content-Type: application/json" \
    --data '{"address":"192.168.88.10"}'
```

```json
{"detail":"Session closed","error":400,"message":"Bad Request"}
```

使用参数限制此类命令。指定 `count` 时，`ping` 每收到一个回显回复返回一条记录：

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/ping \
    -H "Content-Type: application/json" \
    --data '{"address":"192.168.88.10","count":"3"}'
```

```json
[{"avg-rtt":"551us","host":"192.168.88.10","max-rtt":"551us","min-rtt":"551us","packet-loss":"0","received":"1","sent":"1","seq":"0","size":"56","time":"551us","ttl":"64"},
{"avg-rtt":"536us","host":"192.168.88.10","max-rtt":"551us","min-rtt":"521us","packet-loss":"0","received":"2","sent":"2","seq":"1","size":"56","time":"521us","ttl":"64"},
{"avg-rtt":"538us","host":"192.168.88.10","max-rtt":"551us","min-rtt":"521us","packet-loss":"0","received":"3","sent":"3","seq":"2","size":"56","time":"542us","ttl":"64"}]
```

带宽测试的 `duration` 小于该限制时，每秒返回一条记录，其中包含测试的 `status`：

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/tool/bandwidth-test \
    -H "Content-Type: application/json" \
    --data '{"address":"192.168.88.2","user":"admin",
        "password":"<password>","duration":"3s",
        ".proplist":"status,duration"}'
```

```json
[{".section":"0","status":"connecting"},
{".section":"1","duration":"0s","status":"running"},
{".section":"2","duration":"1s","status":"running"},
{".section":"3","duration":"2s","status":"running"},
{".section":"4","duration":"3s","status":"done testing"}]
```

`monitor` 命令接受 `once` 并返回单个采样值。例如，两个接口以每秒比特数为单位的当前流量：

```bash
curl --cacert rest-ca.crt -u monitoring -X POST \
    https://192.168.88.1/rest/interface/monitor-traffic \
    -H "Content-Type: application/json" \
    --data '{"interface":"ether1,ether2","once":"",
        ".proplist":"name,rx-bits-per-second,tx-bits-per-second"}'
```

```json
[{"name":"ether1","rx-bits-per-second":"0","tx-bits-per-second":"0"},
{"name":"ether2","rx-bits-per-second":"25128","tx-bits-per-second":"8816"}]
```

如需运行耗时超过 60 秒的任务，请使用 `/execute` 且不加 `as-string` 将其作为后台作业启动（见[运行脚本并写入日志](#run-a-script-and-write-to-the-log)）：请求会立即返回作业 ID，作业将继续运行。使作业将结果写入日志或文件。

### 从不同用户发送并行请求 {#send-parallel-requests-from-separate-users}

路由器按到达顺序一次运行一个用户的请求。不同用户的请求并行运行。因此，长命令会阻止同一用户的其他所有请求，直到该命令结束。

客户端放弃请求后，该请求仍会在路由器上继续运行，直至命令结束或达到 60 秒的限制。同一用户的后续排队请求在达到限制时以 `Session closed` 失败。为独立运行的客户端（例如仪表盘和自动化脚本）分配单独的用户。

## 自动化常见任务 {#automate-common-tasks}

### 封禁地址一天 {#block-an-address-for-a-day}

入侵检测系统或日志分析器可以将攻击者的地址添加到防火墙丢弃的地址列表中。设置 `timeout` 后，路由器会自动删除该条目：

```bash
curl --cacert rest-ca.crt -u admin -X PUT \
    https://192.168.88.1/rest/ip/firewall/address-list \
    -H "Content-Type: application/json" \
    --data '{"list":"blocked","address":"203.0.113.45",
        "timeout":"1d","comment":"reported by IDS"}'
```

```json
{".id":"*3C","address":"203.0.113.45","comment":"reported by IDS","creation-time":"2026-09-28 16:48:57","disabled":"false","dynamic":"true","list":"blocked","timeout":"1d"}
```

The router removes the entry when the timeout ends; to unblock the address earlier, `DELETE` the entry's URL (`/rest/ip/firewall/address-list/*3C`). Adding an address that is already in the list fails with `400` and `failure: already have such entry`.

The list blocks nothing by itself: a firewall rule drops its addresses. Add the rule once, in a terminal on the router. A rule in the `raw` table handles packets before connection tracking, so it drops the blocked addresses early, for traffic to the router and through it. `in-interface-list=WAN` limits it to packets from the internet, so a wrong report cannot cut off your LAN:

```ros
/ip/firewall/raw/add chain=prerouting action=drop \
    in-interface-list=WAN src-address-list=blocked \
    comment="drop blocked addresses"
```

A blocked address cannot reach the router or the network behind it from the internet for the whole timeout, so check what the reporting system sends before you automate it. See [Address lists](/docs/firewall-and-quality-of-service/firewall/address-lists).

Another RouterOS device can send such a request with `/tool/fetch`; this one adds an entry without a timeout. The calling router needs `rest-ca.crt` imported (`/certificate/import`) to check the certificate; without it, the fetch fails with `no trusted CA certificate found`:

```ros
/tool/fetch url="https://192.168.88.1/rest/ip/firewall/address-list" \
    http-method=put check-certificate=yes \
    http-header-field="Content-Type: application/json" \
    http-data="{\"list\":\"blocked\",\"address\":\"203.0.113.46\"}" \
    user=admin password="<password>" output=user
```

### Save the configuration to a server

`export` with `file` writes the configuration to a file on the router. `/file/read` returns up to 32768 bytes per request from `offset`, so a backup server can collect the file and delete it from the router. The user needs `read,write,ftp,test,api,rest-api`. In the following commands, `jq` takes the file content out of the JSON reply:

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/export \
    -H "Content-Type: application/json" --data '{"file":"backup"}'
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/file/read \
    -H "Content-Type: application/json" \
    --data '{"file":"backup.rsc","chunk-size":"32768","offset":"0"}' \
    | jq -j '.[0].data' > backup.rsc
curl --cacert rest-ca.crt -u admin -X DELETE \
    https://192.168.88.1/rest/file/backup.rsc
```

For a file larger than 32768 bytes, repeat the read with `offset` increased by the number of bytes received, until the reply holds no data (`[{"data":""}]` at the end of the file; an offset past the end fails with `failure: chunk out of file bounds`). See [`/file/read`](/docs/cli-reference/file/read).

The export leaves out passwords and private keys. To include them, add `"show-sensitive":""` and give the user the `sensitive` policy as well; without that policy the file still leaves them out. Keep such a file as safe as the router's password. For a binary backup of the whole configuration, see [Backup](/docs/getting-started/configuration-management/backup).

### Run a script and write to the log

To run a script from `/system/script`, name it (or give its ID) in `.id`:

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/system/script/run \
    -H "Content-Type: application/json" --data '{".id":"daily-report"}'
```

`/execute` runs console commands given as a script. Without `as-string`, it starts the script as a job and returns the job ID; with `as-string`, it waits and returns the script's output:

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/execute \
    -H "Content-Type: application/json" \
    --data '{"script":"/log/info \"backup job started\""}'
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/execute \
    -H "Content-Type: application/json" \
    --data '{"script":":put [/system/clock/get date]","as-string":""}'
```

```json
{"ret":"*126"}
{"ret":"2026-09-28"}
```

### Check for RouterOS updates

`check-for-updates` asks the update server for the latest version of the router's channel. Without `once`, the reply lists the progress until the check ends, and the last record holds `status` and `latest-version`:

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/system/package/update/check-for-updates \
    -H "Content-Type: application/json" --data '{}'
```

### Move a firewall rule

`move` places a rule before another one, like in the console:

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/ip/firewall/nat/move \
    -H "Content-Type: application/json" \
    --data '{".id":"*9","destination":"*C"}'
```

To create a rule at a position, add `place-before` with the ID of the rule that must follow it to the `PUT` body.

### Read SNMP OIDs

`print` with `oid` returns the SNMP OID of each property that has one, instead of its value:

```bash
curl --cacert rest-ca.crt -u monitoring -X POST \
    https://192.168.88.1/rest/system/resource/print \
    -H "Content-Type: application/json" --data '{"oid":""}'
```

```json
[{"build-time":".1.3.6.1.4.1.14988.1.1.7.6.0","cpu-frequency":".1.3.6.1.4.1.14988.1.1.3.14.0","total-memory":".1.3.6.1.2.1.25.2.3.1.5.65536","uptime":".1.3.6.1.2.1.1.3.0"}]
```

### Read interface traffic in Python

The following Python program uses the `requests` library to print the current traffic of every Ethernet interface that has a link. `json=` sends the body as JSON with the `Content-Type` header, and the session reuses one connection for both requests:

```python

ROUTER = "https://192.168.88.1/rest"

session = requests.Session()
session.auth = ("monitoring", "use-a-long-random-password")
session.verify = "rest-ca.crt"

# Names of the Ethernet interfaces that have a link
ports = session.get(
    f"{ROUTER}/interface",
    params={"type": "ether", "running": "true", ".proplist": "name"},
)
ports.raise_for_status()
names = ",".join(port["name"] for port in ports.json())

# One sample of the traffic on these interfaces
traffic = session.post(
    f"{ROUTER}/interface/monitor-traffic",
    json={"interface": names, "once": ""},
)
traffic.raise_for_status()

for port in traffic.json():
    rx = int(port["rx-bits-per-second"]) / 1_000_000
    tx = int(port["tx-bits-per-second"]) / 1_000_000
    print(f"{port['name']}: rx {rx:.1f} Mbit/s, tx {tx:.1f} Mbit/s")
```

```text
ether2: rx 0.1 Mbit/s, tx 0.0 Mbit/s
```

For the binary [API](/docs/developer-guides/api), see the [Python 3 example](/docs/developer-guides/api/python3-example).

## Build a dashboard or integration

A web dashboard, a status page or an integration with another system can read the router through the REST API, and an AI assistant can write such a tool from this page and the CLI reference: give it the addresses of this page and of the CLI reference pages of the menus the tool uses. Give the assistant, or keep in mind when you write it yourself:

- **A backend for the REST calls.** The router sends no CORS headers and answers `OPTIONS` preflight requests with `503`, so a web page served from another address cannot call the REST API from the browser. Let a small server-side program (the dashboard's backend or a proxy) send the requests. It also keeps the router's password out of the browser.
- **A read-only user.** Create a group with `read,api,rest-api`, as in [Create a REST user](#create-a-rest-user), and a separate user for the dashboard, and set the user's `address` to the address of the backend. A dashboard that only reads cannot change the configuration, even with a mistake in its code.
- **No administrator password for the assistant.** Do not give an AI assistant, or code it writes, the `admin` credentials. Give the generated code the read-only user, and add write access only for the actions the tool really needs.
- **Its own user, and short requests.** Requests of one user run one at a time, so a dashboard that polls many values at once waits for each. Use `monitor` commands with `once`, `ping` with `count`, and `.proplist` to keep replies small.
- **Strings in replies.** Every value arrives as a string: convert numbers before calculating. Traffic rates are in bits per second, memory and disk sizes in bytes, `cpu-load` in percent, and durations such as `uptime` in the RouterOS format, for example `1d7h44m20s`.
- **One connection.** Reuse an HTTP connection (keep-alive) for the polls to save the TCP and TLS setup. The router keeps the user's login for 10 minutes on any connection, so frequent polls do not log in every time.
- **The menus and parameters.** The [CLI reference](/docs/cli-reference) describes every menu and parameter. The router also describes itself through `/console/inspect`, which lists the commands and parameters of a menu:

```bash
curl --cacert rest-ca.crt -u monitoring -X POST \
    https://192.168.88.1/rest/console/inspect \
    -H "Content-Type: application/json" \
    --data '{"request":"child","path":"ip,address,add",
        ".proplist":"name,node-type"}'
```

```json
[{"name":"add","node-type":"cmd"},{"name":"address","node-type":"arg"},{"name":"broadcast","node-type":"arg"},{"name":"comment","node-type":"arg"},{"name":"copy-from","node-type":"arg"},{"name":"disabled","node-type":"arg"},{"name":"interface","node-type":"arg"},{"name":"netmask","node-type":"arg"},{"name":"network","node-type":"arg"}]
```

Before you run code that an assistant wrote against a production router, test it with the read-only user or on a test router.

## Troubleshoot REST requests

The HTTP status code shows whether a request succeeded. On failure (400 or higher), the body is a JSON object with the code in `error`, its description in `message` and, for most errors, the router's reason in `detail`. For example, `POST /rest/interface/remove` with `{".id":"ether1"}` fails because `/interface` has no `remove` command:

```json
{"detail":"no such command or directory (remove)","error":400,"message":"Bad Request"}
```

| Reply | Cause |
| :-- | :-- |
| `401 Unauthorized` | Wrong username or password, the group has no `rest-api` policy, or the user's `address` does not allow the client. |
| `500`, `std failure: not allowed (9)` | The group has `rest-api` but no `api` policy. |
| `500`, `not enough permissions (9)` | The group lacks the policy for the command, for example `write` for a change or `test` for `ping`. |
| `400`, `missing or invalid resource identifier` | The router could not apply `PATCH` or `DELETE` to a record: no record ID in the URL (for example `PATCH` on a menu without records; use `POST` with `set`), a record that cannot be removed (an Ethernet interface), a value the router refused, or a user without the `write` policy. |
| `400`, `no such command or directory (x)` | The menu, command or record name `x` does not exist. |
| `400`, `no such command` | The command does not exist in the menu, or `GET` was sent to a command. |
| `400`, `no such command prefix` | The URL has a percent-encoded `*` (`%2A`) in an ID. |
| `400`, `unknown parameter x`, `invalid value for argument x`, `missing =x=`, `failure: ...` | The console refused the parameters; the detail is the console's error message. |
| `400`, `Failed to parse json` | The body is not valid JSON, or a number has an exponent. |
| `400`, `Session closed` | The command ran for 60 seconds, or the request waited behind a request of the same user that did. See [Keep commands within 60 seconds](#keep-commands-within-60-seconds). |
| `403 Forbidden` (HTML page) | The REST API is turned off for this protocol (`rest-plain` or `rest-secure` in `/ip/service/webserver`). |
| `404 Not Found` | No record has this ID. |
| `415 Unsupported Media Type` | The request has a body but no `Content-Type: application/json` header. |
| Connection reset | The client address is not in the service's `available-from`. |
| TLS or certificate error | The client does not trust the certificate, the URL names the router differently from the certificate, or `www-ssl` has no certificate. |

The log records REST logins in the `account` topic: `user monitoring logged in from 192.168.88.10 via rest-api`, followed by a login `via api`. A group without the `api` policy logs `login failure for user monitoring via api` after the REST login:

```ros
/log/print where topics~"account"
```

`/user/active` lists each REST login twice: once `via rest-api` with the client address, and once `via api` without an address.

## Technical details

### Sessions

- The REST server logs in to the API with the user's credentials and keeps that login for 10 minutes. Requests in that time use it, whether they come over one HTTP connection or several; the next request after the 10 minutes logs in again.
- A change to the user with `/user/set` (password, `disabled`, `address`) or `/user/remove` applies to the next request. A change to the group's policies applies when the login is renewed, up to 10 minutes later.
- The requests of one user run one at a time; requests of different users run in parallel.

### JSON format

The router broadly follows the ECMA-404 JSON standard:

- Replies encode every value as a string, even when the property holds a number or a boolean.
- A JSON number in a request can be octal (leading `0`, `010` is 8) or hexadecimal (`0x` prefix). A number with an exponent (`2e0`) is refused with `Failed to parse json`.
- A number sent as a string is read the way the console reads it: `"5"` is 5 and `"0x4"` is 4.

### HTTP

- The router uses HTTP/1.1 and keeps connections open (keep-alive), which saves the TCP and TLS setup of the next request.
- A request without credentials gets `401` with `WWW-Authenticate: Basic`.
- `PUT` answers `201 Created` with the new record's URL in the `Location` header, for example `Location: https://192.168.88.1/rest/ip/address/*18`. `DELETE` answers `204 No Content`.
- Error replies of the REST API are JSON objects; a part of the web server turned off in `/ip/service/webserver` answers with an HTML `403` page.
