---
sidebar_key: "bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash"
sidebar_position: 1
title: "DeepSeek V4.1 Flash for a small team"
description: 'Run DeepSeek V4.1 Flash on four NVIDIA DGX Spark units connected to a MikroTik switch, as a coding assistant for a small team: model server settings, setup steps and measured speed.'
tags:
  - 'roce'
source: https://manual.mikrotik.com/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T15:14:54.193Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

四名开发者组成的团队希望有一个在办公室内运行、并将源代码留在办公室的编码助手。位于 [NVIDIA DGX Spark 集群](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark) 某个网络中的四台 DGX Spark 设备为 DeepSeek V4.1 Flash 提供服务，每名开发者将一个编码代理连接到该服务。每名开发者可获得 40 至 75 tok/s，具体取决于同时有多少人活跃。服务器运行在全部四台设备上，每台设备都在其磁盘上保留一份 510 GB 的模型副本。

## 准备工作 {#what-you-need}

- 四台 DGX Spark 设备，每台通过一根线缆以 100 Gbit/s 连接到 CRS504，或以 200 Gbit/s 连接到 CRS804，并按[以 100 Gbit/s 将四台设备连接到 CRS504](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#connect-four-units-to-a-crs504-at-100-gbits)或[以 200 Gbit/s 并通过 PFC 将四台设备连接到 CRS804](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#connect-four-units-to-a-crs804-at-200-gbits-with-pfc)完成连接、配置和检查。
- 每台设备有 540 GB 可用磁盘空间。
- 这些命令使用 Docker 和 NVIDIA Container Toolkit。DGX OS 已包含它们。你的用户属于 `docker` 组。
- 你在 1 号设备上的用户可通过 SSH 密钥访问其他设备。

这些步骤使用 vLLM 镜像 `eugr/spark-vllm-b12x:nightly-20261015`、模型检查点 `DeepSeek-V4.1-Flash-1017` 和 Pi 0.87。

模型服务器通过 NVIDIA 的 RDMA all-reduce 在各单元之间交换数据，这要求每个单元通过集群网络与其他每个单元直接通信。交换机通过每个单元一根线缆提供这种连接。服务器在两台交换机上的运行速度相近。CRS504 适用于仅承载模型服务器的网络；CRS804 适用于还承载模型副本和其他批量传输的网络（请参阅[批量传输和文本生成](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#bulk-transfers-and-text-generation)）。

## 性能预期 {#what-performance-to-expect}

这些数字是针对所示模型和设置的示例；性能会随提示长度、并发请求和缓存上下文复用情况而变化。

此示例在四个单元上运行一个模型服务器。对于单个用户，它以每秒 75 至 80 个 token（tok/s）生成文本；对于四个用户，每用户约为 40 tok/s；对于八个用户，每用户约为 26 tok/s。这些速率包含模型的思考 token，因此无法说明完整回答多快到达。

模型在回答前可以生成内部推理（“思考”）。关闭思考可缩短获得完整答案的等待时间：

| 编码会话 | 开启思考时的完整答案（中位数） | 关闭思考时的完整答案（中位数） |
| :-- | --: | --: |
| 单用户 | 18–19 s | 4–7 s |
| 三个用户同时使用 | 30–31 s | 9 s |

首轮耗时更长，因为服务器必须读取新的提示词。对于包含 30,000 个 token 源代码的单用户场景，首个 token 约在 9 到 10 s 后到达。后续轮次复用已缓存的上下文，约 1 s 后即可开始。非常长的提示词耗时更久，并可能拖慢对其他用户的回复。

对于本示例，两种开关配置的结果相近。详情请参阅[示例结果](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/deepseek-v4-1-flash#example-results)。

## 推荐设置 {#recommended-settings}

这些设置适用于本页面的模型和 vLLM 构建。以下步骤将它们应用到模型服务器和客户端请求。

| 选项 | 推荐设置 | 原因 |
| :-- | :-- | :-- |
| 模型服务器 | 四个单元共用一个服务器 | 两个单元无法容纳该模型。 |
| 单元之间的数据交换 | 在第一个接口上使用 NVIDIA 的 RDMA all-reduce（`VLLM_ENABLE_ROCE_ALLREDUCE=1`） | 对于 DeepSeek V4 Flash 和 270 亿参数的模型，文本生成速度比使用 NCCL 快约六分之一。 |
| 投机解码 | 使用模型自带的草稿模型，并设置 5 个草稿 token | 对单个用户而言速度约翻倍。5 个草稿 token 对 8 至 16 个用户也最为合适。 |
| 同时处理的请求数 | `--max-num-seqs 16` | 允许最多 16 个活动请求；更多请求在队列中等待。用户数不超过 8 时，该设置的速度与限制为 8 时相近。 |
| 上下文缓存 | `--kv-cache-memory-bytes 6G` | 在服务器读取长提示词时保留可用内存。不使用该选项时，缓存会占用模型剩余的全部 GPU 内存。 |
| 等待中的提示词 | `--max-parallel-prefills auto --prefill-policy decode-aware` | 服务器同时读取多个等待中的提示词，每一步处理每个提示词的一部分。短请求不必等到其他用户的长提示词读取完毕。 |
| 在其他请求接收文本时到达的提示词 | `--prefill-schedule-interval 8` | 服务器每八步读取一次提示词，减少对正在进行中的回复的干扰。 |
| 思考 | 由每个请求设置：快速编辑时关闭，否则设置思考预算 | 开启思考后，等待回答的大部分时间都花在思考上。 |

## 获取镜像和模型 {#get-the-image-and-the-model}

在每个单元上，下载模型服务器镜像并创建模型文件夹：

```bash
docker pull eugr/spark-vllm-b12x:nightly-20261015
sudo mkdir -p /opt/models
sudo chown $USER /opt/models
```

确认你拥有本页面使用的构建。该命令会输出 `eugr/spark-vllm-b12x@sha256:03a956544e9f9b4b7ba91690469fbe7848bdbef29a7d2e0f5788368467bb3595`。

```bash
docker image inspect --format '{{index .RepoDigests 0}}' \
    eugr/spark-vllm-b12x:nightly-20261015
```

在单元 1 上，使用镜像的 `hf` 工具下载模型。如果下载中断，请再次运行该命令：它会从停止处继续。

```bash
docker run --rm --network host -v /opt/models:/opt/models \
    --entrypoint hf eugr/spark-vllm-b12x:nightly-20261015 \
    download deepseek-ai/DeepSeek-V4.1-Flash-1017 \
    --revision 08c8657f02291e11b6f6b63e0e16014f8e748518 \
    --local-dir /opt/models/DeepSeek-V4.1-Flash-1017
```

通过集群网络将模型从单元 1 复制到其他单元：

```bash
for u in 192.168.100.22 192.168.100.23 192.168.100.24; do
  rsync -a --exclude .cache \
      /opt/models/DeepSeek-V4.1-Flash-1017 $u:/opt/models/ &
done
wait
```

在 1 Gbit/s 的网络连接下，下载大约需要 70 分钟。复制到另外三个单元大约需要 20 分钟：限制速度的是 SSH 加密，而不是链路。

## 启动模型服务器 {#start-the-model-server}

在单元 1 上创建 API 密钥。客户端会在每次请求时发送该密钥。

```bash
openssl rand -hex 24 > ~/dgx-spark.key
chmod 600 ~/dgx-spark.key
```

在每个单元上，创建文件 `~/start-vllm.sh`。该文件以该单元的三个值开头：

| Unit | `RANK` | `IP` | `HEADLESS` |
| :-- | :-- | :-- | :-- |
| 1 | `0` | `192.168.100.21` | Empty |
| 2 | `1` | `192.168.100.22` | `--headless` |
| 3 | `2` | `192.168.100.23` | `--headless` |
| 4 | `3` | `192.168.100.24` | `--headless` |

例如，在单元 1 上，该文件的开头如下所示，其中 `HEADLESS` 保持为空：

```bash
RANK=0
IP=192.168.100.21
HEADLESS=
```

文件的其余部分在每个单元上都相同。它会查找该单元第一个接口的 RoCEv2 GID 索引；若该单元没有接口，则停止；随后使用上一节的设置启动服务器。

```bash
[ -f ~/dgx-spark.key ] && export VLLM_API_KEY=$(cat ~/dgx-spark.key)
docker rm -f vllm > /dev/null 2>&1
GID=$(show_gids rocep1s0f0 | awk -v ip=$IP \
    '$5 == ip && $6 == "v2" {print $3}')
[ -n "$GID" ] || { echo "No RoCEv2 GID for $IP"; exit 1; }
DRAFT='{"method":"dspark","num_speculative_tokens":5,
  "draft_tensor_parallel_size":4,"attention_backend":"B12X",
  "draft_sample_method":"probabilistic",
  "rejection_sample_method":"standard",
  "enable_adaptive_verification":true}'
docker run -d --name vllm --network host --ipc host \
    --privileged --shm-size=16g --ulimit memlock=-1 \
    --ulimit nofile=1048576:1048576 \
    --device nvidia.com/gpu=all --device /dev/infiniband \
    -v /opt/models:/opt/models -v $HOME/.cache:/root/.cache \
    -e VLLM_API_KEY -e VLLM_HOST_IP=$IP \
    -e VLLM_ENABLE_ROCE_ALLREDUCE=1 \
    -e VLLM_ROCE_ALLREDUCE_MAX_SIZE=2MB \
    -e VLLM_USE_V2_MODEL_RUNNER=1 \
    -e VLLM_USE_BREAKABLE_CUDAGRAPH=0 \
    -e VLLM_MXFP8_LM_HEAD=1 \
    -e VLLM_ENGINE_READY_TIMEOUT_S=3600 \
    -e B12X_COMPILE_WORKERS=4 -e CUTE_DSL_ARCH=sm_121a \
    -e B12X_ROCE_SPIN_LIMIT=1200000000 \
    -e B12X_ROCE_HCA=rocep1s0f0 -e B12X_ROCE_GID_INDEX=$GID \
    -e NCCL_IB_HCA=rocep1s0f0 -e NCCL_IB_ROCE_VERSION_NUM=2 \
    -e NCCL_IB_ADDR_RANGE=192.168.100.0/24 \
    -e NCCL_SOCKET_IFNAME=enp1s0f0np0 \
    -e GLOO_SOCKET_IFNAME=enp1s0f0np0 \
    --entrypoint vllm eugr/spark-vllm-b12x:nightly-20261015 \
    serve /opt/models/DeepSeek-V4.1-Flash-1017 \
    --host 0.0.0.0 --port 8000 \
    --served-model-name deepseek-v4.1-flash \
    --tensor-parallel-size 4 --nnodes 4 --node-rank $RANK \
    --master-addr 192.168.100.21 --master-port 29501 $HEADLESS \
    --dtype bfloat16 --load-format b12x --linear-backend b12x \
    --moe-backend b12x --attention-backend b12x \
    --tokenizer-mode deepseek_v41 \
    --reasoning-parser deepseek_v41 \
    --tool-call-parser deepseek_v41 --enable-auto-tool-choice \
    --limit-mm-per-prompt '{"image":1}' \
    --engram-config '{"cpu_offload":false,"table_memory":"disk"}' \
    --speculative-config "$DRAFT" \
    --block-size 256 --enable-prefix-caching \
    --enable-prompt-tokens-details --max-model-len auto \
    --max-num-seqs 16 --max-num-batched-tokens 4096 \
    --max-cudagraph-capture-size 96 \
    --gpu-memory-utilization 0.87 --kv-cache-memory-bytes 6G \
    --max-parallel-prefills auto --prefill-policy decode-aware \
    --prefill-schedule-interval 8
```

- `-e VLLM_API_KEY` 将单元 1 的密钥传递给服务器。其他单元没有密钥文件。
- 单元 1 在其所有地址的 8000 端口上提供 API 服务。该 API 使用明文 HTTP，因此 API 密钥、提示词及其中的源代码会以未加密方式通过网络传输。仅允许你信任的网络访问该端口，或按照“Connect the Pi coding agent”一节的说明通过 SSH 隧道连接。

在 CRS804 配置中，将设置 `NCCL_IB_HCA` 和 `NCCL_IB_ADDR_RANGE` 的两行替换为以下几行。这几行添加了 [标记流量并使用两个接口](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#mark-the-traffic-and-use-both-interfaces) 的设置，并且地址范围覆盖两个网络。

```bash
    -e NCCL_IB_HCA=rocep1s0f0,roceP2p1s0f0 -e NCCL_IB_MERGE_NICS=1 \
    -e NCCL_IB_ROCE_VERSION_NUM=2 -e NCCL_IB_TC=106 \
    -e B12X_ROCE_TRAFFIC_CLASS=106 \
    -e NCCL_IB_ADDR_RANGE=192.168.100.0/23 \
```

在每个单元上启动服务器，先启动单元 1：

```bash
bash ~/start-vllm.sh
```

首次启动需要 13 到 30 分钟：服务器会编译并调优其 GPU 代码，并将结果保存在 `~/.cache` 中。后续启动大约需要四分钟。在单元 1 上，等待服务器响应：

```bash
until curl -sf -o /dev/null localhost:8000/health; do
  sleep 10
done
```

要停止服务器，请在每个单元上运行 `docker rm -f vllm`。

## 检查服务器 {#check-the-server}

请说明您要在 unit 1 上询问的具体问题，或提供需要翻译的文档内容。我无法在未说明主题的情况下代为提问。

```bash
curl -s localhost:8000/v1/chat/completions \
    -H "Authorization: Bearer $(cat ~/dgx-spark.key)" \
    -H "Content-Type: application/json" \
    -d '{"model": "deepseek-v4.1-flash", "max_tokens": 300,
         "chat_template_kwargs": {"thinking": false},
         "messages": [{"role": "user", "content":
           "Reverse the words of a sentence in Python."}]}'
```

响应是一个 JSON 对象，答案位于 `choices[0].message.content`，生成的 token 数量位于 `usage.completion_tokens`。不带密钥的请求会返回 HTTP 401。

## 连接 Pi 编程代理 {#connect-the-pi-coding-agent}

[Pi](https://pi.dev) 是一个面向终端的编码代理。每位开发者按照其文档说明安装它，然后将集群添加为模型提供方。

通过 SSH 登录 1 号设备，并从中复制 API 密钥。在以下命令中，192.168.88.21 是 1 号设备在办公网络中的地址：

```bash
mkdir -p ~/.pi/agent
scp 192.168.88.21:dgx-spark.key ~/.pi/agent/dgx-spark.key
chmod 600 ~/.pi/agent/dgx-spark.key
```

创建文件 `~/.pi/agent/models.json`。如果该文件已存在，请将 `dgx-spark` 对象添加到其 `providers` 中。

```json
{
  "providers": {
    "dgx-spark": {
      "baseUrl": "http://192.168.88.21:8000/v1",
      "api": "openai-completions",
      "apiKey": "!cat ~/.pi/agent/dgx-spark.key",
      "compat": {
        "supportsStore": false,
        "supportsDeveloperRole": false,
        "supportsReasoningEffort": false,
        "supportsUsageInStreaming": true,
        "supportsStrictMode": false,
        "supportsLongCacheRetention": false,
        "maxTokensField": "max_tokens",
        "thinkingFormat": "chat-template",
        "chatTemplateKwargs": {
          "thinking": { "$var": "thinking.enabled" },
          "reasoning_effort": {
            "$var": "thinking.effort",
            "omitWhenOff": true
          }
        },
        "thinkingTokenBudgetField": "thinking_token_budget"
      },
      "models": [
        {
          "id": "deepseek-v4.1-flash",
          "name": "DeepSeek V4.1 Flash (DGX Spark cluster)",
          "reasoning": true,
          "thinkingLevelMap": {
            "minimal": "low",
            "low": "low",
            "medium": "high",
            "high": "high",
            "xhigh": "max",
            "max": "max"
          },
          "input": ["text", "image"],
          "contextWindow": 262144,
          "maxTokens": 32768,
          "cost": {
            "input": 0,
            "output": 0,
            "cacheRead": 0,
            "cacheWrite": 0
          }
        }
      ]
    }
  }
}
```

在项目文件夹中使用该模型启动 Pi：

```bash
pi --model dgx-spark/deepseek-v4.1-flash
```

- Pi 在每次请求时都从文件中读取密钥，因此密钥不在配置中。
- Pi 的思考级别映射到服务器接受的值：`off` 关闭思考，`minimal` 和 `low` 发送 `low`，`medium` 和 `high` 发送 `high`，`xhigh` 发送 `max`。每个级别下，Pi 还会发送思考预算。
- 该配置将会话的上下文限制为 262,144 个 token。
- 要加密办公网络上的流量，请保持 `ssh -N -L 8000:localhost:8000 192.168.88.21` 运行，并将 `baseUrl` 设置为 `http://localhost:8000/v1`。随后 Pi 会通过 SSH 访问服务器。

其他客户端通过 OpenAI chat completions API 连接到同一地址。服务器还会在 `/v1/messages` 以 Anthropic 格式应答请求。对于任何客户端：

- **思考由每个请求设置。** `"chat_template_kwargs": {"thinking": false}` 可将其关闭；对于只有 OpenAI 字段的客户端，`"reasoning_effort": "none"` 也会将其关闭。开启思考后，强度为 `low`、`high`、`max` 或 1 到 100 之间的数字。
- **服务器会拒绝 `medium` 和 `minimal` 这两个强度值**，并返回 HTTP 400。部分客户端默认发送 `medium`。
- **思考预算会限制思考量。** 请求中的 `"thinking_token_budget": 2000` 会在 2,000 个 token 后停止思考。没有预算时，模型可能将全部输出上限用于思考，因而返回空答案。请将预算设为低于输出上限，以便为答案留出空间。
- **未发送采样设置的客户端会使用 DeepSeek 的默认值：** temperature 1.0 和 top-p 1.0。

## 保持服务器运行 {#keep-the-server-running}

单元重启后会保留其网络设置：MTU、地址，以及 CRS804 配置中 `fabric-qos` 服务的 PFC 设置。模型服务器不会自行启动，且需要全部四个单元。当某个单元重启时，其余三个单元上的服务器会停止应答请求，尽管 `/health` 仍返回 200。要恢复，请在全部四个单元上再次运行 `bash ~/start-vllm.sh`。

unit 1 上的脚本会自动完成这项工作。它每分钟向服务器发起一次单 token 的询问。当连续三次询问都没有得到回应时，它会等待其他 unit 启动完成，然后在全部四台 unit 上启动服务器。在 unit 1 上创建文件 `~/watch-vllm.sh`：

```bash
#!/bin/bash
OTHERS="192.168.100.22 192.168.100.23 192.168.100.24"
ask() {
  curl -sf -m 60 -o /dev/null localhost:8000/v1/chat/completions \
      -H "Authorization: Bearer $(cat ~/dgx-spark.key)" \
      -H "Content-Type: application/json" \
      -d '{"model": "deepseek-v4.1-flash", "max_tokens": 1,
           "chat_template_kwargs": {"thinking": false},
           "messages": [{"role": "user", "content": "hi"}]}'
}
while true; do
  if ! ask && ! ask && ! ask; then
    echo "No answer from the server: starting it on all units"
    for u in $OTHERS; do
      until ssh -o BatchMode=yes -o ConnectTimeout=5 $u true; do
        sleep 5
      done
    done
    bash ~/start-vllm.sh
    for u in $OTHERS; do
      ssh -o BatchMode=yes $u 'bash ~/start-vllm.sh'
    done
    for i in $(seq 360); do
      curl -sf -o /dev/null localhost:8000/health && break
      sleep 10
    done
  fi
  sleep 60
done
```

将该脚本作为随 unit 1 启动的服务运行：

```bash
sudo tee /etc/systemd/system/vllm-watch.service > /dev/null <<EOF
[Unit]
Description=Start the model server when it does not answer
After=network-online.target docker.service
Wants=network-online.target

[Service]
User=$USER
ExecStart=/bin/bash $HOME/watch-vllm.sh
Restart=always

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl enable --now vllm-watch
```

unit 重启后请预留几分钟用于恢复：CRS504 示例在 4 到 8 分钟内恢复。`journalctl -u vllm-watch` 会显示脚本每次启动服务器的时间。在 CRS804 配置中，`fabric-qos` 服务会在 Docker 启动前设置 PFC，因此重启后的 unit 会带着其 PFC 设置重新加入服务器。

要手动停止或重启服务器，请先停止脚本，否则它会在一分钟内再次启动服务器：在 unit 1 上运行 `sudo systemctl stop vllm-watch`，然后在每台 unit 上运行 `docker rm -f vllm`。`sudo systemctl start vllm-watch` 会重新启动脚本。

## 示例结果 {#example-results}

以下示例使用本页在 CRS504 和 CRS804 上的服务器配置。

### 每个用户的速度 {#speed-for-each-user}

针对来自 NVIDIA SPEED-Bench 的单项编码问题，开启思考模式时：

| 同时用户数 | 每用户速度 | 首 token |
| --: | --: | --: |
| 1 | 75–80 tok/s | 0.3 s |
| 2 | 56–58 tok/s | 0.6 s |
| 4 | 40 tok/s | 0.7–0.8 s |
| 8 | 26 tok/s | 1.0–1.1 s |

**每用户速度** 是指单个请求在收到首个 token 之后接收 token 的速率，其中包括思考 token。**首 token** 是指从发起请求到收到首个 token 的中位时间。

### 获得答案的时间 {#time-to-an-answer}

这些工作会话以 36,000 个 token 的指令和源代码开始，并包含后续问题。每次回复的输出上限为 4,000 个 token。关闭思考可缩短等待答案的时间。

| 工作会话 | 思考 | 完整回答时间，中位数 | 首个 token，首轮 | 首个 token，后续轮次 |
| :-- | :-- | --: | --: | --: |
| 1 个用户 | On | 18–19 秒 | 9–10 秒 | 1.0 秒 |
| 1 个用户 | Off | 4–7 秒 | 9–10 秒 | 1.0 秒 |
| 3 个用户同时使用 | On | 30–31 秒 | 23–24 秒 | 1.2–1.5 秒 |
| 3 个用户同时使用 | Off | 9 秒 | 20–23 秒 | 1.2–1.3 秒 |

- **会话首轮较慢，后续轮次则不然。** 服务器以约 3,400 tok/s 的速度读取新提示词：8,000 个 token 约需 2 秒，31,000 个约需 9 秒，125,000 个约需 38 秒。服务器会保留已读取的内容，因此在后续轮次中只读取新增部分。
- **思考开启时，大部分等待时间都用于思考。** 模型在给出简短回答前会生成 1,400 至 2,500 个思考 token，且数量在不同轮次间差异很大。思考关闭时，回答从首个 token 开始。
- **思考可能占满整个输出上限。** 在 4,000 token 的上限下，有些轮次会在思考状态结束，未给出回答。将思考预算设为低于输出上限，可给回答留出空间。

### 共享服务器上的长提示词 {#long-prompts-on-a-shared-server}

| 情况 | 推荐设置 | 不采用时 |
| :-- | --: | --: |
| 短请求的首个 token，在另一用户发出新的 90,000 token 提示词后 3 秒发送 | 2.4–2.9 秒 | 26 秒 |
| 服务器读取两个新的 140,000 token 提示词时其他用户的速度 | 33–47% | 5–10% |
| 长提示词之后每个单元的空闲内存 | 18–20 GB | 2–3 GB |

- A single new prompt of 90,000 tokens gets its first token after 26 to 28 s.
- Two long prompts that arrive together take longer: 2 to 3.5 minutes each for 130,000 to 240,000 tokens.
- A new session that starts while the server reads two long prompts waits 40 to 65 s for its first token. A turn of a session in progress waits 5 to 7 s.

## Troubleshoot

For problems with links, frame sizes or PFC, see [Troubleshoot in NVIDIA DGX Spark clusters](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark#troubleshoot).

- **The model server starts again after `docker rm -f vllm`:** the `vllm-watch` script starts it. Stop the script first with `sudo systemctl stop vllm-watch`.
- **The first start of the model server takes half an hour:** the server compiles and tunes its GPU code on the first start, and keeps the result in `~/.cache` for later starts.
- **A client gets HTTP 400 from the model server:** the client sends the thinking effort `medium` or `minimal`. Set the effort to `low`, `high` or `max`, or map the levels of the client as in the Pi configuration.
- **A reply has thinking and no answer:** the thinking used the whole output limit of the request. Set a thinking budget, raise the output limit, or turn thinking off for the request.
- **The first answer of a session takes many seconds:** the server reads a new prompt at about 3,400 tok/s, and keeps what it has read for the later turns.
- **Text arrives slower while another user sends a long prompt:** the server reads the prompt between the steps of text generation. With the recommended settings, the other users keep 33 to 47% of their speed.
- **A client shows about 25 tok/s for one user:** the client counts stream chunks as tokens. The server sends one chunk with 3 to 4 tokens for each step. The token counts in `usage` at the end of a reply are exact.

## Technical details

- **Precision:** the checkpoint is DeepSeek's own release, as published. The routed experts are in FP4 with a scale for every 32 values, the other weights in FP8, and a few small tensors in BF16. Neither this server nor [spark-ds41f](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/spark-ds41f) quantizes it further.
- **Memory:** each unit keeps 74 GiB of the model's weights in GPU memory. The model's lookup tables, 203 GB, stay on disk, and each unit reads them from its own copy. That is why every unit stores the whole checkpoint.
- **Two units cannot hold the model:** without the lookup tables its weights are 307 GB, more than the 256 GB of two units.
- **Speculative decoding:** in each step, the draft model proposes 5 tokens and the model keeps the ones it agrees with, 3 to 4 on average. One user gets about 23 steps per second. Without the draft model, the same server generates 44 tok/s for one user.
- **Stream chunks:** the server sends one chunk for each step, with all the tokens of that step. A client that counts chunks as tokens shows a third to a quarter of the real speed.
- **Start-up:** the first start compiles and tunes the GPU code for the chosen settings. A change of `--max-num-seqs` or of the number of draft tokens tunes again, for several minutes.

## Read more

- [NVIDIA DGX Spark clusters](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark): switch and unit configuration
- [Faster DeepSeek V4.1 Flash with spark-ds41f](/docs/bridging-and-switching/user-guides/nvidia-dgx-spark/spark-ds41f)
