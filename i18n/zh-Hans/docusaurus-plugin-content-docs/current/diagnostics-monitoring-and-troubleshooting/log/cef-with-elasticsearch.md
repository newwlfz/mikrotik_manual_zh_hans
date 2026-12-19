---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/log/cef-with-elasticsearch"
sidebar_position: 1
title: "CEF 与 Elasticsearch"
description: "介绍如何使用 Elasticsearch、Kibana 和 Fleet Server 配合 MikroTik RouterOS 设备配置 CEF 日志收集与分析。内容涵盖前提条件，以及 Elastic 和 RouterOS 组件的设置步骤，包括代理策略创建和 CEF 集成配置。"
tags:
  - 'elasticsearch'
  - 'cef-logging'
  - 'kibana'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/log/cef-with-elasticsearch
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CEF 与 Elasticsearch"
---

## 简介 {#introduction}

Elasticsearch 是一种流行的 NoSQL 数据库，可用于存储各种数据，包括 CEF 日志。结合 Kibana，可以构建一个强大的工具来分析来自 RouterOS 设备的 CEF 日志。以下步骤依赖 Elasticsearch 集成，因此需要先具备可正常运行的 Elasticsearch 环境。下面的步骤不涵盖 Elasticsearch 和 Kibana 的安装配置说明，而是介绍设置 CEF 日志收集与分析的相关步骤。

Elasticsearch 支持多种配置方式。以下步骤使用这一种：

- RouterOS（10.0.0.1）设备将 CEF 日志发送到运行 [CEF 集成](https://www.elastic.co/docs/reference/integrations/cef) 的服务器（10.0.0.2）。
- 运行 CEF 集成的服务器（10.0.0.2）接收 CEF 日志、处理数据并将其发送到 [Fleet Server](https://www.elastic.co/guide/en/fleet/current/fleet-server.html)（10.0.0.3）。
- Fleet Server（10.0.0.3）将数据存储到 [Elasticsearch](https://www.elastic.co/elasticsearch)（10.0.0.4）中。
- [Kibana](https://www.elastic.co/kibana)（10.0.0.5）从 Elasticsearch（10.0.0.4）检索数据、进行分析，并允许你搜索这些数据。

:::info
以下步骤不使用 [Logstash](https://www.elastic.co/logstash) 作为分析 CEF 日志的一部分；它已被 Fleet Server 取代。
:::

:::info
可以在同一台设备上安装 Elasticsearch、Kibana、Fleet Server 和 CEF 日志集成。
:::

## 前提条件 {#prerequisites}

- [Set up Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/setup.html).  
  :::info
  Elasticsearch 在众多平台上得到广泛支持。建议搭建 Elasticsearch 节点集群。
  :::
- [Set up Kibana](https://www.elastic.co/guide/en/kibana/current/setup.html).  
  :::info
  Kibana 可以安装在已安装 Elasticsearch 的同一设备上，但出于性能考虑，也可以安装在单独的设备上。虽然不使用 Kibana 也能分析 CEF 日志，但这需要自行编写 API 请求。Kibana 非常易于使用，并且功能丰富。
  :::
- [Set up Fleet Server](https://www.elastic.co/guide/en/fleet/current/add-fleet-server-on-prem.html).  
  :::info
  可以在已安装 Elasticsearch 和/或 Kibana 的同一设备上部署 Fleet Server。建议将 Fleet Server 安装在其他设备上。有关硬件和拓扑要求的建议，请参阅 Elasticsearch 手册。
  :::

## 设置 {#set-up}

设置说明分为两部分：Elastic（与 Elasticsearch、Kibana 和 Fleet Server 相关的配置）和 RouterOS（与您的 RouterOS 设备相关的配置）。

### Elastic

:::warning
某些步骤可能会随时间变化，请参阅 Elastic 手册以获取最新步骤。
:::

- [登录 Kibana](https://www.elastic.co/guide/en/kibana/current/access.html)。
- 在主菜单下打开 [Fleet](https://www.elastic.co/guide/en/kibana/current/fleet.html) 部分。
- 打开“[Agent policies](https://www.elastic.co/guide/en/fleet/current/agent-policy.html)”部分。
- 点击“Create agent policy”按钮以[创建新的 Agent Policy](https://www.elastic.co/guide/en/fleet/current/agent-policy.html#create-a-policy)。
- 为策略命名，例如“CEF policy”，根据需要调整高级设置，然后创建策略。也可以使用下方的 API 请求：  

  ```text
  POST kbn:/api/fleet/agent_policies
  {
    "name": "CEF policy",
    "description": "",
    "namespace": "default",
    "monitoring_enabled": [
      "logs",
      "metrics"
    ],
    "inactivity_timeout": 1209600,
    "is_protected": false
  }
  ```

- 单击其名称，打开新建的策略。
- 单击“[添加集成](https://www.elastic.co/guide/en/fleet/current/agent-policy.html#add-integration)”按钮。
- 搜索“[Common Event Format (CEF)](https://www.elastic.co/docs/reference/integrations/cef)”，并单击“添加 Common Event Format (CEF)”。
- 调整配置，确保：  
  - 在“收集 CEF 应用程序日志（input: udp）”部分，将“Syslog Host”设置为“0.0.0.0”，并保留默认监听端口 9003/UDP。  
  - 在“收集 CEF 应用程序日志（input: tcp）”部分，将“Syslog Host”设置为“0.0.0.0”。
- 保存集成。
- 单击“[将 Elastic Agent 添加到主机](https://www.elastic.co/guide/en/fleet/current/elastic-agent-installation.html)”按钮。
- 按照将 Elastic Agent 添加到主机的说明操作。  
  :::info
  Elastic 官方手册建议以 Fleet 托管方式安装 Elastic Agent。建议遵循该建议，因为由 Fleet 托管时，代理更易于管理。
  :::
- 在主菜单中打开“Stack Management”，然后打开“[Ingest Pipelines](https://www.elastic.co/guide/en/elasticsearch/reference/current/ingest.html)”。
- 点击“[Create pipeline](https://www.elastic.co/guide/en/fleet/current/data-streams-pipeline-tutorial.html#data-streams-pipeline-one)”，再点击“New pipeline”，创建新的 Ingest Pipeline。
- 将“Name”设置为“logs-cef.log@custom”。
- 点击“Import processors”，粘贴以下 processors：  

  ```json
  {
  	"processors": [
  		{
  			"set": {
  			"ignore_empty_value": true,
  			"field": "host.name",
  			"copy_from": "cef.extensions.deviceHostName"
  			}
  		},
  		{
  			"set": {
  			"ignore_empty_value": true,
  			"field": "host.ip",
  			"copy_from": "cef.extensions.deviceAddress"
  			}
  		}
  	]
  }
  ```

  :::info
  “logs-cef.log@custom”管道并非必需，但当你同时使用 Elasticsearch 处理其他类型的日志时，它能让日志搜索更简单。
  :::
- 点击“Save pipeline”。
- 确保已在主机上以及从 RouterOS 设备（10.0.0.1）到该主机的路径上的其他环节开放 9003/UDP 端口。
- 现在，Elastic Agent 已可接收 CEF 日志。

### RouterOS

1. 在 RouterOS 设备（10.0.0.1）上配置[远程日志操作](/docs/diagnostics-monitoring-and-troubleshooting/log/docs/diagnostics-monitoring-and-troubleshooting/log#send-the-log-to-a-syslog-server)：

   ```ros
   /system/logging/action
   add cef-event-delimiter="\n" name=cef remote=10.0.0.2 \
       remote-log-format=cef remote-port=9003 \
       syslog-time-format=iso8601 target=remote
   ```

   名称可以是任意由字母和数字组成的名称（例如 `cef`）；路由器会将日志发送到所设置的 `remote` 地址和端口。

2. 为要从 RouterOS 设备（10.0.0.1）接收的每个[主题](/docs/diagnostics-monitoring-and-troubleshooting/log/docs/diagnostics-monitoring-and-troubleshooting/log#topics)添加一条规则，例如：

   ```ros
   /system/logging
   add action=cef topics=info
   add action=cef topics=error
   add action=cef topics=critical
   add action=cef topics=warning
   add action=cef topics=bridge,stp
   ```

3. 此时应开始看到 CEF 日志被采集。
4. 继续阅读本指南，开始使用 Kibana。

### 使用 Kibana {#using-kibana}

Kibana 可用于搜索已采集的 CEF 日志。要查看已采集的日志，请执行以下操作：

1. [登录 Kibana](https://www.elastic.co/guide/en/kibana/current/access.html)。
2. 从主菜单打开 “Discover”。
3. [添加过滤器](https://www.elastic.co/guide/en/kibana/current/discover-get-started.html#explore-fields-in-your-data)，并使用以下参数：  

   ```text
   Select a field: data_stream.dataset
   Select operator: IS
   Select a value: cef.log
   ```

4. 在 Discover 菜单中，[搜索字段](https://www.elastic.co/guide/en/kibana/current/discover-get-started.html#explore-fields-in-your-data)，找到 “message” 并将其添加到视图中。
5. 搜索 “host.name” 字段，同样将其添加到视图中。
6. 考虑[保存搜索](https://www.elastic.co/guide/en/kibana/current/save-open-search.html#_save_a_search)，以便日后更快捷地访问。
7. 完成！
