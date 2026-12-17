---
title: "iSCSI"
description: "iSCSI 支持基于 IP 的存储访问；RouterOS 同时支持 target 和 initiator 模式，并提供 iscsi-address、IQN 标识符以及可为客户端和服务器角色配置的端口等属性。"
tags:
  - 'iscsi'
  - 'storage'
source: https://manual.mikrotik.com/docs/7.25/storage/iscsi
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T08:14:39.054Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs/storage/iscsi) 软件包。
:::

iSCSI 允许通过基于 IP 的网络访问存储。在发起端（客户端）上，iSCSI 设备显示为本地块设备。RouterOS 同时支持目标端和发起端模式：目标端导出磁盘或文件（在主机设备上设置 `iscsi-export=yes`），发起端则通过网络将远程目标挂载为新设备。

iSCSI 服务器默认监听 TCP 端口 3260。服务器所提供的 IQN 标识符默认形如 `iqn.2000-02.com.mikrotik:<slot>`。

## 配置示例 {#configuration-example}

主机：按以下方式导出磁盘：

```ros
/disk set pcie1-nvme1 iscsi-export=yes
```

客户端：使用 `type=iscsi` 添加设备，并将其指向服务器地址和 IQN：

```ros
/disk add type=iscsi iscsi-address=192.168.1.1 iscsi-iqn=iqn.2000-02.com.mikrotik:pcie1-nvme1
```

挂载后的设备随后会作为普通块设备显示在 `/disk/print` 中，并可在本地格式化和使用。
