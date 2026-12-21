---
title: "文档更新 - 2026 年 10 月 15 日"
date: 2026-10-15T00:00:00.000Z
slug: /changelog-2026-10-15
source: https://manual.mikrotik.com/changelog/changelog-2026-10-15
captured_at: '2026-12-21T07:33:54.770Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
sidebar_label: "文档更新 - 2026 年 10 月 15 日"
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 10 月 15 日文档变更摘要。

## 系统 {#system}

-   **[SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp)**：全面改版，已在 hAP ax² 板卡上针对 RouterOS 7.26beta1 进行测试。已改为面向任务的指南：为收集器启用 SNMP、限制团体名、SNMPv3 安全（MD5/SHA1/SHA256/SHA384/SHA512、DES/AES、密码最少 8 个字符）、如何使用 `print oid` 查找任意 OID、接收 trap（trap 版本、`trap-interfaces` 语义、`send-trap`）以及 SNMP 写入（身份、运行脚本、重启），另含检查与故障排除章节及技术细节（engine ID 与 `engine-id-suffix`、应答源地址、MIB 集合）。所有示例和输出均为全新抓取；现已记录按团体名配置的 `denied-oids` 黑名单。该图像带有 alt 文本，并已删除以往的错误说法（“脚本值不得为 0”规则、关于 `address`/`trap-interfaces` 的错误表述）。
-   **[Device mode](/docs/system-information-and-utilities/device-mode)**：更正了取消待处理更新的方式：不带参数的 `/system/device-mode/update` 会取消它（`canceled previous update`），当另一个更新待处理时，带参数的 `update` 会取消待处理项，且自身不会被应用，而常规重启会取消待处理更改，而不是确认该更改。取消更新的请求不计入 `attempt-count`。版本引用已替换为当前行为（新设备上的出厂模式、Netinstall 和 FlashFig 在预配期间设置 device-mode），并且 [`/system/device-mode/update`](/docs/cli-reference/system/device-mode/update) 参考与之一致。

## 管理工具 {#management-tools}

-   **[CMR](/docs/management-tools/cmr#upgrade-in-network-order)**：新增“按网络顺序升级”章节：服务器不会根据拓扑推导升级顺序，因此请按设备在网络中的位置为其添加标签，并在 `order` 中从边缘到服务器列出这些标签（例如 `order=ap,switch,gw`，配合 `strategy=sequential` 和 `fail-policy=stop`），最后再升级 CMR 服务器本身。另已记录：[`/cmr/device/upgrade`](/docs/cli-reference/cmr/device/upgrade) 会显示该任务的设备，直到按下 Control+C 或 `duration` 结束，而任务仍在服务器上继续运行；已删除的软件包目录仍会显示在 `/cmr print` 中，已下载的软件包会保留在 RAM 中，直到重新创建该目录；缺少软件包会使设备保持 `pending`，并提示**无可用升级**；升级服务器本身的任务会以 `done` 和 `0/1` 结束，并将服务器显示为 `rebooting`，即使升级已成功。

## CLI 参考 {#cli-reference}

-   **[`/snmp`](/docs/cli-reference/snmp)**、**[`/snmp/community`](/docs/cli-reference/snmp/community)**、**[`/snmp/send-trap`](/docs/cli-reference/snmp/send-trap)**：已补充菜单简介和所有参数说明（共 27 行），包括 `engine-id-suffix`、`denied-oids`、SHA-2 认证协议以及 trap 生成器选项。
-   **[`/tool/snmp-get`](/docs/cli-reference/tool/snmp-get)**、**[`/tool/snmp-walk`](/docs/cli-reference/tool/snmp-walk)**：已补充所有参数说明（此前为空），包括端口、`next`（GETNEXT）和 SNMPv3 参数。
