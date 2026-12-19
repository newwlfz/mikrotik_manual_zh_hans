---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/traffic-flow/netflow-analysis-with-elasticsearch"
sidebar_position: 1
title: "使用 Elasticsearch 进行 NetFlow 分析"
description: "介绍如何在 MikroTik RouterOS 上使用 Elasticsearch 设置 NetFlow 分析：配置从 RouterOS 设备向 Elasticsearch 服务器收集数据，并集成 Kibana 和部署 Fleet Server，从而高效处理和可视化 NetFlow 数据。"
tags:
  - 'elasticsearch'
  - 'netflow'
  - 'kibana'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow/netflow-analysis-with-elasticsearch
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "使用 Elasticsearch 进行 NetFlow 分析"
---

Elasticsearch 是一种流行的 NoSQL 数据库，可用于存储各类数据，包括 NetFlow 日志。配合 Kibana，可以构建强大的工具来分析 RouterOS 设备产生的 NetFlow 数据。以下步骤依赖 Elasticsearch 集成，因此需要已有一套可正常工作的 Elasticsearch 环境。下面的步骤不涵盖 Elasticsearch 和 Kibana 的安装说明，但会介绍设置 NetFlow 日志收集与分析的相关步骤。

Elasticsearch 支持多种配置方式。以下步骤采用其中一种：

- RouterOS（10.0.0.1）设备向运行 [NetFlow integration](https://www.elastic.co/docs/current/integrations/netflow) 的服务器（10.0.0.2）发送 NetFlow 数据。
- 运行 NetFlow integration 的服务器（10.0.0.2）接收 NetFlow 数据，处理这些数据，并将其发送到 [Fleet Server](https://www.elastic.co/guide/en/fleet/current/fleet-server.html)（10.0.0.3）。
- Fleet Server（10.0.0.3）将数据存储到 [Elasticsearch](https://www.elastic.co/elasticsearch)（10.0.0.4）中。
- [Kibana](https://www.elastic.co/kibana)（10.0.0.5）从 Elasticsearch（10.0.0.4）检索数据，对其进行分析，并允许你搜索这些数据。

```mermaid
graph LR
    ros["<b>RouterOS</b><br />10.0.0.1"] -->|"NetFlow"| agent["<b>NetFlow integration</b><br />10.0.0.2"]
    agent --> fleet["<b>Fleet Server</b><br />10.0.0.3"]
    fleet --> es["<b>Elasticsearch</b><br />10.0.0.4"]
    kib["<b>Kibana</b><br />10.0.0.5"] -->|"queries"| es
```

:::info
以下步骤不使用 [Logstash](https://www.elastic.co/logstash) 分析 NetFlow 数据；它已被 Fleet Server 取代。

**重要：** 可以在同一台设备上安装 Elasticsearch、Kibana、Fleet Server 和 NetFlow Records 集成。
:::

## 前提条件 {#prerequisites}

- [Set up Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/setup.html)  
  :::info
  Elasticsearch 在众多平台上得到广泛支持。建议搭建 Elasticsearch 节点集群。
  :::
- [Set up Kibana](https://www.elastic.co/guide/en/kibana/current/setup.html)  
  :::info
  Kibana 可以安装在已安装 Elasticsearch 的同一台设备上，但出于性能考虑，也可以安装在单独的设备上。虽然不使用 Kibana 也能分析 NetFlow 数据，但需要自行编写 API 请求。Kibana 易于使用，功能丰富。
  :::
- [Set up Fleet Server](https://www.elastic.co/guide/en/fleet/current/add-fleet-server-on-prem.html)  
  :::info
  可以在已安装 Elasticsearch 和/或 Kibana 的同一设备上部署 Fleet Server。建议将 Fleet Server 安装在其他设备上。有关硬件和拓扑要求的建议，请参阅 Elasticsearch 手册。
  :::

## 设置 {#set-up}

设置说明分为两部分：Elastic（与 Elasticsearch、Kibana 和 Fleet Server 相关的配置）和 RouterOS（与您的 RouterOS 设备相关的配置）。

### Elastic

:::warning
某些步骤可能会随时间变化，请参阅 Elastic 手册以获取最新步骤。
:::

1. [登录 Kibana](https://www.elastic.co/guide/en/kibana/current/access.html)
2. 在主菜单中打开 [Fleet](https://www.elastic.co/guide/en/kibana/current/fleet.html) 部分
3. 打开“[Agent policies](https://www.elastic.co/guide/en/fleet/current/agent-policy.html)”部分
4. 点击“Create agent policy”按钮，[创建新的 Agent Policy](https://www.elastic.co/guide/en/fleet/current/agent-policy.html#create-a-policy)
5. 为策略命名，例如“NetFlow policy”，如有需要可调整高级设置，然后创建策略
6. 点击策略名称，打开刚创建的策略
7. 点击“[Add integration](https://www.elastic.co/guide/en/fleet/current/agent-policy.html#add-integration)”
8. 搜索“[NetFlow Records](https://www.elastic.co/docs/current/integrations/netflow)”并点击“Add NetFlow Records”
9. 调整配置，确保：  
   - 将“UDP host to listen on”设置为将要运行 NetFlow Records 集成的服务器的 IP 地址，在本示例中该地址应为“10.0.0.2”
10. 保存该集成
11. 点击“[Add Elastic Agent to your host](https://www.elastic.co/guide/en/fleet/current/elastic-agent-installation.html)”按钮
12. 按照说明将 Elastic Agent 添加到主机  
    :::info
  Elastic 官方手册建议以 Fleet 托管方式安装 Elastic Agent。建议遵循该建议，因为由 Fleet 托管时，代理更易于管理。
  :::
13. 确保已在主机上以及从 RouterOS 设备（10.0.0.1）到主机的路径上的其他环节开放 NetFlow 端口。默认目标端口为 2055/UDP。
14. 你的 Elastic Agent 现已准备好接收 NetFlow 数据！

### RouterOS

1. （可选）创建[接口列表](/docs/cli-reference/interface/list)（例如 “NetFlow\_interfaces”），并添加需要 NetFlow 数据分析的接口。  

   ```routeros
   /interface/list
   add name=NetFlow_interfaces
   /interface/list/member
   add interface=VLAN3000 list=NetFlow_interfaces
   ```

2. 配置 [Traffic-flow](/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow/docs/diagnostics-monitoring-and-troubleshooting/traffic-flow)，将 NetFlow 数据发送到你的 Elastic Agent（10.0.0.2）。

   ```routeros
   /ip/traffic-flow
   set enabled=yes interfaces=NetFlow_interfaces
   /ip/traffic-flow/target
   add dst-address=10.0.0.2
   ```

3. 现在应该可以看到 NetFlow 数据被采集了！
4. 继续阅读指南，开始使用 Kibana。

## 使用 Kibana {#using-kibana}

:::warning
某些步骤可能会随时间变化，请参阅 Elastic 手册以获取最新步骤。
:::

NetFlow Records 集成提供了一些可用于分析 NetFlow 数据的有用资产。继续操作之前，请务必先[安装这些资产](https://www.elastic.co/guide/en/fleet/7.17/install-uninstall-integration-assets.html)。以下部分将介绍查看 NetFlow 数据的一些基本方法。

1. [登录 Kibana](https://www.elastic.co/guide/en/kibana/current/access.html)
2. 在主菜单中打开“[Dashboards](https://www.elastic.co/kibana/kibana-dashboard)”菜单
3. 搜索 Dashboards 并找到“NetFlow”

现在你应该能看到多个 NetFlow Dashboard。例如，尝试打开“[Logs Netflow] Overview”。如果 NetFlow 数据已正确采集，那么你现在应该能看到汇总流量的图表。

![Kibana [Logs Netflow] dashboard with pie charts of IP versions, autonomous systems and top countries by bytes](/img/d8cffdddf4e03b62.webp)

另一个有用的 Dashboard 是“[Logs Netflow] Flow records”，它向你显示确切的 NetFlow 记录。一个非常有用的功能是过滤选项（顶部的 + 按钮），它允许你为 NetFlow 数据添加过滤器，例如，你可以过滤记录，使其仅显示单个 IP 地址：

![Kibana NetFlow records view with a filter applied](/img/8bf2a1b59bba05eb.webp)

还有其他选项，例如按特定时间范围进行搜索。建议进一步阅读 [Discover](https://www.elastic.co/guide/en/kibana/current/discover-get-started.html#find-the-data-you-want-to-use) 文档，以更好地了解可用功能。

为便于快速查阅，搜索 NetFlow 数据时最可能用到的字段如下：

- source.ip
- source.port
- destination.ip
- destination.port
- network.transport

如需检查单条记录，建议使用 [Discover](https://www.elastic.co/guide/en/kibana/current/discover-get-started.html#find-the-data-you-want-to-use) 视图。NetFlow 数据可通过 “data\_stream.dataset: netflow.log” 找到。

## 日志保留 {#log-retention}

根据您所在地区的法律，您可能需要将 NetFlow 数据保存特定期限。请注意，繁忙的网络会生成大量 NetFlow 数据，甚至每天可达数 TB。您很可能需要调整[生命周期策略](https://www.elastic.co/guide/en/elasticsearch/reference/current/set-up-lifecycle-policy.html)。默认情况下，NetFlow 数据应归入“logs”策略。如果您有多个 Elasticsearch 节点，可以利用“[阶段](https://www.elastic.co/guide/en/elasticsearch/reference/current/ilm-index-lifecycle.html)”，将数据存储在不同类型的存储介质上；但如果只有一个 Elasticsearch 节点，您的选择有限，很可能需要[删除](https://www.elastic.co/guide/en/elasticsearch/reference/current/ilm-delete.html)旧数据。例如，如果希望在 6 个月后删除数据，只需将 ILM 策略改为在 6 个月后删除数据，或使用以下 API 请求：

```json
PUT _ilm/policy/logs
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_age": "30d",
            "max_primary_shard_size": "50gb"
          },
          "set_priority": {
            "priority": 101
          }
        }
      },
      "delete": {
        "min_age": "180d",
        "actions": {
          "delete": {
            "delete_searchable_snapshot": true
          }
        }
      }
    }
  }
}
```

:::danger
如果更改“logs”策略，该更改将应用于您的所有日志，而不仅仅是 NetFlow 数据。如果其他日志需要不同的保留期限，最好新建一个 ILM 策略，并指定 NetFlow 集成使用新建的 ILM 策略。
:::

### 使用其他 ILM 策略 {#use-a-different-ilm-policy}

如果希望 NetFlow 数据采用不同的保留期，请执行以下步骤：

1. 新建一个 ILM 策略，为其指定新名称，并为删除阶段设置所需的期限，或使用以下 API 请求：  

   ```json
   PUT _ilm/policy/netflow-logs
   {
     "policy": {
       "phases": {
         "hot": {
           "min_age": "0ms",
           "actions": {
             "rollover": {
               "max_age": "30d",
               "max_primary_shard_size": "50gb"
             },
             "set_priority": {
               "priority": 101
             }
           }
         },
         "delete": {
           "min_age": "1000d",
           "actions": {
             "delete": {
               "delete_searchable_snapshot": true
             }
           }
         }
       }
     }
   }
   ```

2. 转到 Kibana，打开“Stack Management”，然后依次转到“Index Management”和“Component Templates”。
3. 搜索“logs-netflow.log@custom”，打开并编辑它。
4. 转到“Index settings”部分。
5. 粘贴以下内容：  

   ```json
   {
     "index": {
       "lifecycle": {
         "name": "netflow-logs"
       }
     }
   }
   ```

6. 点击“Next”，然后点击“Save component template”。
