---
title: "CEF 与 Elasticsearch"
description: "本指南介绍如何使用 Elasticsearch、Kibana 和 Fleet Server 配合 MikroTik RouterOS 设备配置 CEF 日志收集与分析。内容涵盖前提条件、Elastic 和 RouterOS 组件的设置步骤，包括创建代理策略和配置 CEF 集成。"
tags:
  - 'elasticsearch'
  - 'cef-logging'
  - 'kibana'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/log/cef-with-elasticsearch
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "CEF 与 Elasticsearch"
translated_at: "2026-12-13T06:13:20.119Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 简介 {#introduction}

Elasticsearch 是一款流行的 NoSQL 数据库，可用于存储多种数据，包括 CEF 日志。结合 Kibana，你可以创建一个强大的工具来分析来自 RouterOS 设备的 CEF 日志。本指南将依赖 Elasticsearch 集成；要使其正常工作，你需要有一个可用的 Elasticsearch 环境。本指南不涵盖 Elasticsearch 和 Kibana 的设置说明，但会涵盖设置 CEF 日志收集与分析的相关步骤。

使用 Elasticsearch 可以进行多种配置，但本指南将采用以下原则：

- RouterOS（10.0.0.1）设备将 CEF 日志发送到运行 [CEF 集成](https://www.elastic.co/docs/reference/integrations/cef) 的服务器（10.0.0.2）。
- 运行 CEF 集成的服务器（10.0.0.2）接收 CEF 日志、处理数据并将其发送到 [Fleet Server](https://www.elastic.co/guide/en/fleet/current/fleet-server.html)（10.0.0.3）。
- Fleet Server（10.0.0.3）将数据存储到 [Elasticsearch](https://www.elastic.co/elasticsearch)（10.0.0.4）中。
- [Kibana](https://www.elastic.co/kibana)（10.0.0.5）从 Elasticsearch（10.0.0.4）检索数据、进行分析，并允许你搜索这些数据。

:::info
本指南不会将 [Logstash](https://www.elastic.co/logstash) 作为分析 CEF 日志的一部分；它已由 Fleet Server 替代。
:::

:::info
可以在同一台设备上安装 Elasticsearch、Kibana、Fleet Server 和 CEF 日志集成。
:::

## 前提条件 {#prerequisites}

- [Setup Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/setup.html).  
  :::info
  Elasticsearch 在众多平台上得到广泛支持。建议搭建由 Elasticsearch 节点组成的集群。
  :::
- [Setup Kibana](https://www.elastic.co/guide/en/kibana/current/setup.html).  
  :::info
  Kibana 可以安装在已安装 Elasticsearch 的同一设备上，但出于性能考虑，也可以安装在单独的设备上。虽然不使用 Kibana 也能分析 CEF 日志，但这需要自行编写 API 请求。Kibana 非常易于使用，并且功能丰富。
  :::
- [Setup Fleet Server](https://www.elastic.co/guide/en/fleet/current/add-fleet-server-on-prem.html).  
  :::info
  可以在已安装 Elasticsearch 和/或 Kibana 的同一设备上部署 Fleet Server。建议将 Fleet Server 安装在其他设备上。有关硬件和拓扑要求的建议，请参阅 Elasticsearch 手册。
  :::

## 设置 {#setup}

设置说明分为两部分：Elastic（与 Elasticsearch、Kibana 和 Fleet Server 相关的配置）和 RouterOS（与你的 RouterOS 设备相关的配置）。

### Elastic

:::warning
某些步骤可能会随时间变化，请参阅 Elastic 手册以获取最新步骤。
:::

- [登录 Kibana](https://www.elastic.co/guide/en/kibana/current/access.html)。
- 在主菜单下打开 [Fleet](https://www.elastic.co/guide/en/kibana/current/fleet.html) 部分。
- 打开“[Agent policies](https://www.elastic.co/guide/en/fleet/current/agent-policy.html)”部分。
- 点击“Create agent policy”按钮以[创建新的 Agent Policy](https://www.elastic.co/guide/en/fleet/current/agent-policy.html#create-a-policy)。
- 为策略命名，例如“CEF policy”，根据需要调整高级设置，然后创建策略。也可以使用下方的 API 请求：  

  ```routeros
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

- 点击策略名称，打开新建的策略。
- 点击“[Add integration](https://www.elastic.co/guide/en/fleet/current/agent-policy.html#add-integration)”按钮。
- 搜索“[Common Event Format (CEF)](https://www.elastic.co/docs/reference/integrations/cef)”并点击“Add Common Event Format (CEF)”。
- 调整配置，确保：  
  - 在“Collect CEF application logs (input: udp)”部分，将“Syslog Host”设置为“0.0.0.0”。  
  - 在“Collect CEF application logs (input: tcp)”部分，将“Syslog Host”设置为“0.0.0.0”。
- 保存集成。
- 点击“[Add Elastic Agent to your host](https://www.elastic.co/guide/en/fleet/current/elastic-agent-installation.html)”按钮。
- 按照说明将 Elastic Agent 添加到主机。  
  :::info
  Elastic 官方手册建议以 Fleet 托管方式安装 Elastic Agent。建议遵循该建议，因为由 Fleet 托管时，代理更易于管理。
  :::
- 在主菜单中打开“Stack Management”，然后打开“[Ingest Pipelines](https://www.elastic.co/guide/en/elasticsearch/reference/current/ingest.html)”。
- 点击“[Create pipeline](https://www.elastic.co/guide/en/fleet/current/data-streams-pipeline-tutorial.html#data-streams-pipeline-one)”，再点击“New pipeline”，创建新的 Ingest Pipeline。
- 将“Name”设置为“logs-cef.log@custom”。
- 点击“Import processors”，粘贴以下 processors：  

  ```routeros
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

1. 在 RouterOS 设备（10.0.0.1）上配置[日志记录操作](/docs/diagnostics-monitoring-and-troubleshooting/log/cef-with-elasticsearch#actions)设置：  

   ```routeros
   /system/logging/action
   add cef-event-delimiter="\n" name=syslog remote=10.0.0.2 remote-log-format=cef remote-port=9003 syslog-facility=syslog syslog-time-format=iso8601 target=remote
   /system/logging
   add action=syslog topics=info
   add action=syslog topics=error
   add action=syslog topics=warning
   add action=syslog topics=critical
   ```

2. 添加要从 RouterOS 设备（10.0.0.1）接收的[主题](/docs/diagnostics-monitoring-and-troubleshooting/log/cef-with-elasticsearch#topics-used-by-various-routeros-facilities)，例如：  

   ```routeros
   /system/logging
   add action=syslog topics=info
   add action=syslog topics=error
   add action=syslog topics=critical
   add action=syslog topics=warning
   add action=syslog topics=bridge,stp
   ```

3. 此时应开始看到 CEF 日志被采集。
4. 继续阅读本指南，开始使用 Kibana。

### 使用 Kibana {#using-kibana}

Kibana 可用于搜索已采集的 CEF 日志。要查看已采集的日志，请执行以下操作：

1. [登录 Kibana](https://www.elastic.co/guide/en/kibana/current/access.html)。
2. 从主菜单打开“Discover”。
3. [添加筛选器](https://www.elastic.co/guide/en/kibana/current/discover-get-started.html#explore-fields-in-your-data)，并使用以下参数：  

   ```routeros
   Select a field: data_stream.dataset
   Select operator: IS
   Select a value: cef.log
   ```

4. 为简化操作，建议在 Discover 菜单中[搜索字段](https://www.elastic.co/guide/en/kibana/current/discover-get-started.html#explore-fields-in-your-data)并搜索“message”，然后将该字段添加到视图中。
5. 还建议搜索“host.name”字段，并将其也添加到视图中。
6. 可以考虑[保存搜索](https://www.elastic.co/guide/en/kibana/current/save-open-search.html#_save_a_search)，以便日后更快捷地访问。
7. 完成！
