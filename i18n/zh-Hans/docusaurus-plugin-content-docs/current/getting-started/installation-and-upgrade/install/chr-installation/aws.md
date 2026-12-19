---
sidebar_key: "getting-started/installation-and-upgrade/install/chr-installation/aws"
sidebar_position: 1
title: "CHR：AWS 安装"
description: "在 Amazon Web Services（AWS）上部署 MikroTik CHR：通过 AWS Marketplace 使用密钥对启动并使用 SSH 登录，或将 raw 磁盘镜像导入为 AMI 并从中启动 EC2 实例。"
tags:
  - 'chr'
  - 'aws'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/install/chr-installation/aws
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T05:45:46.251Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "CHR：AWS 安装"
---

在 Amazon Web Services (AWS) 上部署 CHR 有两种方式：

- 从 AWS Marketplace 中的 MikroTik 商品列表启动。这是最快的方式：实例启动时即使用该商品列表的 RouterOS 版本，并使用 EC2 密钥对登录。
- 将 CHR 原始磁盘镜像导入为 Amazon Machine Image (AMI)，再基于它启动 EC2 实例。如需运行自选版本的 RouterOS，请使用这种方式。

两种方式启动的 CHR 均处于免费许可级别，该级别将每个接口的上传速度限制为 1 Mbit/s。付费级别和试用请参阅
[CHR licensing](/docs/getting-started/routeros-licensing/chr/chr-licensing)。

## 从 AWS Marketplace 启动 CHR {#launch-chr-from-the-aws-marketplace}

1. 打开 AWS Marketplace 上的 [MikroTik Cloud Hosted Router](https://aws.amazon.com/marketplace/pp/prodview-sf5gn6js6av54) 商品页面。

   ![The Cloud Hosted Router listing on AWS Marketplace, sold by MikroTik, with the View purchase options button](/img/bd151a512b104c79.webp)

2. 选择 **View purchase options** 并订阅 **Cloud Hosted Router**。
3. 在 EC2 控制台中，在路由器将运行的区域内创建密钥对并下载。使用该密钥对登录路由器。

   ![The EC2 Key pairs page with no key pairs and the Create key pair button](/img/f61b41039019cb94.webp)
   ![The Create key pair form with the name CHR_key_pair, the type ED25519 and the .pem format](/img/a3104753cde203d1.webp)
   ![The key pair CHR_key_pair in the list after it was created](/img/30494a081ab804db.webp)

4. 在商品页面上选择 **Launch**。选择启动方式、区域、实例类型、VPC 和子网。选择内存至少为 512 MiB 的实例类型，例如 t3.nano（系统要求请参阅 [CHR：安装](/docs/getting-started/installation-and-upgrade/install/chr-installation)）。创建或选择一个仅允许来自管理地址的 SSH（TCP 端口 22）的[安全组](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)。选择步骤 3 中的密钥对。

   ![The Launch Cloud Hosted Router form with One-click launch, the region, the instance type t3.nano, the VPC, the subnet, the security group CHR and the key pair CHR_key_pair](/img/8a12b75625afcb31.webp)

5. 选择 **Launch**。AWS 将启动实例，并显示包含其实例 ID 的摘要。

   ![The summary after the launch, with the instance ID, the AMI, the region, the instance type, the security group and the key pair](/img/ab4f67c9292629a5.webp)

实例需要公有 IP 地址或弹性 IP 地址，才能从互联网访问。请在 EC2 控制台的实例页面中查找该地址。

### 登录 Marketplace 实例 {#log-in-to-the-marketplace-instance}

使用密钥对的私钥，以 `admin` 身份通过 SSH 登录：

```bash
ssh -i /path/to/keypair.pem admin@INSTANCE_PUBLIC_IP
```

![A terminal with the ssh -i CHR_key_pair.pem admin command, the MikroTik banner and the RouterOS prompt of the instance](/img/12df9fdb0c36ffea.webp)

密钥对的公钥已安装为 `admin` 用户的 SSH 密钥，密钥对名称显示在 `/user/ssh-keys/print` 的 `INFO` 列中。对于已拥有 SSH 密钥的用户，SSH 服务器会拒绝密码登录（`/ip/ssh` 中的 `password-authentication=yes-if-no-key`），因此 SSH 仅接受该密钥对。

首次交互式登录时，RouterOS 会要求你更改密码：

```text
Change your password (Ctrl-C to skip)
```

:::warning
首次登录时为 `admin` 设置强密码，不要跳过密码更改。其他管理服务（WinBox、WebFig、API、Telnet 和 FTP）不使用该密钥对。在设置密码之前，请在 security 组中保持这些服务关闭，并使用 `/ip/service` 禁用不使用的服务
（参见 [保护你的路由器](/docs/getting-started/securing-your-router)）。
:::

实例通过 AWS DHCP 服务器从 `ether1` 获取地址（`/ip/dhcp-client/print`），RouterOS 将整个根卷用作磁盘。检查许可证级别：

```ros
/system/license/print
```

```text
  system-id: BtolBavES8B
      level: free
```

实例通过 DHCP 客户端的默认路由访问 MikroTik 升级服务器，因此无需进一步配置即可使用 `/system/package/update/check-for-updates`（参见
[升级](/docs/getting-started/installation-and-upgrade/upgrade)）。

## 将原始磁盘映像导入为 AMI {#import-the-raw-disk-image-as-an-ami}

### 前提条件 {#prerequisites}

- 拥有可使用 EC2、S3 和 VM Import/Export 服务的 AWS 账户。
- 已在计算机上安装并配置 [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)。
- 用于存放 CHR 磁盘镜像的 S3 存储桶。
- `vmimport` 服务角色。所需权限和信任策略请参阅 [AWS VM Import/Export 文档](https://docs.aws.amazon.com/vm-import/latest/userguide/vmimport-image-import.html)。

### 步骤 1：下载 CHR RAW 磁盘镜像 {#step-1-download-the-chr-raw-disk-image}

1. 打开 [MikroTik 下载页面](https://mikrotik.com/download/chr)中的 Cloud Hosted Router 部分。
2. 下载所需版本的 **RAW 磁盘**镜像（x86，`chr-<version>.img.zip`）。
3. 解压归档文件。其中包含镜像 `chr-<version>.img`。

### 步骤 2：将镜像上传到 S3 {#step-2-upload-the-image-to-s3}

将原始 `.img` 文件上传到你的 S3 存储桶：

```bash
aws s3 cp chr-x.x.x.img s3://YOUR-BUCKET-NAME/chr-x.x.x.img
```

将 `YOUR-BUCKET-NAME` 替换为 S3 存储桶的名称，将 `x.x.x` 替换为 RouterOS 版本。

### 步骤 3：创建导入清单 {#step-3-create-the-import-manifest}

创建一个 JSON 文件（例如 `containers.json`），用于描述要导入的磁盘镜像：

```json
{
  "Description": "MikroTik RouterOS CHR",
  "Format": "raw",
  "UserBucket": {
    "S3Bucket": "YOUR-BUCKET-NAME",
    "S3Key": "chr-x.x.x.img"
  }
}
```

### 步骤 4：导入快照 {#step-4-import-the-snapshot}

开始导入快照：

```bash
aws ec2 import-snapshot \
  --description "MikroTik RouterOS CHR" \
  --disk-container file://containers.json
```

输出中包含 `ImportTaskId`。使用该 ID 跟踪进度：

```bash
aws ec2 describe-import-snapshot-tasks \
  --import-task-ids import-snap-xxxxxxxxxxxxxxxxx
```

等待状态变为 `completed`。此时输出中包含 `SnapshotId`。

### 步骤 5：注册 AMI {#step-5-register-the-ami}

将导入的快照注册为 AMI：

```bash
aws ec2 register-image \
  --name "MikroTik RouterOS CHR" \
  --description "MikroTik RouterOS CHR" \
  --architecture x86_64 \
  --virtualization-type hvm \
  --ena-support \
  --root-device-name "/dev/sda1" \
  --block-device-mappings "[{\"DeviceName\": \"/dev/sda1\", \"Ebs\": { \"SnapshotId\": \"snap-xxxxxxxxxxxxxxxxx\"}}]"
```

将 `SnapshotId` 替换为上一步中的值。输出中包含一个 `ImageId`：这就是你的新 AMI。

### 步骤 6：启动 EC2 实例 {#step-6-launch-an-ec2-instance}

1. 打开 [EC2 控制台](https://console.aws.amazon.com/ec2/)。
2. 转到 **Images > AMIs** 并找到新的 CHR AMI。
3. 选择该 AMI 并选择 **Launch**。
4. 选择实例类型（例如测试时可使用 `t3.micro`）。
5. 配置网络、根据需要配置密钥对，并配置一个安全组，仅允许来自管理地址的 SSH（TCP 端口 22）和 WinBox（TCP 端口 8291）。
6. 启动实例。如果从互联网连接，请为其分配公有 IP 地址或弹性 IP 地址。

### 步骤 7：连接到 CHR {#step-7-connect-to-chr}

1. 通过 SSH 连接到实例的公网 IP 地址：

   ```bash
   ssh admin@INSTANCE_PUBLIC_IP
   ```

2. 首次登录时，设置强密码，然后按照
   [保护路由器](/docs/getting-started/securing-your-router)操作。
3. 继续配置。后续步骤请参阅
   [首次配置](/docs/getting-started/first-time-configuration)。
