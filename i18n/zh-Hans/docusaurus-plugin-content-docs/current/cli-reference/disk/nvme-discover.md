---
sidebar_key: "cli-reference/disk/nvme-discover"
sidebar_position: 8
title: "nvme-discover"
source: https://manual.mikrotik.com/docs/cli-reference/disk/nvme-discover
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## disk/nvme-discover
**条件：** !smips
**系统能力：** storage
**类型：** 命令

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="address" typ="ipAddr">NVMe over TCP 控制器的 IP 地址。</ArgTableRow>
<ArgTableRow arg="port" typ="num">控制器发现服务的 TCP 端口。默认值：4420。</ArgTableRow>
<ArgTableRow arg="host-name" typ="string">该路由器向控制器提供的 Host NQN，用于标识以及基于主机的访问控制。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="nqn" typ="string">控制器所公开子系统的 NVMe Qualified Name。</ArgTableRow>
</ArgTable>
