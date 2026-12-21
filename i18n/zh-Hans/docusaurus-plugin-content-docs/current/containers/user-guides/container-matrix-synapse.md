---
sidebar_key: "containers/user-guides/container-matrix-synapse"
sidebar_position: 5
title: "Container - Matrix (Synapse)"
description: "在 RouterOS Container 中运行带有 PostgreSQL 数据库的 Synapse Matrix 服务器，注册用户，并添加 Discord 网桥。"
tags:
  - 'container'
  - 'synapse'
  - 'matrix'
source: https://manual.mikrotik.com/docs/containers/user-guides/container-matrix-synapse
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## 简介 {#introduction}

[Matrix](https://matrix.org/) 是一种去中心化通信协议。每个 Matrix 服务器独立运行，拥有自己的用户、规则和策略。借助 Container，你可以在 RouterOS 设备上托管自己的 Matrix 服务器，从而完全掌控自己的通信。

- **联邦（Federation）** - Matrix 服务器之间相互连接，使不同服务器上的用户无需中心机构即可安全通信。
- **桥接（Bridges）** - 桥接在 Matrix 与另一个聊天平台（如 WhatsApp、Discord、Signal 或 Telegram）之间转发消息。借助桥接，你可以使用一个 Matrix 客户端（如 [Element](https://element.io/)）与多个平台上的用户交谈。

本指南配置 [Synapse](https://element-hq.github.io/synapse/latest/)（众多 Matrix 服务器之一）并搭配 PostgreSQL 数据库，然后添加 Discord 桥接。它们各自在独立的 Container 中运行。

## 摘要 {#summary}

请先阅读 [container](/docs/containers) 指南，特别是[免责声明](/docs/containers#disclaimer)和[要求](/docs/containers#requirements)：必须安装 `container` 包，并在 Device-mode 中启用 Container。

本指南中的所有 Container 均使用 veth 接口 `veth1`（`172.17.0.2/24`），并采用 Container 指南中[带 NAT 的网桥](/docs/containers#bridge-with-nat)示例的 NAT；请先创建该接口。同一 veth 接口上的 Container 共享其地址，因此每个服务监听各自的端口：

| Container | Port |
| --- | --- |
| `postgresql_synapse` | 5433 |
| `synapse` | 8008 |
| `postgresql_discord` | 5434 |
| `synapse_discord` | 29334 |

镜像从各自的镜像仓库下载（请参阅[镜像仓库](/docs/containers#registry)），并解压到外部磁盘 `disk1`；请设置下载目录：

```routeros
/container/config/set tmpdir=disk1/pull
```

:::warning

本指南中的密码均为示例；请使用自己的长随机密码。请查阅 [Synapse 文档](https://element-hq.github.io/synapse/latest/)以了解最新的配置选项和最佳实践，因为配置步骤可能会随新版本而变化。
:::

## Synapse 服务器 {#synapse-server}

### PostgreSQL 数据库 {#postgresql-database}

为 PostgreSQL 容器创建环境变量：

```routeros
/container/envs/add list=postgres_synapse_envs key=POSTGRES_DB value="synapse"
/container/envs/add list=postgres_synapse_envs key=POSTGRES_PASSWORD value="Example-db-pass-1"
/container/envs/add list=postgres_synapse_envs key=POSTGRES_USER value="synapse_user"
/container/envs/add list=postgres_synapse_envs key=PGDATA value="/var/lib/postgresql/data/pgdata"
/container/envs/add list=postgres_synapse_envs key=POSTGRES_INITDB_ARGS value="--encoding='UTF8' --lc-collate='C' --lc-ctype='C'"
/container/envs/add list=postgres_synapse_envs key=PGPORT value=5433
```

Synapse 需要一个采用 `UTF8` 编码和 `C` 排序规则的数据库，`POSTGRES_INITDB_ARGS` 会在创建数据库时设置这些参数。`PGPORT` 将 PostgreSQL 移至端口 5433，以免与 `veth1` 上的其他容器冲突，例如容器指南中的 PostgreSQL 示例（端口 5432）。

创建挂载，以便将数据库保存在磁盘上：

```routeros
/container/mounts/add list=synapse_postgres_data src=disk1/synapse-postgres-data dst=/var/lib/postgresql/data
```

添加 PostgreSQL Container：

```routeros
/container/add remote-image=postgres:17.2-alpine interface=veth1 \
    root-dir=disk1/postgres-17.2-synapse mountlists=synapse_postgres_data \
    envlists=postgres_synapse_envs logging=yes name=postgresql_synapse
```

### Synapse 容器 {#synapse-container}

为 Synapse Container 创建环境变量：

```routeros
/container/envs/add list=synapse_envs key=SYNAPSE_CONFIG_DIR value="/data"
/container/envs/add list=synapse_envs key=SYNAPSE_CONFIG_PATH value="/data/homeserver.yaml"
/container/envs/add list=synapse_envs key=SYNAPSE_SERVER_NAME value="matrix.example.com"
/container/envs/add list=synapse_envs key=SYNAPSE_REPORT_STATS value="no"
```

- `SYNAPSE_SERVER_NAME` - 服务器的域名。它会成为每个用户 ID（`@alice:matrix.example.com`）的一部分，之后无法更改。
- `SYNAPSE_REPORT_STATS` - `yes` 会将匿名使用统计信息发送给 Synapse 开发者。

为 Synapse 配置和数据创建挂载：

```routeros
/container/mounts/add list=synapse_data src=disk1/synapse-data dst=/data
```

使用 `generate` 命令添加 Synapse Container，该命令会创建配置文件：

```routeros
/container/add remote-image=matrixdotorg/synapse:latest interface=veth1 \
    cmd="generate" root-dir=disk1/synapse mountlists=synapse_data \
    envlists=synapse_envs logging=yes name=synapse
```

RouterOS 会下载并解压这两个镜像。使用 `/container/print` 查看进度；解压完成后，Container 状态为 `stopped`。

### 生成配置 {#generate-the-configuration}

启动 Synapse Container：

```routeros
/container/start [find where name=synapse]
```

它会在 `disk1/synapse-data` 中创建配置文件并自行停止。这需要几分钟；日志会显示何时完成：

```text
container,info,debug synapse: Generating config file /data/homeserver.yaml
container,info,debug synapse: Generating signing key file /data/matrix.example.com.signing.key
container,info,debug synapse: A config file has been generated in '/data/homeserver.yaml' for server name 'matrix.example.com'. Please review this file and customise it to your needs.
```

清空该命令，使 Container 从现在起运行服务器：

```routeros
/container/set [find where name=synapse] cmd=""
```

### 配置数据库 {#configure-the-database}

使用 SFTP 客户端（如 `sftp` 或 WinSCP）下载 `disk1/synapse-data/homeserver.yaml`（必须启用 SSH [服务](/docs/system-information-and-utilities/services)）。将其使用 SQLite 的 `database` 部分替换为：

```yaml
database:
  name: psycopg2
  args:
    user: synapse_user
    password: Example-db-pass-1
    dbname: synapse
    host: 172.17.0.2
    port: 5433
    cp_min: 5
    cp_max: 10
    keepalives_idle: 10  # optional
    keepalives_interval: 10  # optional
    keepalives_count: 3     # optional
```

`password` 取自 PostgreSQL 环境变量中的 `POSTGRES_PASSWORD`。将文件上传回原位置。

### 启动服务器 {#start-the-server}

先启动 PostgreSQL，然后启动 Synapse：

```routeros
/container/start [find where name=postgresql_synapse]
/container/start [find where name=synapse]
```

当 Synapse 就绪后，路由器即可访问其客户端 API：

```routeros
/tool/fetch url=http://172.17.0.2:8008/_matrix/client/versions output=user
```

输出中的 `code` 为 `200`。

### 注册用户 {#register-a-user}

在 Synapse container 中打开 shell：

```routeros
/container/shell [find where name=synapse]
```

在 shell 中注册用户，回答相关问题，然后退出 shell：

```shell
# register_new_matrix_user -c /data/homeserver.yaml
New user localpart [root]: alice
Password: 
Confirm password: 
Make admin [no]: yes
Sending registration request...
Success!
# exit
```

用户 ID 为 `@alice:matrix.example.com`。

### 访问服务器 {#access-the-server}

Synapse 监听 HTTP 端口 8008。路由器 LAN 中的设备可通过 `http://172.17.0.2:8008` 访问它。互联网上的 Matrix 客户端以及与其他 Matrix 服务器的联邦通信需要通过服务器域名提供 HTTPS；有关使用 HTTPS 的反向代理（后端为 `172.17.0.2:8008`），请参阅 [HAProxy](/docs/containers/user-guides/container-haproxy) 指南；有关联邦设置，请参阅 Synapse 文档。

## Discord 桥接 {#discord-bridge}

:::tip

本示例添加 [mautrix-discord](https://docs.mau.fi/bridges/go/discord/index.html) 桥接；其他[桥接](https://matrix.org/ecosystem/bridges/)的设置方式类似。详情请查阅所用桥接的文档。
:::

该桥接使用自己的 PostgreSQL 数据库。创建其环境变量：

```routeros
/container/envs/add list=postgres_discord_envs key=POSTGRES_DB value="synapse-discord"
/container/envs/add list=postgres_discord_envs key=POSTGRES_PASSWORD value="Example-db-pass-2"
/container/envs/add list=postgres_discord_envs key=POSTGRES_USER value="synapse_discord"
/container/envs/add list=postgres_discord_envs key=PGDATA value="/var/lib/postgresql/data/pgdata"
/container/envs/add list=postgres_discord_envs key=POSTGRES_INITDB_ARGS value="--encoding='UTF8' --lc-collate='C' --lc-ctype='C'"
/container/envs/add list=postgres_discord_envs key=PGPORT value=5434
```

为数据库和桥接配置创建挂载点：

```routeros
/container/mounts/add list=discord_postgres_data src=disk1/discord-postgres-data dst=/var/lib/postgresql/data
/container/mounts/add list=synapse_discord_data src=disk1/synapse-discord-data dst=/data
```

添加 PostgreSQL Container 和桥接 Container。桥接镜像来自桥接开发者自己的镜像仓库 `dock.mau.dev`：

```routeros
/container/add remote-image=postgres:17.2-alpine interface=veth1 \
    root-dir=disk1/postgres-17.2-discord mountlists=discord_postgres_data \
    envlists=postgres_discord_envs logging=yes name=postgresql_discord
/container/add remote-image=dock.mau.dev/mautrix/discord:latest interface=veth1 \
    root-dir=disk1/synapse-discord mountlists=synapse_discord_data \
    restart-policy=on-failure logging=yes name=synapse_discord
```

`restart-policy=on-failure` 会在桥接因错误退出时将其重新启动，例如在其数据库尚未就绪时启动的情况。

当两个 Container 都解压后，启动一次桥接。它会创建 `disk1/synapse-discord-data/config.yaml` 并停止：

```routeros
/container/start [find where name=synapse_discord]
```

使用 SFTP 下载 `config.yaml`，并修改以下设置；文件其余部分保持不变：

```yaml
homeserver:
    address: http://172.17.0.2:8008
    domain: matrix.example.com
    async_media: true

appservice:
    database:
        type: postgres
        uri: postgres://synapse_discord:Example-db-pass-2@172.17.0.2:5434/synapse-discord?sslmode=disable

bridge:
    encryption:
        allow: true
    permissions:
        "*": relay
        "matrix.example.com": user
        "@alice:matrix.example.com": admin
```

- `homeserver`：bridge 访问 Synapse 的地址，以及你的服务器名称。
- `appservice`：`database` 是 bridge 的 PostgreSQL 数据库，其密码和端口来自环境变量。保留默认的 `address`、`hostname` 和 `port`：Synapse 通过 `localhost:29334` 访问 bridge；这之所以可行，是因为两个 Container 都使用 `veth1`。
- `bridge`：`permissions` 设置谁可以使用 bridge：所有人作为 relay，你服务器上的用户作为 users，`alice` 作为 admin。

重新上传 `config.yaml`，启动 bridge 的数据库，并再次启动 bridge。它会创建注册文件 `disk1/synapse-discord-data/registration.yaml` 并停止：

```routeros
/container/start [find where name=postgresql_discord]
/container/start [find where name=synapse_discord]
```

下载 `registration.yaml`，将其上传到 Synapse 数据文件夹，保存为 `disk1/synapse-data/mautrix-discord-registration.yaml`。然后在 `disk1/synapse-data/homeserver.yaml` 末尾添加以下行：

```yaml
app_service_config_files:
  - /data/mautrix-discord-registration.yaml
```

重启 Synapse 并启动 bridge：

```routeros
/container/restart [find where name=synapse]
/container/start [find where name=synapse_discord]
```

日志显示 `Bridge started!`，你的 Matrix 服务器上新增了用户 `@discordbot:matrix.example.com`，名称为“Discord 桥接机器人”。按照[桥接文档](https://docs.mau.fi/bridges/go/discord/index.html)登录 Discord，并创建桥接房间。

Container 仅在设置了 `start-on-boot=yes` 时才会随路由器一起启动。手动启动 Container 时（例如重启后），请先启动数据库：

```routeros
/container/start [find where name=postgresql_synapse]
/container/start [find where name=postgresql_discord]
/container/start [find where name=synapse]
/container/start [find where name=synapse_discord]
```

本指南中使用的命令，请参阅 [`/container`](/docs/cli-reference/container)、[`/container/config`](/docs/cli-reference/container/config)、[`/container/mounts`](/docs/cli-reference/container/mounts) 和 [`/container/envs`](/docs/cli-reference/container/envs)。
