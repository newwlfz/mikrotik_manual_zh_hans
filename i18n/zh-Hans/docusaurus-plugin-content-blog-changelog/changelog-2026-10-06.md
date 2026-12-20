---
title: "Documentation updates - October 6, 2026"
date: 2026-10-06T00:00:00.000Z
slug: /changelog-2026-10-06
source: https://manual.mikrotik.com/changelog/changelog-2026-10-06
captured_at: '2026-12-19T08:54:41.256Z'
tags:
  - label: "Documentation changelog"
    permalink: changelog
translated_at: "2026-12-20T02:22:14.746Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

2026 年 10 月 6 日的文档变更摘要。

## 管理工具 {#management-tools}

-   **[CMR](/docs/management-tools/cmr/)**：“警报规则”部分现已将状态警报与事件警报分开，并通过表格对二者进行比较：
    -   状态警报（CPU、内存、磁盘和健康阈值，`connected`、`disconnected-more-than`、`upgrade-available`）在所有条件均匹配期间保持活动状态。它在变为活动状态时执行一次操作，并在清除之前计入 `devices-on` 和仪表板。
    -   事件警报（`interface-change`、`upgrade-done`、`upgrade-job-done`、`rebooted`、`unpaired-device-connected`，或由 `log-topics` 和 `log-regex` 匹配的日志消息）在每次发生时执行其操作，且从不保持活动状态。一条规则可以组合多个状态条件，但最多只能有一个事件条件。
    -   新增“设备与系统范围”一节：大多数警报按设备应用，而 `upgrade-job-done` 是系统警报，用于报告整个升级任务，不带设备上下文。
    -   `show-devices` 列出规则的状态警报处于活动状态的设备。对于事件警报，它不列出任何设备，此时由 `fired` 值统计发生次数。
-   **[CMR](/docs/management-tools/cmr/)**、**[CMR-Client](/docs/management-tools/cmr/client/)**：对连接和配对客户端的更正：
    -   客户端通过 TCP 端口 `54321` 连接到服务器。请在服务器的 `input` 链以及客户端与服务器之间的任何防火墙中允许该端口。针对 `status: searching` 的客户端故障排查现在指向该端口和防火墙。
    -   客户端的 `pairing-requirement` 支持 `none` 和 `password`。`confirm` 仅存在于服务器上，由 `/cmr/device/pair` 批准配对。客户端侧的 `confirm` 情况已从故障排查列表中移除。
-   **[CMR](/docs/management-tools/cmr/)**、**[CMR-Client](/docs/management-tools/cmr/client/)**：升级、重启和警报的详细信息：
    -   不带 `channel` 的 `/cmr/device/upgrade` 会按各设备自身的升级通道进行升级；带 `schedule-time` 时，任务会等待该时间的下一次出现。为按编号选择的设备启动的任务没有 `labels`，而 `run-next` 会自行启动以这种方式计划的任务。
    -   移除已计划的任务会将其标记为 `cancelled` 并保留在列表中。移除 `cancelled` 的任务会将其删除。
    -   列出了服务器针对设备升级结果、新可用版本和重启的日志消息。`reboot` 会立即返回。
    -   警报变量：对于已配对且没有进行中事项的设备，`[state]` 为空；在设备上报之前，用量值为 `unknown`；升级成功后 `[upgrade-error]` 为空；`[upgrade-state]` 是设备在任务中的最终状态；任务时间的形式为 `2026.10.06-14:20:36`。
    -   CMR 在服务器上重启后，仍然匹配的状态警报会再次变为活动状态并执行其操作。
    -   REST API 会向具有 `sensitive` 策略的用户返回 WiFi 密码短语。
    -   客户端会记录其 `status` 的每次变化，并在与服务器的连接断开时使用现有配对重新连接。
-   **[CMR](/docs/management-tools/cmr/)**、**[CMR-Client](/docs/management-tools/cmr/client/)**：默认值和服务器设置：
    -   `fail-policy` 默认为 `stop`，且 `strategy=parallel` 下的 `stop` 不再需要 `order`。只有 `continue-order` 需要它。
    -   `upgrade-check-interval` 默认为 `10h`。`apptraffic-devices` 默认为 `gateway` 标签，`all` 会选择所有设备。
    -   客户端的 `pairing-requirement` 默认为 `password`。
    -   客户端通过邻居发现或 DNS 查找服务器：客户端解析 `_cmr._tcp.lan`，以及 `_cmr._tcp.` 后接 DHCP 选项 15 中的域名。仅靠 DHCP 不会通告服务器。
    -   `/cmr set !<setting>` 可将设置恢复为默认值。更改 `packages-directory`、`upgrade-check-interval` 或 `pairing-requirement` 会重启服务器上的 CMR，因此每个客户端都会重新连接，状态警报也会再次触发。
    -   更改已启用的警报规则（即使只更改注释）会使状态警报在匹配的设备上再次触发。
    -   在布局链接的 `links` 值中，端口名称前的 `*` 表示直接物理链路。它不表示 PoE 供电方。
-   **[CMR](/docs/management-tools/cmr/)**：节点坐标相对于布局中心：`x` 向右递增，`y` 向下递增，因此较小的 `y` 会使节点在地图上的位置更高。
-   **[SSH](/docs/management-tools/ssh/)**：本页已围绕 SSH 服务器、交互式客户端和脚本化使用重新组织。新增的“验证远程主机密钥”一节解释了 `known-hosts-validation` 设置（新安装时启用，升级时保持原样）、`/system/ssh` 的交互式信任和密钥更新提示，以及在启用验证的情况下让 `ssh-exec` 和 SFTP Fetch 正常工作的方法：在 `/ip/ssh/known-hosts` 中固定密钥、使用 `known-hosts-ignore`，或使用 `known-hosts-trusted-subnets`。“服务器主机密钥”一节记录了指纹、重新生成以及导出文件名称。导入客户端私钥时，现在会列出接受的 PEM 格式，并说明 OpenSSH 私钥会被拒绝。`ssh-exec` 示例不再包含明文密码，并说明了其前提条件。

## CLI Reference

-   **[`/cmr/alert`](/docs/cli-reference/cmr/alert/)**, **[`show-devices`](/docs/cli-reference/cmr/alert/show-devices/)**: 说明按状态与事件区分。`connected` 是状态条件，`rebooted` 和日志条件是事件条件，`devices-on` 仅统计活动状态告警，`reset-on-disconnect` 适用于状态告警。`show-devices` 列出该规则的状态告警处于活动状态的设备。
-   **[`/cmr`](/docs/cli-reference/cmr/)**: `pairing-requirement=password` 使用设备上 RouterOS 用户的用户名和密码，如 [CMR](/docs/management-tools/cmr/#pairing) 指南中所述。CMR 没有单独的配对密码。
-   **[`/cmr/device/upgrade`](/docs/cli-reference/cmr/device/upgrade/)**, **[`reboot`](/docs/cli-reference/cmr/device/reboot/)**, **[`/cmr/upgrade/job`](/docs/cli-reference/cmr/upgrade/job/)**, **[`run-next`](/docs/cli-reference/cmr/upgrade/job/run-next/)**: 说明了设备升级的 channel 和 `schedule-time`、其作业中为空的 `labels` 和 `channel`、按此方式调度的作业的 `run-next`，以及重启后的日志消息。
-   **[`/cmr`](/docs/cli-reference/cmr/)**, **[`/cmr/client`](/docs/cli-reference/cmr/client/)**, **[`/cmr/upgrade`](/docs/cli-reference/cmr/upgrade/)**, **[`/cmr/device/upgrade`](/docs/cli-reference/cmr/device/upgrade/)**, **[`/cmr/layout/link`](/docs/cli-reference/cmr/layout/link/)**: 说明了 `upgrade-check-interval`、`apptraffic-devices`、`fail-policy` 和客户端的 `pairing-requirement` 的默认值，`controller-addresses` 中的 DNS 发现，仅 `continue-order` 需要的 `order`，以及 `links` 中的 `*`。
-   **[`/cmr/client`](/docs/cli-reference/cmr/client/)**, **[`/tool/apptraffic`](/docs/cli-reference/tool/apptraffic/)**, **[`/system/routerboard/usb`](/docs/cli-reference/system/routerboard/usb/)**: 没有 RouterOS 7 版本的 MIPS-LE 架构（`mipsel`）不再列在这些页面的条件中，也不再列在 [CMR](/docs/management-tools/cmr/#application-traffic) 指南的应用流量说明中。已移除 `/system/routerboard/settings/keep-frequency` 页面：该命令仅存在于 MIPS-LE 设备上。
-   **[`/ip/ssh`](/docs/cli-reference/ip/ssh/)**, **[`known-hosts`](/docs/cli-reference/ip/ssh/known-hosts/)**, **[`/system/ssh`](/docs/cli-reference/system/ssh/)**, **[`/system/ssh-exec`](/docs/cli-reference/system/ssh-exec/)**: 所有参数说明均已填写完整，包括主机密钥验证设置以及此前未记录的 `host`、`key`、`port` 和 `vrf` 参数。`ssh-exec` 现在记录了远程命令失败时其 `exit-code` 和 `output` 所携带的内容。
-   **[`/interface/wifi/radio`](/docs/cli-reference/interface/wifi/radio/)**: 移除了对未发布的“meshpoint”模式的引用。
-   **[`/ip/dns/adlist`](/docs/cli-reference/ip/dns/adlist/)**, **[DNS](/docs/network-management/dns/)**: 禁用 adlist 不会释放其缓存内存。

## 移动网络 {#mobile-networking}

-   **[LTE/5G](/docs/mobile-networking/lte-5g/)**: New "Multi APN" section: check `max-apn-count` with `show-capabilities`, create a slave LTE interface with `master=` for each additional APN connection, and the interface's `apn-profiles` parameter is renamed to `apn-profile` (the old name is still accepted for single-APN configuration).

## Firewall & QoS

-   **[Packet Flow](/docs/firewall-and-quality-of-service/packet-flow-in-routeros/)**: The packet flow diagram is updated.

## Hardware

-   **[CRS310-8G+2S+IN](/hardware/crs310-8g-plus-2s-plus-in/)**: The reset button section lists its three functions. A configuration reset now waits for the PWR LED to flash instead of the USR LED, and Netinstall describes both the Regular Booter (press Reset 1–2 seconds after power-on) and the Backup Booter (hold Reset while powering on until the LED blinks, turns steady, and goes off).
