---
sidebar_key: "storage/iscsi"
sidebar_position: 4
title: "iSCSI"
description: "iSCSI 支持基于 IP 的存储访问；RouterOS 同时支持 target 和 initiator 模式，并提供 iscsi-address、IQN 标识符以及可为客户端和服务器角色配置的端口等属性。"
tags:
  - 'iscsi'
  - 'storage'
source: https://manual.mikrotik.com/docs/storage/iscsi
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info
该功能需要 `rose-storage` 软件包；详情请参阅 [Storage](/docs/storage)。
:::

iSCSI 通过 IP 网络提供块存储访问：发起端（客户端）将远程设备视为本地磁盘。RouterOS 可同时充当这两种角色。作为目标端时，它导出一个磁盘或文件磁盘（`iscsi-export=yes`）；作为发起端时，它将远程目标添加为新磁盘。

在目标端，`iscsi-server-port`（默认 `3260`）设置 TCP 端口，`iscsi-server-iqn` 显示该导出的 IQN，默认为 `iqn.2000-02.com.mikrotik:<slot>`。在发起端，`iscsi-address`、`iscsi-port` 和 `iscsi-iqn` 用于选择目标。

## 配置示例 {#configuration-example}

在目标上导出磁盘：

```routeros
/disk/set pcie1 iscsi-export=yes
```

也可以导出文件。在已挂载的磁盘上创建文件磁盘并导出：

```routeros
/disk/add type=file file-path=pcie1/iscsi.img file-size=200M slot=file1
/disk/set file1 iscsi-export=yes
```

`file1` 的导出具有 IQN `iqn.2000-02.com.mikrotik:file1`（`/disk/print detail where slot=file1`）。

在 RouterOS 发起端上，使用目标的地址和 IQN 添加 `type=iscsi` 的磁盘：

```routeros
/disk/add type=iscsi iscsi-address=192.168.1.1 \
    iscsi-iqn=iqn.2000-02.com.mikrotik:file1
```

远程磁盘会出现在 `/disk/print` 中，名称为 `iscsi1`，`state="connected"`，可以像本地磁盘一样进行格式化和使用。

在 Linux 发起端（open-iscsi）上，发现目标并登录：

```bash
iscsiadm -m discovery -t sendtargets -p 192.168.1.1
iscsiadm -m node -T iqn.2000-02.com.mikrotik:file1 -p 192.168.1.1 --login
```
