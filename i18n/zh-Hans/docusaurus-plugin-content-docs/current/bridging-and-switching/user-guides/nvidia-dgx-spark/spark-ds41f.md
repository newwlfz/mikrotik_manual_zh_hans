---
sidebar_key: "bridging-and-switching/user-guides/nvidia-dgx-spark/spark-ds41f"
sidebar_position: 2
title: "更快的 DeepSeek V4.1 Flash，搭配 spark-ds41f"
description: "在四台连接到 MikroTik 交换机的 NVIDIA DGX Spark 设备上更快运行 DeepSeek V4.1 Flash，并搭配开源 spark-ds41f 模型服务器。"
tags:
  - 'roce'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/spark-ds41f
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T15:14:54.193Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
sidebar_label: "更快的 DeepSeek V4.1 Flash，搭配 spark-ds41f"
---

[spark-ds41f](https://github.com/christopherowen/spark-ds41f) 是一个开源项目，针对 DGX Spark 设备上的 DeepSeek V4.1 Flash 对 vLLM 进行调优：自带 GPU 内核、更大的提示词批次，并在每台设备端口的两个接口上通过 RDMA 交换数据。在同样的四台设备和交换机上，它读取长提示词的速度比 [DeepSeek V4.1 Flash 实战指南](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash) 中的服务器快 2.5 至 3 倍，生成文本的速度约快五分之一。它适合希望充分发挥设备性能、并能接受更复杂配置的团队：

- **没有现成镜像：** 需在 1 号设备上从源码构建镜像，再复制到其他设备。构建过程会从 GitHub、PyPI、NVIDIA 和 download.pytorch.org 下载固定版本的组件。
- **每台设备都要改动：** 四台设备上使用同一个用户账户，并配置免密码 SSH 和 `sudo`，且设备启动时不进入桌面会话。
- **发布频繁：** 该项目每隔几天就会发布新版本。本页使用版本 1122（commit `945d95d0`）。若使用其他版本，请查看其安装指南了解变更。

项目的[安装指南](https://github.com/christopherowen/spark-ds41f/blob/main/docs/setup.md) 介绍了每个阶段、如何检查以及如何撤销。请结合本页给出的选择项按指南操作。

## 所需条件 {#what-you-need}

四台设备、交换机以及[操作演练](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash#what-you-need)中的网络设置。这些设备沿用 [CRS504](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#connect-four-units-to-a-crs504-at-100-gbits) 或 [CRS804](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#connect-four-units-to-a-crs804-at-200-gbits-with-pfc) 示例中的网络配置。

spark-ds41f 从 CRS804 中获益最多。在 200 Gbit/s 下，它读取长提示的速度比 100 Gbit/s 时快约 13%；通过交换机，它可达到该项目公布的四台设备使用直连电缆时的速度。读取提示时，每台设备会同时向所有其他设备发送数据；CRS804 示例中的 PFC 和 ECN 设置可承载这些突发流量而不丢包。[spark-ds41f 的速度](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/spark-ds41f#speed-with-spark-ds41f)包含测量结果。

## 为交换机配置 spark-ds41f {#configure-spark-ds41f-for-the-switch}

该项目将交换机上的四台设备称为 `tp4-switched` 形态。在 1 号设备上，于项目文件夹 `~/projects/spark-ds41f` 中的 `config/nodes-switched.local.json` 里描述各设备。将每台设备端口的两个接口都按 rail 列出，每个 rail 位于各自的子网中，如本页地址表所示。将 `ssh_user` 设置为你在全部四台设备上使用的账户，将 `management_ip` 设置为每台设备在办公网络中的地址，并将 `roce_gid_index` 设置为 `show_gids` 输出的 RoCE v2 IPv4 索引：

```json
{
  "schema_version": 1,
  "ssh_user": "spark",
  "nodes": [
    {"name": "spark1", "rank": 0, "head": true, "management_ip": "192.168.88.21",
     "management_interface": "enP7s7", "roce_gid_index": 3,
     "roce_hcas": ["rocep1s0f0", "roceP2p1s0f0"],
     "roce_subnets": {"rocep1s0f0": "192.168.100.0/24", "roceP2p1s0f0": "192.168.101.0/24"}},
    {"name": "spark2", "rank": 1, "head": false, "management_ip": "192.168.88.22",
     "management_interface": "enP7s7", "roce_gid_index": 3,
     "roce_hcas": ["rocep1s0f0", "roceP2p1s0f0"],
     "roce_subnets": {"rocep1s0f0": "192.168.100.0/24", "roceP2p1s0f0": "192.168.101.0/24"}},
    {"name": "spark3", "rank": 2, "head": false, "management_ip": "192.168.88.23",
     "management_interface": "enP7s7", "roce_gid_index": 3,
     "roce_hcas": ["rocep1s0f0", "roceP2p1s0f0"],
     "roce_subnets": {"rocep1s0f0": "192.168.100.0/24", "roceP2p1s0f0": "192.168.101.0/24"}},
    {"name": "spark4", "rank": 3, "head": false, "management_ip": "192.168.88.24",
     "management_interface": "enP7s7", "roce_gid_index": 3,
     "roce_hcas": ["rocep1s0f0", "roceP2p1s0f0"],
     "roce_subnets": {"rocep1s0f0": "192.168.100.0/24", "roceP2p1s0f0": "192.168.101.0/24"}}
  ]
}
```

项目通过每个单元的 `name` 连接到各单元，并从单元 1 通过 SSH 连接。在单元 1 上，将这些名称添加到 `~/.ssh/config`，并检查每个名称都能免密登录，包括单元 1：

```bash
cat >> ~/.ssh/config <<'EOF'
Host spark1
  HostName 192.168.88.21
Host spark2
  HostName 192.168.88.22
Host spark3
  HostName 192.168.88.23
Host spark4
  HostName 192.168.88.24
EOF
for h in spark1 spark2 spark3 spark4; do ssh $h hostname; done
```

项目的配方用 IP 流量类别 106（DSCP 26）标记其 RDMA 流量，该类别是 CRS804 示例保持无损的类别。CRS504 示例无需为此做任何更改。

项目在具有 64 KiB 内存页和自有 memory-saver 模块的内核上验证其交换形态（指南第 2 阶段）。在 DGX OS 原版内核上，从 overlay 启动相同的形态。该 overlay 还省略了模型的第二个受引导变体，该变体需要来自受限仓库的文件。将其保存为 `config/switch-4k.local.json`：

```json
{
  "notes": "tp4-switched on the stock 4 KiB kernel, without the steered second model",
  "extends": {"config": "config/cluster.json", "shape": "tp4-switched"},
  "set": {"host": {"kernel": {"release": "7.0.0-1025-nvidia", "page_size": 4096, "memory_saver_required": false}}},
  "unset": ["glp"]
}
```

将 `release` 设置为你的单元上 `uname -r` 打印出的内核。

服务器在没有 API 密钥的情况下也会应答。若要强制要求演练所用的密钥，请再添加一个 overlay。其服务器在 `/health` 处检查就绪状态，因为此时 `/v1/models` 需要密钥：

```bash
cd ~/projects/spark-ds41f
umask 077
cat > config/endpoint.local.json <<EOF
{
  "extends": {"config": "config/switch-4k.local.json"},
  "set": {
    "environment": {"VLLM_API_KEY": "$(cat ~/dgx-spark.key)"},
    "deployment": {"ready_url": "http://127.0.0.1:8000/health"}
  }
}
EOF
```

项目会在每台设备上读取这些文件。请将它们复制到其他设备上的同一文件夹：

```bash
for u in 192.168.100.22 192.168.100.23 192.168.100.24; do
  ssh $u mkdir -p projects/spark-ds41f/config
  scp config/nodes-switched.local.json config/switch-4k.local.json \
      config/endpoint.local.json $u:projects/spark-ds41f/config/
done
```

项目指南的第 5 阶段会再次下载模型，每台设备上达 476 GiB。如果各设备上已有演练所用的副本，请改为将其文件链接到项目所用的缓存中。模型文件是相同的；项目期望它们位于锁定的修订版本下。请在每台设备上运行：

```bash
SRC=/opt/models/DeepSeek-V4.1-Flash-1017
REV=1bae0e1088993b9b82de08f59de5be5a34e42170
HUB=~/.cache/huggingface/hub/models--deepseek-ai--DeepSeek-V4.1-Flash-1017
mkdir -p $HUB/snapshots/$REV $HUB/refs
echo -n $REV > $HUB/refs/main
cd $SRC
find . -type d -not -path "./.cache*" -exec mkdir -p "$HUB/snapshots/$REV/{}" \;
find . -type f -not -path "./.cache/*" -not -name chat_template.jinja \
    -exec ln {} "$HUB/snapshots/$REV/{}" \;
```

这些链接不占用磁盘空间。它们要求模型文件夹与主文件夹位于同一文件系统上，在 DGX OS 上即是如此。

按照 [保持服务器运行](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash#keep-the-server-running) 中的说明停止演练服务器，然后在单元 1 上启动此服务器：

```bash
cd ~/projects/spark-ds41f
bin/spark --cluster-config config/endpoint.local.json cluster start --apply
```

该命令会先检查各单元，如果检查失败则不会启动。`bin/spark doctor` 会输出一条命令，用于修复每个未通过的检查项。首次启动会编译项目的 GPU 代码，大约需要 20 分钟。后续启动大约需要 2 分钟。要停止服务器，请使用 `cluster stop --apply` 运行同一命令。

服务器在同一地址和端口上响应，并使用相同的模型名称和密钥。Pi 等客户端无需更改即可工作。服务器还接受 `medium` 和 `minimal` 两种思考强度。

## 使用 spark-ds41f 时的速度 {#speed-with-spark-ds41f}

以下示例在 CRS504 和 CRS804 上使用与演练的[结果](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash#example-results)相同的测试：

| | 演练服务器 | spark-ds41f |
| :-- | --: | --: |
| 每用户速度，1 / 2 / 4 / 8 个用户 | 75–80 / 56–58 / 40 / 26 tok/s | 97–99 / 70–71 / 47–49 / 32–33 tok/s |
| 首个 token，1 至 8 个用户 | 0.3–1.1 s | 0.24–0.41 s |
| 提示词读取 | 3,400 tok/s | 100 Gbit/s 时 9,000–9,250 tok/s，200 Gbit/s 时 10,000–10,500 tok/s |
| 新的 125,000 token 提示词的首个 token | 38 s | 12–14 s |
| 单用户工作会话，完整回答，中位数，思考开启 / 关闭 | 18–19 s / 4–7 s | 13 s / 3.5–3.7 s |
| 工作会话，首个 token，首轮 / 后续轮次 | 9–10 s / 1.0 s | 3.5–6 s / 0.5–0.6 s |
| 同时处理两个 130,000 至 240,000 token 的新提示词，首个 token | 2 至 3.5 分钟 | 15 至 51 s |
| 服务器读取时其他用户的速度 | 33–47% | 约 10% |

- **长提示词完成得更快，但会更多地拖慢其他用户。** 服务器会以大批量读取长提示词，因此在其读取期间，其他用户的回复速度会降到约十分之一，持续 15 至 50 秒。演练服务器则会在两分钟或更长时间内，使其他用户的速度保持在三分之一或以上。
- **服务器可同时处理更多请求：**最多 32 个请求，上下文最高 1,048,576 token。
- **链路速度会体现出来。** 服务器读取长提示词时，每个单元平均会以突发方式向其他单元发送约 25 Gbit/s。在 200 Gbit/s 链路上，它读取长提示词的速度比在 100 Gbit/s 链路上快约 13%，并且在同时处理 16 个请求时，生成文本的速度快 8 至 13%。在 1 至 8 个用户时，两种链路速度下的速度相同。
- **与直连线缆一样快。** 在 CRS804 上，服务器读取提示词的速度与该项目公布的四个单元使用直连线缆时的速度相比，差距在 0.4% 以内；同时处理 16 个请求时，差距在 3% 以内。
- **CRS804 的设置可承载突发流量。** 服务器读取提示词时，所有单元会同时发送。在 CRS804 上，ECN 会降低发送方的速度，PFC 会在需要时暂停发送，且不会丢失数据包。

## 阅读更多 {#read-more}

- [NVIDIA DGX Spark 集群](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark)：交换机与单元配置
- [面向小型团队的 DeepSeek V4.1 Flash](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash)
- [排查网络故障](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#troubleshoot)
