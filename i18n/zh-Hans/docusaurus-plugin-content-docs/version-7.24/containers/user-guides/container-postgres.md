---
title: "Container - Postgres"
description: "本指南提供在 MikroTik RouterOS 上设置 PostgreSQL 和 pgAdmin Container 的分步说明，包括创建挂载点、配置环境变量，以及使用持久化存储启动 Container。"
tags:
  - 'postgresql'
  - 'docker'
  - 'container'
source: https://manual.mikrotik.com/docs/7.24/containers/user-guides/container-postgres
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T05:17:48.459Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

PostgreSQL 是一款功能强大且广泛使用的 SQL 数据库引擎，为众多应用提供核心支撑，涵盖从小型 Web 项目到企业级系统。本指南将引导你完成在 RouterOS 上安装并运行 PostgreSQL 所需的关键步骤。此外，本指南还提供设置 pgAdmin 所需的说明——pgAdmin 是一个功能丰富、基于 Web 的界面，可让你轻松管理 PostgreSQL 数据库。

## 配置 {#configuration}

本节提供在 MikroTik RouterOS 设备上设置 PostgreSQL Container 的分步说明。PostgreSQL 是一个强大的开源关系型数据库系统，支持 SQL 标准，并提供事务、子查询和用户自定义类型等高级功能。继续操作之前，请确保已按 [Container network](/docs/user-guides#networking-examples) 文档所述创建好 Container 网络。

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

:::warning

将 `postgres:15` 的值改为其他可用的 PostgreSQL 版本标签，即可为 PostgreSQL 指定不同的版本。
:::

### 步骤 4：启动 PostgreSQL Container {#step-4-start-the-postgresql-container}

所有配置完成后，现在可以启动 PostgreSQL Container。启动 Container 将启动 PostgreSQL 数据库服务器，该服务器随后即可接受来自应用程序的连接。

```routeros
/container/start [find where name=postgres]
```

启动后，PostgreSQL 将根据您配置的环境变量自动创建初始数据库和用户。如果已进行相应配置，Container 也会在系统启动时自动启动。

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

该命令指定使用来自 Docker Hub 的官方 pgAdmin4 Docker 镜像，应用你之前定义的环境变量列表和挂载点列表，将 Container 分配到 `veth1` 虚拟以太网接口，启用日志记录以便进行故障排查，将 Container 命名为“pgadmin”以便识别，把 Container 镜像文件存储到指定的磁盘位置，配置该 Container 在路由器每次启动时自动启动，并以 root 用户权限运行该 Container。

### 步骤 4：禁用 Webfig 服务 {#step-4-disable-the-webfig-service}

由于 pgAdmin 是基于 Web 的应用程序，默认监听 HTTP 端口 80，因此会与 RouterOS 内置的 WebFig Web 界面发生冲突，后者同样使用端口 80。为避免此端口冲突并确保 pgAdmin 正常工作，必须禁用 WebFig 服务。

```routeros
/ip/service
set www disabled=yes
```

:::tip

如果希望保持 WebFig 可访问，还有另一种方法：只需将 `PGADMIN_LISTEN_PORT` 环境变量改为其他端口号（例如 8080 或 8888），而不是默认端口 80。这样两个服务便可同时运行且互不冲突。
:::

### 步骤 5：启动 pgAdmin Container {#step-5-start-the-pgadmin-container}

所有配置完成后，即可启动 pgAdmin Container。启动该 Container 将启动 pgAdmin Web 应用，随后可通过 Web 浏览器访问。

```routeros
/container/start [find where name=pgadmin]
```

启动后，在 Web 浏览器中打开路由器的 IP 地址，即可访问 pgAdmin Web 界面。使用在步骤 2 中配置的电子邮件地址和密码进行身份验证，然后开始管理 PostgreSQL 数据库服务器。
