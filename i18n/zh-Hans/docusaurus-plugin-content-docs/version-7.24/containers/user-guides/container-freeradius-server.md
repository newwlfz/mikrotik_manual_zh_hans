---
title: "Container - freeradius 服务器"
description: "本页介绍 MikroTik RouterOS 中的 Container 功能，用于在路由器内运行 RADIUS 等服务器，并详细说明部署 FreeRADIUS 服务器时的设置步骤，包括启用 Container 模式、配置网络以及拉取镜像。"
tags:
  - 'radius'
  - 'container'
  - 'freeradius'
source: https://manual.mikrotik.com/docs/7.24/containers/user-guides/container-freeradius-server
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "Container - freeradius 服务器"
translated_at: "2026-12-13T05:17:48.459Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

## 简介 {#introduction}

将 Container 功能引入 RouterOS 后，就可以在路由器内部运行各类服务器，以完成各种任务。对于希望减少网络中设备数量的用户而言，这一点尤为重要。与其在单独的设备或机器上运行服务器，为何不在路由器内部运行呢？

[Radius](/docs/authentication-authorization-accounting/radius) 是 Remote Authentication Dial-In User Service 的缩写。RouterOS 具有 RADIUS 客户端功能，可为 HotSpot、[PPP](/docs/mobile-networking/ppp)、[PPPoE](/docs/virtual-private-networks/pppoe)、[PPTP](/docs/virtual-private-networks/pptp)、[L2TP](/docs/virtual-private-networks/l2tp) 和 ISDN 连接进行认证。简而言之，该功能允许将 RouterOS 连接到 RADIUS 服务器，然后利用该服务器中的用户数据库进行客户端认证。

在示例中，将演示 **[freeradius/freeradius-server](https://hub.docker.com/r/freeradius/freeradius-server/tags)** 镜像的安装。

## 摘要 {#summary}

**子菜单：** `/container`

***注意**：* 必须安装 **container** 软件包。

在开始配置之前，请务必阅读我们的 [container](/docs/user-guides) 指南。请务必查看[免责声明](/docs/user-guides#disclaimer)和[要求](/docs/user-guides#requirements)部分，以了解所有风险以及您可能需要执行的必要步骤。

在本指南发布时，该镜像**仅**适用于 Linux/**amd64** 操作系统/架构（可供 CHR 和 x86 设备使用）。对于 arm64 设备，您需要从 [FreeRADIUS 源代码](https://github.com/FreeRADIUS/freeradius-server)构建自己的 container。对于 arm64 和 arm32 设备，您也可以使用 **[freeradius/freeradius-server-dev](https://hub.docker.com/r/freeradius/freeradius-dev)** 镜像，**风险自负**（因为它是该镜像的“实验/开发”版本）。

如需在 [Virtual Box](https://www.virtualbox.org/) 中设置 CHR，请参阅我们的 [YouTube 教程](https://www.youtube.com/watch?v=oHXkaHkSVVo)，或观看[制作你自己的 x86 路由器](https://www.youtube.com/watch?v=JpccW9tYOkQ)。

:::warning
本指南仅演示一个基础示例！测试均在本地环境中进行！本指南仅用于 RADIUS 的“测试”目的！并非所有“freeradius”功能都经过了测试！
:::

## 配置 {#configuration}

### Container 模式 {#container-mode}

启用 Container 模式：

```ros
/system/device-mode/update container=yes
```

在 X86 上使用 Container 时，需要通过冷重启确认 Device-mode。

### 网络 {#networking}

为 Container 添加 veth 接口：

```ros
/interface/veth/add name=veth3 address=172.17.0.2/24 gateway=172.17.0.1
```

为 Container 创建网桥，为其分配 IP 网段，并将 veth 添加到网桥：

```ros
/interface/bridge/add name=dockerfreeradius
/ip/address/add address=172.17.0.1/24 interface=dockerfreeradius
/interface/bridge/port/add bridge=dockerfreeradius interface=veth3
```

如有需要，为出站流量设置 NAT：

```ros
/ip/firewall/nat/add chain=srcnat action=masquerade src-address=172.17.0.0/24
```

### 获取镜像 {#getting-image}

为简化配置，我们将从外部库获取镜像，但也可以通过 [.tar](/docs/user-guides#option-b-import-image-from-pc) 文件导入。

确保已相应设置“Registry URL”，限制 RAM 使用量（如有必要），并为镜像设置一个目录：

```ros
/container/config/set registry-url=https://registry-1.docker.io tmpdir=pull
```

使用以下命令拉取镜像：

```ros
/container/add remote-image=freeradius/freeradius-server:latest interface=veth3 root-dir=freeradius logging=yes cmd="-X"
```

其中 `cmd="-X"` 用于启用调试日志记录（依据“freeradius”文档）。

运行该命令后，RouterOS 应开始“extracting”软件包。在“File System”中查看新建的文件夹，并使用命令 `/container/print` 监控 Container 状态。

### 启动 Container {#starting-the-container}

确认 Container 已添加，且在使用 `/container/print` 后状态已变为 `status=stopped`，即可启动它：

```ros
/container/start 0
```

### 修改服务器的配置文件 {#altering-the-servers-configuration-files}

要访问服务器的配置文件（**clients.conf** 和 **authorize**），需要使用 SFTP（通过 SSH 传输文件）协议，因此请确保已启用 SSH [服务](/docs/system-information-and-utilities/services)。

打开命令行终端（Windows 用户请以管理员身份打开“CMD”，Linux 用户请打开“Linux Shell 或命令行终端”），并进入要下载配置文件的目录。例如，进入“桌面”上的“radius”文件夹：

```powershell
C:\WINDOWS\system32>cd C:\Users\Administrator\Desktop\radius
 
C:\Users\Administrator\Desktop\radius>
```

通过 SFTP 连接设备的 IP 地址：

```powershell
C:\Users\Administrator\Desktop\radius>sftp admin@10.55.8.53
admin@10.55.8.53's password:
Connected to 10.55.8.53.
sftp>
```

进入服务器的配置文件所在文件夹（使用 `dir` 或 `ls` 命令查看当前文件夹的内容，使用 `cd` 命令进入所选文件夹）。

第一个文件“clients.conf”用于定义 RADIUS 客户端。根据“freeradius”文档，它应位于 `/etc/freeradius` 目录下……因此，请进入该目录，并使用 `get` 命令下载它：

```powershell
sftp> dir
freeradius          pub                     pull                    skins                   
sftp> cd freeradius/etc/freeradius
sftp> dir
README.rst          certs               clients.conf        dictionary          experimental.conf   hints               
huntgroups          mods-available      mods-config         mods-enabled        panic.gdb           policy.d            
proxy.conf          radiusd.conf        sites-available     sites-enabled       templates.conf      trigger.conf        
users
sftp> get clients.conf
Fetching /freeradius/etc/freeradius/clients.conf to clients.conf
/freeradius/etc/freeradius/clients.conf                                               100% 8323     1.2MB/s   00:00
```

使用你常用的文本编辑器（Notepad 或任何其他编辑器）打开“**clients.conf**”。你可以查看该文件，了解其中可用的所有选项（此外，请参阅 [freeradius.org](https://wiki.freeradius.org/config/Configuration-files)）。本示例展示的是基本配置，因此直接用下面列出的内容覆盖整个文件：

```text
client new {
    ipaddr = 0.0.0.0/0
    secret = client_password
}
```

其中指明 RADIUS 客户端可以使用任意 IP 地址连接（**ipaddr=0.0.0.0/0** 即可确保这一点，如有需要，你也可以将其改为 RADIUS 客户端的实际 IP 地址/掩码），且密钥为“client\_password”（可改为任意其他密钥）。

保存该文件或覆盖它。

第二个文件“authorize”用于设置用户。根据“freeradius”文档，它应位于 `/etc/freeradius/mods-config/files` 下。进入该目录并 `get` 该文件：

```powershell
sftp> dir
freeradius          pub                     pull                    skins                    
sftp> cd freeradius/etc/freeradius/mods-config/files
sftp> dir
accounting  authorize   dhcp        pre-proxy
sftp> get authorize
Fetching /freeradius/etc/freeradius/mods-config/files/authorize to authorize
/freeradius/etc/freeradius/mods-config/files/authorize                                100% 6594     1.1MB/s   00:00
```

使用首选文本编辑器（notepad 或任意其他编辑器）打开“**authorize**”。本示例展示的是基本设置，因此只需取消注释（删除“#”符号）下面所示的行（其余配置/各行保持不变）：

```text
bob	Cleartext-Password := "hello"
```

这会创建用户名“bob”，并将密码设置为“hello”（可更改用户名和密码）。

Save the file/overwrite it.

使用 `put` 命令将这两个文件重新上传，以覆盖默认文件：

```powershell
sftp> dir
freeradius          pub                     pull                    skins      
sftp> cd freeradius/etc/freeradius
sftp> dir
README.rst          certs               clients.conf        dictionary          experimental.conf   hints               
huntgroups          mods-available      mods-config         mods-enabled        panic.gdb           policy.d            
proxy.conf          radiusd.conf        sites-available     sites-enabled       templates.conf      trigger.conf        
users
sftp> put clients.conf
Uploading clients.conf to /freeradius/etc/freeradius/clients.conf
clients.conf                                                                          100%   67    22.3KB/s   00:00
sftp> cd mods-config/files
sftp> dir
accounting  authorize   dhcp        pre-proxy
sftp> put authorize
Uploading authorize to /freeradius/etc/freeradius/mods-config/files/authorize
authorize                                                                             100% 6626     1.6MB/s   00:00
```

重启 Container：

```ros
/container/stop 0
/container/start 0
```

请确保等待 Container 停止（使用 `/container/print` 命令后应显示 `status=stopped`）后再重新启动它。

## 结果验证 {#result-verification}

在 RouterOS 中，添加新的 RADIUS 客户端配置：

```ros
/radius/add service=login address=172.17.0.2 secret="client_password"
```

其中 `address` 是 veth3 接口的 IP 地址，`secret` 是在 **clients.conf** 文件中配置的密钥，`service` 是希望使用的允许服务。

通过以下命令允许 RADIUS 用户使用“login”：

```ros
/user/aaa/set use-radius=yes
```

已为 RADIUS 允许“login”服务，可通过 ssh/winbox/webfig 连接进行测试。进行 SSH 测试时，请执行以下命令（需指定设备的管理 IP，然后输入 bob 的密码“hello”）：

```ros
/system/ssh 10.55.8.53 user=bob
```

You should be able to verify that the terminal user changed from "admin@MikroTik" to "bob@MikroTik":

```ros
[admin@MikroTik] > /system/ssh 10.55.8.53 user=bob
password:hello                                                                                                                                                                 
 

  MMM      MMM       KKK                          TTTTTTTTTTT      KKK
  MMMM    MMMM       KKK                          TTTTTTTTTTT      KKK
  MMM MMMM MMM  III  KKK  KKK  RRRRRR     OOOOOO      TTT     III  KKK  KKK
  MMM  MM  MMM  III  KKKKK     RRR  RRR  OOO  OOO     TTT     III  KKKKK
  MMM      MMM  III  KKK KKK   RRRRRR    OOO  OOO     TTT     III  KKK KKK
  MMM      MMM  III  KKK  KKK  RRR  RRR   OOOOOO      TTT     III  KKK  KKK

  MikroTik RouterOS 7.8alpha173 (c) 1999-2023       https://www.mikrotik.com/

Press F1 for help
  
[bob@MikroTik] > 
```

如果执行命令 `/user/active/print`：

```ros
/user/active/print
Flags: R - RADIUS
Columns: WHEN, NAME, ADDRESS, VIA
#   WHEN                  NAME   ADDRESS     VIA    
0   2023-02-16 16:31:21  admin  xx.xx.xx.xx  winbox 
1   2023-02-16 16:38:46  admin  xx.xx.xx.xx  console
2 R 2023-02-16 16:38:53  bob    10.55.8.53  ssh  
```

即可确认新用户“bob”处于“active”状态，并分配了标志“R”，表示该用户是 RADIUS 用户。
