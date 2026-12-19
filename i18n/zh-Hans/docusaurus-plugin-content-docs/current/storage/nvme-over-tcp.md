---
sidebar_key: "storage/nvme-over-tcp"
sidebar_position: 6
title: "NVMe over TCP"
description: 'NVMe over TCP enables network-attached NVMe storage access for both initiators and targets, with configurable IP addresses, ports, and host-based access control. Examples show mounting a disk from a RouterOS client to a server, including Linux client setup steps.'
tags:
  - 'nvme'
  - 'storage'
  - 'tcp'
source: https://manual.mikrotik.com/docs/storage/nvme-over-tcp
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T10:15:06.164Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

:::info
该功能需要 `rose-storage` 软件包；详情请参阅 [Storage](/docs/storage)。
:::

NVMe over TCP 允许在发起端（客户端）侧通过网络将存储作为 NVMe 块设备访问。在目标端（主机）侧，该设备可以是 HDD/SSD/NVMe 驱动器、文件或 RAID 阵列。

在目标端，`nvme-tcp-server-port`（默认 `4420`）设置 TCP 端口，`nvme-tcp-server-nqn` 显示导出的 NQN，默认为 `nqn.2000-02.com.mikrotik:<slot>`。在客户端，`nvme-tcp-address`、`nvme-tcp-port` 和 `nvme-tcp-nqn` 用于选择导出项。远程磁盘在 RouterOS 客户端上显示为 `nvme-tcp1`、`nvme-tcp2` 等，连接后其 `state="live"`。

## 示例 {#examples}

### 挂载磁盘 {#mount-a-disk}

在此示例中，一台 RouterOS 设备用作存储服务器（**Host**），另一台 RouterOS 设备通过网络挂载该存储（**Client**）。

1. 在 **Host** 上导出磁盘：

   ```routeros
   /disk/set disk1 nvme-tcp-export=yes
   ```

2. 在 **Client** 上添加远程磁盘。`/disk/nvme-discover 192.168.1.1` 会列出主机导出的 NQN：

   ```routeros
   /disk/add type=nvme-tcp nvme-tcp-address=192.168.1.1 \
       nvme-tcp-nqn=nqn.2000-02.com.mikrotik:disk1
   ```

3. **Client** 现在拥有一个磁盘 `nvme-tcp1`，该磁盘通过 NVMe over TCP 挂载到网络。

#### Linux 客户端 {#linux-client}

使用以下命令在 Linux **客户端**（nvme-cli）上配置 NVMe over TCP。

1. 加载内核模块：

   ```bash
   modprobe nvme_tcp
   ```

2. 发现主机的导出项。在以下输出中，主机导出一个名为 `file2` 的文件磁盘：

   ```bash
   nvme discover -t tcp -a 192.168.1.1 -s 4420
   ```

   ```text
   Discovery Log Number of Records 1, Generation counter 5
   =====Discovery Log Entry 0======
   trtype:  tcp
   adrfam:  ipv4
   subtype: nvme subsystem
   treq:    not specified, sq flow control disable supported
   portid:  4420
   trsvcid: 4420
   subnqn:  nqn.2000-02.com.mikrotik:file2
   traddr:  10.0.2.15
   eflags:  none
   sectype: none
   ```

3. 连接到导出项：

   ```bash
   nvme connect -t tcp -a 192.168.1.1 -s 4420 -n nqn.2000-02.com.mikrotik:disk1
   ```

4. 新的 NVMe 块设备现已可用，例如 `/dev/nvme0n1`；编号取决于客户端已有的 NVMe 设备：

   ```bash
   ls /dev/nvme*
   ```

5. 现在可以像使用 Linux **Client** 上的任何其他块设备一样使用该块设备。

断开块设备的连接：

```bash
nvme disconnect -n nqn.2000-02.com.mikrotik:disk1
```

### 将文件挂载为块设备 {#mount-a-file-as-a-block-device}

在此示例中，一台 RouterOS 设备用作存储服务器（**Host**），另一台 RouterOS 设备通过网络挂载该存储（**Client**）。

:::note
使用文件时，可以只将磁盘的一部分（而不是整块磁盘）分配给 **Client**。挂载文件的性能低于使用 NVMe over TCP 挂载磁盘（或分区）。
:::

1. 在 **Host** 上创建用作块设备的文件，并将其导出：

   ```routeros
   /disk/add type=file file-path=disk1/BIGFILE.img file-size=10G \
       slot=blockdevice1
   /disk/set blockdevice1 nvme-tcp-export=yes
   ```

2. 在 **Client** 上添加远程磁盘并对其进行格式化：

   ```routeros
   /disk/nvme-discover 192.168.1.1
   /disk/add type=nvme-tcp nvme-tcp-address=192.168.1.1 \
       nvme-tcp-nqn=nqn.2000-02.com.mikrotik:blockdevice1
   /disk/format nvme-tcp1 file-system=ext4
   ```

3. **Client** 现在有一块新磁盘 `nvme-tcp1`，尽管在 **Host** 上该存储设备是一个文件。

:::tip
要在 Linux **Client** 上挂载块设备，请参阅 [Linux 客户端](/docs/storage/nvme-over-tcp#linux-client) 一节。
:::

### 挂载 RAID 阵列 {#mount-a-raid-array}

在此示例中，**Host** 导出 [RAID](/docs/storage/docs/storage/raid) 阵列，因此 **Client** 会获得一块具有数据冗余的磁盘。

1. 在 **Host** 上设置 RAID 阵列并将其导出，例如：

   ```routeros
   /disk/add type=raid slot=RAID6_array raid-type=6 raid-device-count=8
   /disk/set disk1 raid-master=RAID6_array raid-role=0
   /disk/set disk2 raid-master=RAID6_array raid-role=1
   /disk/set disk3 raid-master=RAID6_array raid-role=2
   /disk/set disk4 raid-master=RAID6_array raid-role=3
   /disk/set disk5 raid-master=RAID6_array raid-role=4
   /disk/set disk6 raid-master=RAID6_array raid-role=5
   /disk/set disk7 raid-master=RAID6_array raid-role=6
   /disk/set disk8 raid-master=RAID6_array raid-role=7
   /disk/set RAID6_array nvme-tcp-export=yes
   ```

2. 在 **Client** 上添加远程磁盘：

   ```routeros
   /disk/add type=nvme-tcp nvme-tcp-address=192.168.1.1 \
       nvme-tcp-nqn=nqn.2000-02.com.mikrotik:RAID6_array
   ```

3. 现在，**Client** 看到的是一块磁盘，该磁盘是 **Host** 上的 RAID 阵列。

:::tip
要在 Linux **客户端**上挂载块设备，请参阅 [Linux 客户端](/docs/storage/nvme-over-tcp#linux-client) 一节。
:::

:::danger
不要在 Linux 客户端上挂载来自不同 RouterOS 设备的多个磁盘并将其组成软件 RAID 配置（例如 mdadm）。虽然此类配置确实提供一定的冗余，但可能出现延迟异常甚至超时。请改为在 RouterOS 设备上创建 RAID 阵列，并将该 RAID 阵列作为块设备导出到 Linux 客户端。
:::

## 限制对导出的访问 {#limit-access-to-an-export}

导出磁盘上的 `nvme-tcp-server-allow-host-name` 将其限制为仅允许具有该主机名的客户端访问。客户端通过 `nvme-tcp-host-name` 发送其主机名，默认为 `MikroTik`：

```routeros
# On the host:
/disk/set disk1 nvme-tcp-server-allow-host-name=backup-client
# On the client:
/disk/set nvme-tcp1 nvme-tcp-host-name=backup-client
```

A client with another host name cannot use the disk; its `state` shows `I/O error`. For authentication with a secret, see `nvme-tcp-server-password` and `nvme-tcp-server-secret` in the [`/disk`](/docs/cli-reference/disk) reference.
