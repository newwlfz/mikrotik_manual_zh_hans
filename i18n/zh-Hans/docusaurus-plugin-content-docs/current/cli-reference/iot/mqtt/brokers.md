---
sidebar_key: "cli-reference/iot/mqtt/brokers"
sidebar_position: 1
title: "brokers"
source: https://manual.mikrotik.com/docs/cli-reference/iot/mqtt/brokers
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## iot/mqtt/brokers 
**软件包：** iot
**类型：** 目录

路由器作为客户端连接的 MQTT 代理（服务器）。使用 [`connect`](./connect.md) 建立连接，或由 `auto-connect` 保持连接。已连接的代理无法删除：请先断开连接。示例请参阅 [MQTT](../../../internet-of-things.md)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="W" typ="遗嘱消息已启用">该代理条目设置了遗嘱（已设置 `will-topic` 和 `will-message`）。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string" mandatory="1">代理条目的名称。`connect`、`disconnect`、`publish`、`subscribe` 和 `unsubscribe` 命令以及订阅均通过此名称引用该代理。</ArgTableRow>
<ArgTableRow arg="address" typ="string" mandatory="1">代理的 IP 地址或主机名。</ArgTableRow>
<ArgTableRow arg="port" typ="num">代理的 TCP 端口，`0..4294967295`。`ssl=yes` 不会改变该端口：请设置代理的 TLS 端口，通常为 8883。默认：1883。</ArgTableRow>
<ArgTableRow arg="ssl" typ="bool">通过 TLS 连接。路由器检查代理的证书，仅当该证书由 `/certificate` 中的受信任 CA 证书签发时才连接。默认：no。</ArgTableRow>
<ArgTableRow arg="client-id" typ="string">路由器连接时使用的 MQTT 客户端 ID。代理服务器通过该 ID 识别客户端，当另一个客户端使用相同 ID 连接时，代理服务器会关闭已有连接，因此应为每台路由器分配各自的 ID。为空时，路由器以 `MT` 身份连接。默认值：空。</ArgTableRow>
<ArgTableRow arg="username" typ="string">代理服务器的用户名，用于代理服务器要求登录的情况。默认值：空。</ArgTableRow>
<ArgTableRow arg="password" typ="string">代理服务器的密码，用于代理服务器要求登录的情况。这是[敏感参数](../../../getting-started/configuration-management/list-of-menus-with-sensitive-parameters.md)：`export` 仅在 `show-sensitive` 下显示该参数。默认值：空。</ArgTableRow>
<ArgTableRow arg="will-topic" typ="string">遗嘱消息（LWT）的主题。路由器连接时向代理服务器发送该遗嘱消息。当路由器的连接结束时未发送 `DISCONNECT` 数据包，代理服务器会发布该遗嘱消息；使用 `disconnect` 或 `disconnect-after` 断开连接时则不会发布。默认值：空。</ArgTableRow>
<ArgTableRow arg="will-message" typ="string">遗嘱消息的内容。参见 `will-topic`。默认：空。</ArgTableRow>
<ArgTableRow arg="will-qos" typ="num">遗嘱消息的服务质量。默认：0。</ArgTableRow>
<ArgTableRow arg="will-retain" typ="bool">请求代理将遗嘱保留为 `will-topic` 的保留消息，以便之后订阅的客户端也能收到。默认：否。</ArgTableRow>
<ArgTableRow arg="certificate" typ="enum (none)">客户端证书及其私钥，来自 `/certificate`，当代理通过 TLS（`ssl=yes`）要求提供客户端证书时由路由器出示。`none` 表示不发送客户端证书。默认：none。</ArgTableRow>
<ArgTableRow arg="auto-connect" typ="bool">连接丢失时（例如代理重启时）重新连接到代理，并持续重试，直到代理响应。使用 `disconnect` 断开的代理保持断开状态。默认：否。</ArgTableRow>
<ArgTableRow arg="keep-alive" typ="num">MQTT keep-alive 间隔，单位为秒，`30..64800`。路由器按此间隔向代理发送 `PINGREQ` 数据包，以便代理确认客户端仍存活。根据代理的设置进行配置。默认：60。</ArgTableRow>
<ArgTableRow arg="parallel-scripts-limit" typ="num">此代理的订阅中可同时运行的 `on-message` 脚本数量，`3..1000`。达到限制时，新消息不会启动其脚本：该消息仍会被添加到接收列表中，并且日志中会显示 `Too many broker scripts already running`。当大量消息到达时，较低的限值可降低 CPU 负载。默认：3。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="connected" typ="bool">路由器是否与代理保持已打开的连接。</ArgTableRow>
</ArgTable>
