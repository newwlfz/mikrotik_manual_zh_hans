---
sidebar_key: "bridging-and-switching/user-guides/nvidia-dgx-spark/spark-ds41f"
sidebar_position: 2
title: "Faster DeepSeek V4.1 Flash with spark-ds41f"
description: 'Run DeepSeek V4.1 Flash faster on four NVIDIA DGX Spark units connected to a MikroTik switch, with the open-source spark-ds41f model server.'
tags:
  - 'roce'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/spark-ds41f
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T14:46:15.379Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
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

The project connects to every unit by its `name`, with SSH from unit 1. On unit 1, add the names to `~/.ssh/config`, and check that each one logs in without a password, unit 1 included:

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

The project's recipe marks its RDMA traffic with IP traffic class 106 (DSCP 26), the class that the CRS804 example keeps lossless. The CRS504 example needs no change for it.

The project qualifies its switched shapes on a kernel with 64 KiB memory pages and its own memory-saver module (stage 2 of its guide). On the stock DGX OS kernel, start the same shape from an overlay. The overlay also leaves out a second, steered variant of the model, which needs a file from a gated repository. Save it as `config/switch-4k.local.json`:

```json
{
  "notes": "tp4-switched on the stock 4 KiB kernel, without the steered second model",
  "extends": {"config": "config/cluster.json", "shape": "tp4-switched"},
  "set": {"host": {"kernel": {"release": "7.0.0-1025-nvidia", "page_size": 4096, "memory_saver_required": false}}},
  "unset": ["glp"]
}
```

Set `release` to the kernel that `uname -r` prints on your units.

The server answers without an API key. To require the key of the walkthrough, add a second overlay. Its server checks readiness at `/health`, because `/v1/models` then needs the key:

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

The project reads these files on every unit. Copy them to the same folder on the other units:

```bash
for u in 192.168.100.22 192.168.100.23 192.168.100.24; do
  ssh $u mkdir -p projects/spark-ds41f/config
  scp config/nodes-switched.local.json config/switch-4k.local.json \
      config/endpoint.local.json $u:projects/spark-ds41f/config/
done
```

Stage 5 of the project's guide downloads the model again, 476 GiB on every unit. If the units hold the walkthrough's copy, link its files into the cache the project uses instead. The model files are the same; the project expects them under its pinned revision. Run on every unit:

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

The links take no disk space. They need the model folder and the home folder on the same file system, as on DGX OS.

Stop the walkthrough's server as described in [Keep the server running](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash#keep-the-server-running), and start this one on unit 1:

```bash
cd ~/projects/spark-ds41f
bin/spark --cluster-config config/endpoint.local.json cluster start --apply
```

The command checks the units first and does not start if a check fails. `bin/spark doctor` prints a command that fixes each failed check. The first start compiles the project's GPU code and takes about 20 minutes. Later starts take about 2 minutes. To stop the server, run the same command with `cluster stop --apply`.

The server answers at the same address and port, with the same model name and key. Clients such as Pi work without a change. The server also accepts the thinking efforts `medium` and `minimal`.

## Speed with spark-ds41f

The following examples use the same tests as the walkthrough's [results](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash#example-results), on the CRS504 and the CRS804:

| | Walkthrough server | spark-ds41f |
| :-- | --: | --: |
| Speed per user, 1 / 2 / 4 / 8 users | 75–80 / 56–58 / 40 / 26 tok/s | 97–99 / 70–71 / 47–49 / 32–33 tok/s |
| First token, 1 to 8 users | 0.3–1.1 s | 0.24–0.41 s |
| Prompt reading | 3,400 tok/s | 9,000–9,250 tok/s at 100 Gbit/s, 10,000–10,500 tok/s at 200 Gbit/s |
| First token of a new 125,000-token prompt | 38 s | 12–14 s |
| Working session of one user, complete answer, median, thinking on / off | 18–19 s / 4–7 s | 13 s / 3.5–3.7 s |
| Working session, first token, first turn / later turns | 9–10 s / 1.0 s | 3.5–6 s / 0.5–0.6 s |
| Two new prompts of 130,000 to 240,000 tokens at the same time, first token | 2 to 3.5 minutes | 15 to 51 s |
| Speed of the other users while the server reads them | 33–47% | about 10% |

- **Long prompts finish sooner and slow the others more.** The server reads a long prompt in large batches, so the other users' replies slow to about a tenth while it reads, for 15 to 50 s. The walkthrough's server keeps them at a third or more for two minutes or longer.
- **The server serves more at once:** up to 32 requests, with contexts up to 1,048,576 tokens.
- **Link speed shows.** While the server reads a long prompt, each unit sends about 25 Gbit/s to the others on average, in bursts. On 200 Gbit/s links it reads long prompts about 13% faster than on 100 Gbit/s links, and with 16 requests at the same time it generates text 8 to 13% faster. With one to eight users, both link speeds give the same speed.
- **As fast as direct cables.** On the CRS804, the server reads prompts within 0.4% of the speed the project publishes for four units on direct cables, and serves 16 requests at the same time within 3% of it.
- **The CRS804 settings carry the bursts.** All units send at once while the server reads a prompt. On the CRS804, ECN slows the senders and PFC pauses them when needed, and no packets are lost.

## Read more

- [NVIDIA DGX Spark clusters](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark): switch and unit configuration
- [DeepSeek V4.1 Flash for a small team](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash)
- [Troubleshoot the network](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#troubleshoot)
