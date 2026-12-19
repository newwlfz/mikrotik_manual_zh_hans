---
sidebar_key: "containers/user-guides/container-postgres"
sidebar_position: 7
title: "Container - Postgres"
description: "本指南提供在 MikroTik RouterOS 上设置 PostgreSQL 和 pgAdmin Container 的分步说明，包括创建挂载点、配置环境变量，以及使用持久化存储启动 Container。"
tags:
  - 'postgresql'
  - 'docker'
  - 'container'
source: https://manual.mikrotik.com/docs/containers/user-guides/container-postgres
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:47:46.515Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

PostgreSQL 是一款功能强大且广泛使用的 SQL 数据库引擎，为众多应用提供核心支撑，涵盖从小型 Web 项目到企业级系统。本指南将引导你完成在 RouterOS 上安装并运行 PostgreSQL 所需的关键步骤。此外，本指南还提供设置 pgAdmin 所需的说明——pgAdmin 是一个功能丰富、基于 Web 的界面，可让你轻松管理 PostgreSQL 数据库。

## 配置 {#configuration}

本节提供在 MikroTik RouterOS 设备上设置 PostgreSQL Container 的分步说明。PostgreSQL 是一个强大的开源关系型数据库系统，支持 SQL 标准，并提供事务、子查询和用户自定义类型等高级功能。继续操作之前，请确保已按 [Container network](/docs/containers#networking-examples) 文档所述创建好 Container 网络。

### 步骤 1：为 PostgreSQL Container 创建挂载点 {#step-1-create-mount-point-for-postgresql-container}

创建 Container 之前，需要先创建一个持久存储位置，供 PostgreSQL 存放数据库文件。这样即使 Container 被重新创建或删除，数据依然保留，从而保护宝贵的数据库信息。

```routeros
/container/mounts/add list=MOUNT_POSTGRES src=disk1/volumes/postgres/data dst=/var/lib/postgresql/data
```

该挂载点将本地数据目录映射到 Container 的 `/var/lib/postgresql/data` 路径，PostgreSQL 的所有数据库文件、事务日志和系统目录都存放在该路径下。

### 步骤 2：为 PostgreSQL Container 配置环境变量 {#step-2-configure-environment-variables-for-postgresql-container}

环境变量提供 PostgreSQL 启动时所需的配置参数。这些变量定义初始数据库名称、用户凭据和数据目录位置。

```routeros
/container/envs/add list=ENV_POSTGRES key=POSTGRES_DB value="myapp"
/container/envs/add list=ENV_POSTGRES key=POSTGRES_PASSWORD value="<changeme>"
/container/envs/add list=ENV_POSTGRES key=POSTGRES_USER value="myapp"
/container/envs/add list=ENV_POSTGRES key=PGDATA value="/var/lib/postgresql/data/pgdata"
/container/envs/add list=ENV_POSTGRES key=POSTGRES_INITDB_ARGS value="--encoding='UTF8' --lc-collate='C' --lc-ctype='C'"
```

`POSTGRES_DB` 变量指定 PostgreSQL 首次启动时创建的初始数据库的名称。`POSTGRES_USER` 和 `POSTGRES_PASSWORD` 变量定义超级用户账户凭据，用于连接和管理数据库。`PGDATA` 变量指示 Container 内 PostgreSQL 存储数据文件的位置。`POSTGRES_INITDB_ARGS` 变量提供额外的初始化参数，将数据库编码设为 UTF8，并将区域设置设为 C，以确保行为一致。

### 步骤 3：创建 PostgreSQL Container {#step-3-create-the-postgresql-container}

现在可以创建并配置 PostgreSQL Container 实例。该命令从远程镜像仓库拉取官方 PostgreSQL Docker 镜像，并使用前面步骤中设置的环境变量和挂载点对其进行配置。

```routeros
/container/add remote-image=postgres:15 interface=veth1 root-dir=disk1/images/postgres mountlists=MOUNT_POSTGRES envlists=ENV_POSTGRES name=postgres start-on-boot=yes logging=yes
```

:::note

如需运行其他 PostgreSQL 版本，请将 `postgres:15` 替换为其他 PostgreSQL 镜像标签。
:::

### 步骤 4：启动 PostgreSQL Container {#step-4-start-the-postgresql-container}

所有配置完成后，现在可以启动 PostgreSQL Container。启动 Container 将启动 PostgreSQL 数据库服务器，该服务器随后即可接受来自应用程序的连接。

```routeros
/container/start [find where name=postgres]
```

首次启动时，PostgreSQL 会根据环境变量创建初始数据库和用户。当日志显示 `database system is ready to accept connections` 时，PostgreSQL 会在容器的地址（在 [Bridge with NAT](/docs/containers#bridge-with-nat) 示例中为 `172.17.0.2`）的 5432 端口上接受连接。由于设置了 `start-on-boot=yes`，路由器启动时该容器也会随之启动。

## 进阶：PostgreSQL 与 pgAdmin {#advanced-postgresql-with-pgadmin}

本指南介绍如何将 pgAdmin（广受欢迎的 PostgreSQL 数据库 Web 管理工具）配置并部署为 MikroTik RouterOS 设备上的 Container。pgAdmin 提供直观的图形界面，用于管理 PostgreSQL 数据库服务器，您可以通过 Web 浏览器创建数据库、执行查询、管理用户并完成各种管理任务。

### 步骤 1：为 pgAdmin Container 创建挂载点目录 {#step-1-create-mount-points-directories-for-pgadmin-container}

在创建 Container 之前，需要创建持久存储位置，供 pgAdmin 存储其配置文件、会话数据和服务器连接设置。这样可确保即使 Container 重启或更新，设置和连接仍保持完好。

```routeros
/container/mounts/add list=MOUNT_PGADMIN_CONFIG src=disk1/volumes/pgadmin/config dst=/config
/container/mounts/add list=MOUNT_PGADMIN_DATA src=disk1/volumes/pgadmin/data dst=/var/lib/pgadmin
```

第一个挂载点将本地配置目录映射到 Container 的 `/config` 路径，pgAdmin 将在该路径中存储服务器定义和用户首选项。第二个挂载点将本地数据目录映射到 Container 的 `/var/lib/pgadmin` 路径，该路径用于存放会话信息、日志和运行时数据。

### 步骤 2：为 pgAdmin Container 配置环境变量 {#step-2-configure-environment-variables-for-pgadmin-container}

环境变量提供 pgAdmin 启动时所需的配置参数。这些变量定义应用程序行为、默认凭据和网络设置。

```routeros
/container/envs/add list=ENV_PGADMIN key=PGADMIN_LISTEN_PORT value=80
/container/envs/add list=ENV_PGADMIN key=PGADMIN_DEFAULT_EMAIL value="sysadmin@domain.com"
/container/envs/add list=ENV_PGADMIN key=PGADMIN_DEFAULT_PASSWORD value="<changeme>"
/container/envs/add list=ENV_PGADMIN key=PGADMIN_SERVER_JSON_FILE value="/config/servers.json"
/container/envs/add list=ENV_PGADMIN key=PGADMIN_PREFERENCES_JSON_FILE value="/config/preferences.json"
/container/envs/add list=ENV_PGADMIN key=PGPASS_FILE value="/config/pgpass"
/container/envs/add list=ENV_PGADMIN key=PGADMIN_DISABLE_POSTFIX value="True"
```

`PGADMIN_LISTEN_PORT` 变量指定 pgAdmin 监听传入 Web 连接所用的端口——标准 HTTP 访问默认使用端口 80。`PGADMIN_DEFAULT_EMAIL` 和 `PGADMIN_DEFAULT_PASSWORD` 变量定义你首次登录 pgAdmin Web 界面时要使用的初始管理员凭据。其余变量指定 Container 内的文件路径，pgAdmin 将在其中存储和检索服务器连接配置、用户偏好设置和密码文件数据。

### 步骤 3：创建 pgAdmin Container {#step-3-create-the-pgadmin-container}

现在，你可以创建并配置 pgAdmin Container 实例了。该命令从远程镜像仓库拉取官方 dpage/pgadmin4 Docker 镜像，并使用前面步骤中设置的环境变量和挂载点对其进行配置。

```routeros
/container/add remote-image=dpage/pgadmin4 envlists=ENV_PGADMIN mountlists=MOUNT_PGADMIN_CONFIG,MOUNT_PGADMIN_DATA interface=veth1 logging=yes name=pgadmin root-dir=disk1/images/pgadmin start-on-boot=yes user=0:0
```

该命令指定来自 Docker Hub 的官方 pgAdmin4 Docker 镜像，应用之前定义的环境变量列表和挂载点列表，将容器分配给 `veth1` 虚拟以太网接口（与 PostgreSQL 容器使用同一接口，因此两个容器共享该地址），启用日志记录以便进行故障排查，将容器命名为“pgadmin”以便识别，将容器镜像文件存储在指定的磁盘位置，配置容器在路由器每次启动时自动启动，并以 root 用户权限运行容器。

### 步骤 4：启动 pgAdmin Container {#step-4-start-the-pgadmin-container}

所有配置完成后，现在可以启动 pgAdmin 容器。启动该容器将启动 pgAdmin Web 应用程序。

```routeros
/container/start [find where name=pgadmin]
```

首次启动时，pgAdmin 会先设置自己的数据库，然后才打开 Web 界面；在较慢的设备上，这可能需要几分钟。在此之前，对容器端口 80 的连接会被拒绝。

### 步骤 5：打开 pgAdmin Web 界面 {#step-5-open-the-pgadmin-web-interface}

pgAdmin 监听 Container 地址的 80 端口，而不是路由器的 80 端口，因此不会与 WebFig 冲突，`www` 服务可以保持启用。在具有通往 Container 网络的路由的主机上，打开 `http://172.17.0.2/`。

如果改为通过路由器地址访问 pgAdmin，请将路由器上的一个空闲端口转发到 Container。以下规则会为到达 `LAN` 接口列表的连接转发端口 8080，因此 pgAdmin 不会暴露在 WAN 侧：

```routeros
/ip/firewall/nat
add chain=dstnat action=dst-nat protocol=tcp dst-port=8080 \
    in-interface-list=LAN to-addresses=172.17.0.2 to-ports=80 \
    comment=pgadmin
```

打开 `http://192.168.88.1:8080/`，并使用步骤 2 中的电子邮件地址和密码登录。要管理数据库，请使用主机 `172.17.0.2`、端口 `5432` 以及 PostgreSQL Container 的 `POSTGRES_USER` 和 `POSTGRES_PASSWORD` 值注册服务器。

本指南中使用的 Container 命令请参阅 [`/container`](/docs/cli-reference/container)、[`/container/envs`](/docs/cli-reference/container/envs) 和 [`/container/mounts`](/docs/cli-reference/container/mounts)。
