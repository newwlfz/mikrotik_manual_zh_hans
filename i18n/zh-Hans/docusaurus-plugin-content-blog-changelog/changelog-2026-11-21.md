---
title: "文档更新 - 2026 年 11 月 21 日"
date: 2026-11-21T00:00:00.000Z
slug: /changelog-2026-11-21
source: https://manual.mikrotik.com/changelog/changelog-2026-11-21
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T03:22:06.209Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "文档更新 - 2026 年 11 月 21 日"
---

2026 年 11 月 21 日的文档变更摘要。

## 桥接与交换 {#bridging--switching}

-   **[NVIDIA DGX Spark 集群](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/)**：围绕读者着手决策时的实际需求重新组织。新增的首节对比四台设备在日常使用中的直连线与交换机方案：任意两台设备之间的流量、RDMA all-reduce、每台设备运行新模型、在互联网络上部署存储服务器或路由器、批量传输、重新分组与扩容。同时更正了关于 all-reduce 的说明：每两台设备之间都需要直连链路，因此仅从四台设备起才需要交换机。新增网络与模型服务器的推荐设置表、在四台设备上为小型团队运行 DeepSeek V4.1 Flash 的操作指引、选购建议，以及实测的重启恢复时间。结果以预期表现的形式给出，交换机对比仅限定于两套完整系统。
-   **[QoS](/docs/bridging-and-switching/quality-of-service/)**：RoCE 示例现在可按文档原样运行。队列命令行改用 `find` 定位队列，而不再使用队列编号，因为在尚未打印菜单的会话中 `set 1` 会执行失败。PFC 配置文件使用明确的阈值：128 KiB 暂停、64 KiB 恢复；PFC 队列不再设置 `ecn=yes`，该设置在 CRS504 上会导致交换机无法发送暂停帧并使无损队列被丢弃。端口为 100 Gbit/s QSFP28，示例说明了主机必须如何标记 DSCP 26 并信任该标记，并新增了一个检查步骤，列出应检查的计数器。
