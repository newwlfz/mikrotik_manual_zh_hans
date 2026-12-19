---
sidebar_key: "management-tools/dude"
sidebar_position: 13
title: "Dude"
description: "Dude 是 MikroTik 已停止维护的旧版网络管理工具，现不再提供更新或增强。建议用户谨慎使用，并考虑采用其他方案完成网络管理任务。"
tags:
  - 'dude'
source: https://manual.mikrotik.com/docs/management-tools/dude
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:45:14.631Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

请注意，Dude 的开发已正式停止，该软件现已被归为旧版（legacy）。软件按“原样”提供，在可预见的未来不再计划任何更新或功能增强。建议用户在使用该软件时自行判断并承担相应风险。

## 运行 Dude 服务器 {#run-the-dude-server}

Dude 服务器运行在路由器上，并随 `dude` 额外软件包提供（请参阅[软件包](/docs/getting-started/installation-and-upgrade/packages)）。安装该软件包后，启用服务器并选择用于保存其数据库的文件夹：

```routeros
/dude/set enabled=yes data-directory=dude
/dude/print
```

```text
         enabled: yes
  data-directory: dude
          status: running
```

路由器会创建保存数据库（`dude.db`）的文件夹以及 Dude 的默认文件。服务器运行期间，RouterOS 会在 UDP 端口 514 上添加动态的 `dudes` 服务（请参阅 `/ip/service/print`）。在具有 `flash` 文件夹或已连接磁盘的路由器上，请选择其中的文件夹，例如 `flash/dude`，以便将数据库保存在持久存储中。
