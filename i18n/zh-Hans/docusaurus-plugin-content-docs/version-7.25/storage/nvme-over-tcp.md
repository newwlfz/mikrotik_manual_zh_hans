---
title: "NVMe over TCP"
description: 'NVMe over TCP enables network-attached NVMe storage access for both initiators and targets, with configurable IP addresses, ports, and host-based access control. Examples show mounting a disk from a RouterOS client to a server, including Linux client setup steps.'
tags:
  - 'nvme'
  - 'storage'
  - 'tcp'
source: https://manual.mikrotik.com/docs/7.25/storage/nvme-over-tcp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T08:14:39.054Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

:::info
此功能需要 [Storage](/docs/storage/nvme-over-tcp) 软件包。
:::

NVMe over TCP 允许在发起端（客户端）通过网络将存储作为 NVMe 块设备访问。在目标端（主机）上，该设备可以是 HDD/SSD/NVMe 驱动器，甚至可以是 RAID 阵列。

NVMe over TCP 服务器默认监听 TCP 端口 4420。

## 示例 {#examples}

### 挂载磁盘 {#mount-a-disk}

在本示例中，一台 RouterOS 设备用作存储服务器（**主机**），另一台 RouterOS 设备需要通过网络挂载存储设备（**客户端**）。

1. 在 **Host** 上执行以下命令：  

   ```ros
   /disk/set disk1 nvme-tcp-export=yes nvme-tcp-port=4420
   ```

2. 在 **Client** 上执行以下命令：  

   ```ros
   /disk/add type=nvme-tcp nvme-tcp-address=192.168.1.1 nvme-tcp-name=disk1
   ```

3. 您的 **客户端** 现在将看到一块磁盘，该磁盘实际上是使用 NVMe over TCP 通过网络挂载的。

#### Linux 客户端 {#linux-client}

在 Linux **客户端** 上，使用以下命令设置 NVMe over TCP。

1. 加载内核模块。  

    ```bash
    modprobe nvme_tcp
    ```

2. 发现现有的 NVMe over TCP 挂载。  

   ```bash
   nvme discover -t tcp -a 192.168.1.1 -s 4420
   ```

   ```routeros
   #OUTPUT:
   Discovery Log Number of Records 1, Generation counter 2
   =====Discovery Log Entry 0======
   trtype:  tcp
   adrfam:  ipv4
   subtype: nvme subsystem
   treq:    not specified, sq flow control disable supported
   portid:  4420
   trsvcid: 4420
   subnqn:  disk1
   traddr:  10.155.166.7
   sectype: none
   ```

3. 连接到该 NVMe over TCP 挂载。  

   ```bash
   nvme connect -t tcp -a 192.168.1.1 -s 4420 -n disk1
   ```

4. 此时块设备应该已经可用。  

   ```bash
   ls /dev/nvme*
   ```

    ```bash
    #OUTPUT:
    /dev/nvme0  /dev/nvme0n1  /dev/nvme-fabrics
    ```

5. 现在，你可以像使用 Linux **客户端**上的任何其他块设备一样使用已挂载的块设备。

如需断开已挂载的块设备：

```bash
nvme disconnect -d /dev/nvme0
```

### 将文件挂载为块设备 {#mount-a-file-as-a-block-device}

在本示例中，一台 RouterOS 设备用作存储服务器（**主机**），另一台 RouterOS 设备需要通过网络挂载存储设备（**客户端**）。

:::warning

当你不想将整块磁盘交给**客户端**，而是只想将磁盘容量的一部分提供给**客户端**时，这种设置很有用。与使用 NVMe over TCP 挂载磁盘（或分区）相比，挂载文件而非磁盘的性能更低。
:::

1. 在**主机**上使用以下命令创建一个将用作块设备的文件：  

   ```routeros
   /disk/add type=file file-path=disk1/BIGFILE.img file-size=10G slot=blockdevice1
   /disk/set blockdevice1 nvme-tcp-export=yes 
   ```

2. 在**客户端**上使用以下命令将该文件挂载为块设备：  

   ```routeros
   /disk/nvme-discover 192.168.1.1
   /disk/add nvme-tcp-address=192.168.1.1 nvme-tcp-name=blockdevice1 type=nvme-tcp
   /disk/format blockdevice1 file-system=ext4
   ```

3. 现在，**客户端**将看到一个名为 `blockdevice1` 的新磁盘，尽管在**服务器**上该存储设备实际上是一个文件。

:::tip

如果要在 Linux **客户端** 上挂载块设备，请参阅 [Linux 客户端](#linux-client) 小节。
:::

### 挂载 RAID 阵列 {#mount-a-raid-array}

在本示例中，一台 RouterOS 设备用作存储服务器（**Host**），另一台 RouterOS 设备（**Client**）需要通过网络挂载存储设备，同时还要提供数据冗余。

1. 在**主机**上配置 [RAID](/docs/raid)，例如：  

   ```routeros
   /disk/add raid-device-count=8 raid-type=6 slot=RAID6_array type=raid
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

2. 在 **Client** 上使用以下命令：

    ```ros
    /disk/add type=nvme-tcp nvme-tcp-address=192.168.1.1 nvme-tcp-name=RAID6_array
    ```

3. 你的 **客户端** 现在会看到单个磁盘，但它实际上是一个高度冗余的 RAID 阵列。

:::tip

如果要在 Linux **客户端** 上挂载块设备，请参阅 [Linux 客户端](#linux-client) 小节。
:::

:::danger

请勿在 Linux 客户端上挂载来自不同 RouterOS 设备的多个磁盘，并将其配置为软件 RAID（例如 mdadm）。尽管此类配置确实提供了一定的冗余，但仍可能出现异常延迟问题，甚至超时。建议在 RouterOS 上创建 RAID 阵列，然后将该 RAID 阵列作为块设备导出到 Linux 客户端。
:::
