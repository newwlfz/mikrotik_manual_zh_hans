---
sidebar_key: "getting-started/installation-and-upgrade/install/chr-installation/vultr"
sidebar_position: 8
title: "CHR：Vultr 安装"
description: "在 Vultr 云服务器上安装 MikroTik CHR：使用 SystemRescue ISO 部署服务器，通过 wget、unzip 和 dd 将 CHR raw 磁盘镜像写入服务器磁盘，移除 ISO，设置 admin 密码，然后通过 SSH 连接。"
tags:
  - 'chr'
  - 'vultr'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/chr-installation/vultr
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CHR：Vultr 安装"
---

Vultr 拥有超过[二十多个数据中心位置](https://www.vultr.com/features/datacenter-locations/)，可在其中部署 MikroTik CHR。要安装 CHR，请部署一台从 SystemRescue ISO 启动的服务器，将 CHR raw 磁盘镜像写入其磁盘，然后从该磁盘启动服务器。

## 步骤 1：在救援模式下部署服务器 {#step-1-deploy-a-server-in-rescue-mode}

使用 SystemRescue（可启动的 Linux ISO）在 Vultr 上部署新服务器：

1. [部署](https://my.vultr.com/deploy/)新的
   [Cloud Compute](https://www.vultr.com/products/cloud-compute/) 实例。
2. 选择满足需求且性能最佳的位置。Vultr 的
   [网络测速工具](https://nj-us-ping.vultr.com/)可测试各位置的吞吐量和延迟。
3. 在 **Server Image** 部分选择 **ISO Library** 选项卡。
4. 选择 **SystemRescue x64**。
5. 选择具有[足够带宽配额](https://www.vultr.com/resources/faq/?query=bandwidth#bandwidthcalculation)的服务器规格以满足需求。
6. 为服务器设置主机名和标签，然后选择 **Deploy Now**。

服务器部署完成后，继续执行下一步。

## 步骤 2：将 CHR 映像写入磁盘 {#step-2-write-the-chr-image-to-the-disk}

1. 在 [Vultr 客户门户](https://my.vultr.com/) 中打开服务器的信息页面。
2. 连接到[网页控制台](https://docs.vultr.com/vultr-web-console-faq)。

   ![The View Console button among the server controls in the Vultr customer portal](/img/be07173a7c22c0f2.webp)

3. 在网页控制台中，使用 `wget` 将 CHR 原始磁盘镜像下载到服务器。将 `VERSION` 设置为所需的 RouterOS 版本（参见 [MikroTik 下载页面](https://mikrotik.com/download/chr)）。要粘贴命令，请使用网页控制台的剪贴板功能。

   ```bash
   VERSION=7.x.y
   wget https://download.mikrotik.com/routeros/$VERSION/chr-$VERSION.img.zip
   ```

4. 解压下载的文件：

   ```bash
   unzip chr-$VERSION.img.zip
   ```

5. 使用 `dd` 将 CHR 镜像写入服务器的磁盘 `/dev/vda`：

   ```bash
   dd if=chr-$VERSION.img of=/dev/vda bs=1M
   sync
   ```

   `if` 是你在上一步中解压的镜像，`of` 是服务器的磁盘。

写入镜像需要几分钟。待 `dd` 完成后继续。

## 第 3 步：连接到 CHR {#step-3-connect-to-chr}

1. 打开服务器的[设置页面](https://my.vultr.com/)。
2. 选择 **Custom ISO** 菜单，然后选择 **Remove ISO**。服务器将重启并启动 CHR。
3. 连接到 Web 控制台。
4. 以 `admin` 身份登录。没有密码：在密码提示符处按 <kbd>Enter</kbd>。
5. 如有需要，可查看软件许可证，然后在 RouterOS 要求时设置一个新的强密码。
6. 关闭 Web 控制台，然后在你的计算机上打开终端。
7. 以 `admin` 身份通过 SSH 连接到服务器的 IP 地址，例如：

   ```bash
   ssh admin@192.0.2.2
   ```

8. 输入在步骤 5 中设置的密码。

基本安装已完成。请[保护路由器](/docs/getting-started/securing-your-router)，并参阅[首次配置](/docs/getting-started/first-time-configuration)以完成生产环境配置。Vultr 还提供 [VPC 网络](https://docs.vultr.com/products/network/vpc-networks)和[防火墙组](https://docs.vultr.com/products/network/firewall-groups)。
