---
sidebar_key: "developer-guides/rest-api"
sidebar_position: 2
title: "REST API"
description: "RouterOS REST API：使用最小权限用户启用 HTTPS 访问，使用 GET、PUT、PATCH 和 DELETE 读取和修改配置，使用 POST 运行任意控制台命令，遵守 60 秒限制和按用户划分的会话规则，并在此基础上构建脚本、集成和仪表板。"
tags:
  - 'api'
  - 'management'
  - 'rest-api'
source: https://manual.mikrotik.com/docs/developer-guides/rest-api
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:47:46.515Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

REST API 通过 HTTP 提供对 RouterOS 命令行的访问。每个菜单对应 `/rest` 下的 URL：`/ip/address` 菜单为 `https://192.168.88.1/rest/ip/address`。JSON 请求可读取、创建、更改和删除配置，并可运行任意控制台命令。脚本、监控系统、自动化工具和 Web 仪表板使用该 API 在不依赖 WinBox 或 SSH 的情况下管理路由器。

REST API 是 [API](/docs/developer-guides/api) 的 JSON 封装：Web 服务器以已认证用户的身份登录 API，并将每个请求作为 API 命令运行。因此，REST API 提供与控制台相同的菜单、参数和权限，[CLI 参考](/docs/cli-reference)对此进行了说明。Web 服务器通过 `www-ssl` 服务（`https://<router>/rest`）经 HTTPS 提供 REST API，并通过 `www` 服务（`http://<router>/rest`）经 HTTP 提供 REST API。

首次 cURL 请求。该请求使用 [设置 HTTPS](/docs/developer-guides/rest-api#set-up-https) 中的 `rest-ca.crt` 文件，并索取 [创建 REST 用户](/docs/developer-guides/rest-api#create-a-rest-user) 中 `monitoring` 用户的密码：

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

`/user/group/add` 会撤销未列出的所有策略。`/user/group/set` 仅更改列出的策略，因此使用 `!` 撤销策略，例如 `policy=!write`。有关全部策略，请参阅 [`/user/group`](/docs/developer-guides/docs/cli-reference/user/group) 和 [用户](/docs/authentication-authorization-accounting/user)。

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

- `.proplist` 用于选择回复中的属性。对列表执行 `GET` 时始终包含 `.id`。
- 当没有记录匹配时，回复为空列表 `[]`。
- 对于其他条件（or、not、less than），请在 `print` 命令的主体中使用 `.query`，如[选择记录和属性](/docs/developer-guides/rest-api#select-records-and-properties) 所示。在 URL 中，`.query` 不是查询。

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

- 携带记录或数据的响应为 JSON，但其中的每个值都是字符串，数字和布尔值也是如此（`"true"`、`"false"`）。设置 `.json` 的请求则保留原有类型，如 [JSON 格式](/docs/developer-guides/rest-api#json-format) 中所述。
- 请求可以以字符串或 JSON 数字和布尔值的形式发送值：`"disabled":"yes"` 和 `"disabled":true` 作用相同。
- 不带值的命令标志（如 `once`、`compact` 或 `as-string`）接受空字符串：`"once":""`。
- 控制台的无名参数（如 `/interface/ethernet/monitor ether2` 中的接口）为 `numbers`：`{"numbers":"ether2","once":""}`。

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

要运行耗时超过 60 秒的任务，请使用 `/execute` 且不带 `as-string` 将其作为后台作业启动（参见[运行脚本并写入日志](/docs/developer-guides/rest-api#run-a-script-and-write-to-the-log)）：请求会立即返回作业 ID，作业继续运行。让该作业将其结果写入日志或文件。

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

超时到期时，路由器将删除该条目；如需提前解除对该地址的阻止，请对该条目的 URL 发送 `DELETE` 请求（`/rest/ip/firewall/address-list/*3C`）。添加已在列表中的地址会失败，并返回 `400` 和 `failure: already have such entry`。

列表本身不阻止任何流量：防火墙规则负责丢弃其中列出的地址。仅需在路由器终端中添加一次该规则。`raw` 表中的规则在连接跟踪之前处理数据包，因此会更早丢弃被阻止的地址，并适用于发往路由器以及经由路由器转发的流量。`in-interface-list=WAN` 将此规则限制为来自互联网的数据包，因此误报不会导致局域网中断：

```ros
/ip/firewall/raw/add chain=prerouting action=drop \
    in-interface-list=WAN src-address-list=blocked \
    comment="drop blocked addresses"
```

被阻止的地址在整个超时时间内无法从互联网访问路由器或其后方网络，因此在将其自动化之前，请先检查报告系统发送的内容。参见[地址列表](/docs/firewall-and-quality-of-service/firewall/address-lists)。

另一台 RouterOS 设备可以使用 `/tool/fetch` 发送此类请求；此请求添加的条目没有超时限制。发起请求的路由器需要导入 `rest-ca.crt`（`/certificate/import`）以检查证书；如果没有该证书，Fetch 将失败并返回 `no trusted CA certificate found`：

```ros
/tool/fetch url="https://192.168.88.1/rest/ip/firewall/address-list" \
    http-method=put check-certificate=yes \
    http-header-field="Content-Type: application/json" \
    http-data="{\"list\":\"blocked\",\"address\":\"203.0.113.46\"}" \
    user=admin password="<password>" output=user
```

### 将配置保存到服务器 {#save-the-configuration-to-a-server}

使用 `file` 的 `export` 将配置写入路由器上的文件。`/file/read` 每次请求从 `offset` 开始最多返回 32768 字节，因此备份服务器可收集该文件并将其从路由器中删除。该用户需要 `read,write,ftp,test,api,rest-api` 权限。在以下命令中，`jq` 从 JSON 回复中提取文件内容：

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

对于大于 32768 字节的文件，请重复读取，并将 `offset` 增加已接收的字节数，直到回复不包含数据（文件末尾为 `[{"data":""}]`；偏移超出文件末尾时将报错 `failure: chunk out of file bounds`）。请参阅 [`/file/read`](/docs/cli-reference/file/read)。

导出会排除密码和私钥。如需包含这些内容，请添加 `"show-sensitive":""`，并同时为该用户授予 `sensitive` 策略；没有该策略时，文件中仍会排除这些内容。请像保护路由器密码一样保护此类文件。要以二进制格式备份整个配置，请参阅 [备份](/docs/getting-started/configuration-management/backup)。

### 运行脚本并写入日志 {#run-a-script-and-write-to-the-log}

如需运行 `/system/script` 中的脚本，请在其 `.id` 中指定名称（或提供 ID）：

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/system/script/run \
    -H "Content-Type: application/json" --data '{".id":"daily-report"}'
```

`/execute` 运行以脚本形式给定的控制台命令。未使用 `as-string` 时，该命令以作业形式启动脚本并返回作业 ID；使用 `as-string` 时，该命令等待执行完成并返回脚本输出：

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

### 检查 RouterOS 更新 {#check-for-routeros-updates}

`check-for-updates` 向更新服务器查询路由器所在频道的最新版本。不带 `once` 时，响应会持续列出进度，直至检查结束；最后一条记录包含 `status` 和 `latest-version`：

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/system/package/update/check-for-updates \
    -H "Content-Type: application/json" --data '{}'
```

### 移动防火墙规则 {#move-a-firewall-rule}

`move` 可将一条规则移动到另一条规则之前，操作与控制台相同：

```bash
curl --cacert rest-ca.crt -u admin -X POST \
    https://192.168.88.1/rest/ip/firewall/nat/move \
    -H "Content-Type: application/json" \
    --data '{".id":"*9","destination":"*C"}'
```

如需在指定位置创建规则，请在 `PUT` 请求体中添加 `place-before`，其值为紧随其后的规则的 ID。

### 读取 SNMP OID {#read-snmp-oids}

带 `oid` 的 `print` 返回每个具有 SNMP OID 的属性的 OID，而非其值：

```bash
curl --cacert rest-ca.crt -u monitoring -X POST \
    https://192.168.88.1/rest/system/resource/print \
    -H "Content-Type: application/json" --data '{"oid":""}'
```

```json
[{"build-time":".1.3.6.1.4.1.14988.1.1.7.6.0","cpu-frequency":".1.3.6.1.4.1.14988.1.1.3.14.0","total-memory":".1.3.6.1.2.1.25.2.3.1.5.65536","uptime":".1.3.6.1.2.1.1.3.0"}]
```

### 在 Python 中读取接口流量 {#read-interface-traffic-in-python}

以下 Python 程序使用 `requests` 库打印每个已建立链路的以太网接口的当前流量。`json=` 以 JSON 形式发送请求体并设置 `Content-Type` 标头，会话在两个请求中复用同一连接：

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

有关二进制 [API](/docs/developer-guides/api)，请参阅 [Python 3 示例](/docs/developer-guides/api/python3-example)。

## 构建仪表板或集成 {#build-a-dashboard-or-integration}

Web 仪表板、状态页面或与其他系统的集成可通过 REST API 读取路由器，AI 助手可根据本页面和 CLI 参考编写此类工具：将本页面及该工具所用菜单的 CLI 参考页面地址提供给 AI 助手。自行编写时，也请注意以下事项：

- **REST 调用的后端。** 路由器不发送 CORS 头，并以 `503` 回应 `OPTIONS` 预检请求，因此由其他地址提供的网页无法从浏览器调用 REST API。让一个小型服务器端程序（仪表板的后端或代理）发送请求。这样也能让路由器的密码不进入浏览器。
- **只读用户。** 按照[创建 REST 用户](/docs/developer-guides/rest-api#create-a-rest-user)中的说明，创建一个拥有 `read,api,rest-api` 的组，并为仪表板创建一个单独的用户，再将该用户的 `address` 设置为后端的地址。只读取数据的仪表板即使代码有误，也无法更改配置。
- **不要为助手提供管理员密码。** 不要向 AI 助手或其编写的代码提供 `admin` 凭据。向生成的代码提供只读用户，并仅为工具实际需要的操作添加写权限。
- **使用其自己的用户，并缩短请求。** 同一用户的请求逐个执行，因此同时轮询多个值的仪表板必须等待每个请求完成。使用带 `once` 的 `monitor` 命令、带 `count` 的 `ping` 以及 `.proplist` 来保持响应较小。
- **回复中的字符串。** 每个值都以字符串形式返回：在计算前先转换数字。流量速率以比特每秒为单位，内存和磁盘大小以字节为单位，`cpu-load` 以百分比为单位，而 `uptime` 等时长采用 RouterOS 格式，例如 `1d7h44m20s`。
- **单个连接。** 轮询时复用 HTTP 连接（keep-alive），以省去 TCP 和 TLS 建连开销。路由器会在任意连接上保留用户的登录状态 10 分钟，因此频繁轮询无需每次都登录。
- **菜单和参数。** [CLI 参考](/docs/cli-reference)描述了每个菜单和参数。路由器还通过 [`/console/inspect`](/docs/developer-guides/scripting/console-inspect) 描述自身，其中会列出菜单的命令和参数：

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

在生产路由器上运行助手编写的代码之前，请先使用只读用户或测试路由器进行测试。

## 排查 REST 请求故障 {#troubleshoot-rest-requests}

HTTP 状态码表示请求是否成功。当请求失败（状态码为 400 或更高）时，响应正文为 JSON 对象，其中 `error` 为代码，`message` 为说明，大多数错误还包含路由器给出的原因 `detail`。例如，`POST /rest/interface/remove` 附带 `{".id":"ether1"}` 时失败，因为 `/interface` 没有 `remove` 命令：

```json
{"detail":"no such command or directory (remove)","error":400,"message":"Bad Request"}
```

| 响应 | 原因 |
| :-- | :-- |
| `401 Unauthorized` | 用户名或密码错误，用户组没有 `rest-api` 策略，或用户的 `address` 不允许该客户端。 |
| `500`, `std failure: not allowed (9)` | 用户组具有 `rest-api`，但没有 `api` 策略。 |
| `500`, `not enough permissions (9)` | 用户组缺少该命令所需的策略，例如更改需要 `write`，`ping` 需要 `test`。 |
| `400`, `missing or invalid resource identifier` | 路由器无法对记录应用 `PATCH` 或 `DELETE`：URL 中没有记录 ID（例如对没有记录的菜单执行 `PATCH`；请使用带 `set` 的 `POST`）、记录无法删除（以太网接口）、路由器拒绝了某个值，或用户没有 `write` 策略。 |
| `400`, `no such command or directory (x)` | 菜单、命令或记录名称 `x` 不存在。 |
| `400`, `no such command` | 菜单中不存在该命令，或向命令发送了 `GET`。 |
| `400`, `no such command prefix` | URL 的 ID 中包含百分号编码的 `*`（`%2A`）。 |
| `400`, `unknown parameter x`, `invalid value for argument x`, `missing =x=`, `failure: ...` | 控制台拒绝了这些参数；详细信息为控制台的错误消息。 |
| `400`, `Failed to parse json` | 正文不是有效的 JSON，或数字带有指数。 |
| `400`, `Session closed` | 命令运行了 60 秒，或请求排在同一用户的此类请求之后等待。请参阅 [确保命令在 60 秒内完成](/docs/developer-guides/rest-api#keep-commands-within-60-seconds)。 |
| `403 Forbidden`（HTML 页面） | 此协议已关闭 REST API（`/ip/service/webserver` 中的 `rest-plain` 或 `rest-secure`）。 |
| `404 Not Found` | 没有记录具有此 ID。 |
| `415 Unsupported Media Type` | 请求包含正文，但没有 `Content-Type: application/json` 头。 |
| 连接被重置 | 客户端地址不在服务的 `available-from` 中。 |
| TLS 或证书错误 | 客户端不信任证书、URL 中的路由器名称与证书不一致，或 `www-ssl` 没有证书。 |

日志在 `account` 主题中记录 REST 登录：`user monitoring logged in from 192.168.88.10 via rest-api`，随后记录 `via api` 登录。没有 `api` 策略的用户组在 REST 登录后记录 `login failure for user monitoring via api`：

```ros
/log/print where topics~"account"
```

`/user/active` 将每个 REST 登录列出两次：一次为带客户端地址的 `via rest-api`，一次为不带地址的 `via api`。

## 技术细节 {#technical-details}

### Sessions

- REST 服务器使用用户的凭据登录 API，并保持该登录状态 10 分钟。该时间内的请求使用此登录状态，无论请求通过一个还是多个 HTTP 连接发送；10 分钟后的下一个请求将重新登录。
- 通过 `/user/set`（password、`disabled`、`address`）或 `/user/remove` 对用户所做的更改将对下一个请求生效。对用户所属组策略的更改将在登录续期时生效，续期最迟在 10 分钟后进行。
- 同一用户的请求逐个运行；不同用户的请求并行运行。

### JSON 格式 {#json-format}

路由器大致遵循 ECMA-404 JSON 标准：

- 携带记录或数据的响应是 JSON，但其中的每个值都是字符串，即使该属性保存的是数字或布尔值。
- 保存多个值的属性会以单个逗号分隔的字符串形式返回，各值之间没有边界。
- 请求中的 JSON 数字可以是八进制（前导 `0`，`010` 为 8）或十六进制（`0x` 前缀）。带指数的数字（`2e0`）会被拒绝并提示 `Failed to parse json`。
- 以字符串形式发送的数字按控制台的读取方式解析：`"5"` 为 5，`"0x4"` 为 4。

如需在响应中保留类型，请在请求体中添加 `.json`。此时数字会以数字形式返回，保存多个值的属性则以数组形式返回：

```bash
curl --cacert rest-ca.crt -u monitoring -X POST \
    https://192.168.88.1/rest/interface/print \
    -H "Content-Type: application/json" \
    --data '{".proplist":"name,mtu,disabled",".json":""}'
```

```json
[{"disabled":false,"mtu":1500,"name":"ether1"},{"disabled":false,"mtu":65536,"name":"lo"}]
```

不带 `.json` 时，同一响应为 `[{"disabled":"false","mtu":"1500","name":"ether1"},{"disabled":"false","mtu":"65536","name":"lo"}]`。

[API](/docs/developer-guides/api#json-replies) 页面介绍了该属性、其选项以及支持它的命令。通过 REST 使用时，需将其放入请求体，并且需要一条返回记录的命令，因此 URL 以命令名结尾。`GET` 无法设置该属性：`GET /rest/interface?.json=` 返回 `[]`。`POST /rest/ip/address` 会响应 `no such command`，而 `POST /rest/ip/address/print` 则可正常工作。

### HTTP

- 路由器使用 HTTP/1.1 并保持连接打开（keep-alive），从而省去下一次请求时的 TCP 和 TLS 建立过程。
- 未提供凭据的请求会收到 `401` 以及 `WWW-Authenticate: Basic`。
- `PUT` 返回 `201 Created`，并在 `Location` 头中包含新记录的 URL，例如 `Location: https://192.168.88.1/rest/ip/address/*18`。`DELETE` 返回 `204 No Content`。
- REST API 的错误响应为 JSON 对象；若 Web 服务器的某部分在 `/ip/service/webserver` 中被关闭，则返回 HTML `403` 页面。
