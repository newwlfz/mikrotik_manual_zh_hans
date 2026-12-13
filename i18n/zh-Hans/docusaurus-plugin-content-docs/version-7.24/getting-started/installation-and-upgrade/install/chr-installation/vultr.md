---
title: "CHR：Vultr 安装"
description: "本页指导用户在 Vultr 上部署 MikroTik CHR：先搭建 SystemRescue 服务器，再使用 wget 和 dd 命令将 CHR 镜像写入磁盘，最后通过 SSH 连接并配置路由器。"
tags:
  - 'chr'
  - 'vultr'
source: https://manual.mikrotik.com/docs/7.24/getting-started/installation-and-upgrade/install/chr-installation/vultr
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "CHR：Vultr 安装"
translated_at: "2026-12-13T09:10:41.076Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Vultr 拥有[二十多个数据中心位置](https://www.vultr.com/features/datacenter-locations/)，您可以选择在这些位置部署 MikroTik CHR，以获得最佳的[吞吐量和延迟](https://nj-us-ping.vultr.com/)。  
按照以下步骤在 Vultr 上安装 MikroTik CHR。

## 步骤 1：在救援模式下部署服务器 {#step-1-deploy-a-server-in-rescue-mode}

在此步骤中，您将在 Vultr 上使用可引导的 Linux ISO SystemRescue 部署一台新服务器。

1. [部署](https://my.vultr.com/deploy/)一台新的 [Cloud Compute](https://www.vultr.com/products/cloud-compute/) 实例。
2. 选择最符合您需求且性能最佳的位置。您可以使用 Vultr 的[网络测试工具](https://nj-us-ping.vultr.com/)测试任意位置的吞吐量和延迟。
3. 在 **Server Image** 区域中选择 **ISO Library** 选项卡。
4. 选择 **SystemRescue x64**。
5. 根据您的需求选择具有[足够带宽配额](https://www.vultr.com/resources/faq/?query=bandwidth#bandwidthcalculation)的服务器规格。
6. 为服务器设置主机名和标签，然后单击 **Deploy Now**。

服务器部署完成后，继续执行下一步。

## 步骤 2：将 CHR 映像写入磁盘 {#step-2-write-the-chr-image-to-the-disk}

1. 在 Web 浏览器中，打开 [MikroTik 下载页面](https://mikrotik.com/download)。
2. 找到最新的 Stable RAW CHR 磁盘映像。Vultr 要求使用 **7.2.3 Stable** 或更高版本。
3. 右键单击软盘图标以复制 URL。现在不要下载该映像；后续步骤会将其下载到服务器。  
   ![](/img/0f950288ad223006.webp)
4. 在 [Vultr 客户门户](https://my.vultr.com/) 中，转到服务器的信息页面。
5. 连接到 [Web 控制台](https://www.vultr.com/docs/vultr-web-console-faq/)。  
   ![](/img/be07173a7c22c0f2.webp)
6. 在 Web 控制台中，使用“wget”将 CHR 映像下载到服务器。如果将下载 URL 复制到了剪贴板，可以通过 Web 控制台[将其发送到服务器](https://www.vultr.com/docs/vultr-web-console-faq/)。

   在以下示例中，将 x.x.x 替换为你的版本。

    ```bash
    # wget https://download.mikrotik.com/routeros/x.x.x/chr-x.x.x.img.zip
    ```

7. 解压下载的文件。

    ```bash
    # unzip chr-x.x.x.img.zip
    ```

8. 使用 dd 将 MikroTik CHR 镜像写入服务器磁盘。

    ```bash
    # dd if=chr-x.x.x.img of=/dev/vda
    ```

- - **if** 是上一步解压的镜像。
  - **of** 是服务器的磁盘：`/dev/vda`。

该过程需要几分钟；完成后继续下一步。

## 步骤 3：连接到 MikroTik CHR {#step-3-connect-to-mikrotik-chr}

1. 打开服务器的[设置页面](https://my.vultr.com/)。
2. 选择 **Custom ISO** 菜单，然后单击 **Remove ISO**。服务器将重启。
3. 连接到 [Web 控制台](https://www.vultr.com/docs/vultr-web-console-faq/)。
4. 以 admin 身份登录。由于未设置密码，请在提示符处按 <kbd>Enter</kbd>。
5. 查看软件许可，然后设置一个新的强密码。
6. 关闭 Web 控制台，然后在本地计算机上打开终端。
7. 以 admin 身份通过 SSH 登录服务器的 IP 地址。

   ```ros
   ssh admin@192.0.2.2
   ```

8. 输入上一步设置的强密码。

至此完成基本安装。请[加固您的 MikroTik CHR 路由器](/docs/getting-started/securing-your-router)，并参阅[文档](/docs/getting-started/first-time-configuration)以将服务器配置为生产用途。有关 Vultr 的 [VPC](https://docs.vultr.com/products/network/vpc) 和[防火墙](https://docs.vultr.com/vultr-firewall)功能，请访问 Vultr 网站。
