---
sidebar_key: "cli-reference/container"
title: "container"
source: https://manual.mikrotik.com/docs/cli-reference/container
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## container 
**软件包：** container
**类型：** Directory

Container 用于在路由器上运行 Linux 容器镜像（OCI）。必须安装 `container` 软件包，并在 device-mode 中启用 Container 功能。请参阅 [Container](/docs/containers)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="S" typ="stopped">Container 已停止。</ArgTableRow>
<ArgTableRow arg="N" typ="starting">Container 正在启动。</ArgTableRow>
<ArgTableRow arg="R" typ="running">Container 正在运行。</ArgTableRow>
<ArgTableRow arg="T" typ="stopping">Container 正在停止。</ArgTableRow>
<ArgTableRow arg="E" typ="downloading/extracting">正在下载并解压镜像。</ArgTableRow>
<ArgTableRow arg="D" typ="dynamic">正在删除 Container。</ArgTableRow>
<ArgTableRow arg="F" typ="download/extract failed">Container 正在启动，其健康检查尚未通过。</ArgTableRow>
<ArgTableRow arg="C" typ="starting-with-healthcheck">Container 正在启动，其健康检查尚未通过。</ArgTableRow>
<ArgTableRow arg="H" typ="healthy">健康检查通过。</ArgTableRow>
<ArgTableRow arg="U" typ="unhealthy">健康检查失败。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="file" typ="file">用于创建 Container 的镜像归档，例如通过 `podman save` 或 `/container/save` 生成。</ArgTableRow>
<ArgTableRow arg="remote-image" typ="string">从注册表下载的镜像，例如 `pihole/pihole` 或 `nginx:alpine`。注册表在 `/container/config` 中设置。</ArgTableRow>
<ArgTableRow arg="ignore-remote-image-change" typ="bool"></ArgTableRow>
<ArgTableRow arg="check-certificate" typ="bool">下载镜像时验证镜像仓库的 HTTPS 证书。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="name" typ="string">Container 的名称。</ArgTableRow>
<ArgTableRow arg="privileged" typ="bool"></ArgTableRow>
<ArgTableRow arg="interface" typ="multi { interface: iface_enum
 }" mandatory="1">Container 的 veth 接口（请参阅 [veth](/docs/cli-reference/interface/veth)）。</ArgTableRow>
<ArgTableRow arg="env" typ="object { key-and-value-element: super { !
, key-and-value: composite { key: string
, value: string
 }
 }
 }">直接在 Container 上设置的环境变量，例如 `env=FOO=1,BAR=2`。</ArgTableRow>
<ArgTableRow arg="envlists" typ="multi { envlist: enum
 }">从 `/container/envs` 获取要在 Container 中使用的环境变量列表。</ArgTableRow>
<ArgTableRow arg="labels" typ="object { key-and-value: composite { key: string
, value: string
 }
 }"></ArgTableRow>
<ArgTableRow arg="entrypoint" typ="multi { cmd: string
 }">Container 启动时运行的可执行文件，用于替换镜像的 entrypoint。示例：`/bin/sh`。</ArgTableRow>
<ArgTableRow arg="cmd" typ="multi { cmd: string
 }">entrypoint 的参数，或要运行的命令，用于替换镜像的默认命令。列表：包含多个项时以逗号分隔，每一项作为一个参数传递，空格也包含在内（`cmd="-c,print('hello world')"` 传递两个参数）。单个项按空格拆分为参数，单引号用于将词语保持在一起（`cmd="-c 'b c'"` 传递 `-c` 和 `b c`）。值中的双引号也会分隔项，因此双引号之间的文本仍作为一个参数，包括空格；要传递带空格的参数，请使用逗号。</ArgTableRow>
<ArgTableRow arg="shell" typ="multi { cmd: string
 }">在 Container 中运行命令所用的 shell，替换镜像的默认 shell。</ArgTableRow>
<ArgTableRow arg="stop-signal" typ="enum (1-SIGHUP | 2-SIGINT | 3-SIGQUIT | 4-SIGILL | 5-SIGTRAP | 6-SIGABTR | 7-SIGBUS | 8-SIGFPE | 9-SIGKILL | 10-SIGUSR1 | 11-SIGSEGV | 12-SIGUSR2 | 13-SIGPIPE | 14-SIGALRM | 15-SIGTERM | 16-SIGSTKFLT | 17-SIGCHLD | 18-SIGCONT | 19-SIGSTOP | 20-SIGTSTP | 21-SIGTTIN | 22-SIGTTOU | 23-SIGURG | 24-SIGXCPU | 25-SIGXFSZ | 26-SIGVTALRM | 27-SIGPROF | 28-SIGWINCH | 29-SIGIO | 30-SIGPWR | 31-SIGSYS) { 1-SIGHUP:1, 2-SIGINT:2, 3-SIGQUIT:3, 4-SIGILL:4, 5-SIGTRAP:5, 6-SIGABTR:6, 7-SIGBUS:7, 8-SIGFPE:8, 9-SIGKILL:9, 10-SIGUSR1:10, 11-SIGSEGV:11, 12-SIGUSR2:12, 13-SIGPIPE:13, 14-SIGALRM:14, 15-SIGTERM:15, 16-SIGSTKFLT:16, 17-SIGCHLD:17, 18-SIGCONT:18, 19-SIGSTOP:19, 20-SIGTSTP:20, 21-SIGTTIN:21, 22-SIGTTOU:22, 23-SIGURG:23, 24-SIGXCPU:24, 25-SIGXFSZ:25, 26-SIGVTALRM:26, 27-SIGPROF:27, 28-SIGWINCH:28, 29-SIGIO:29, 30-SIGPWR:30, 31-SIGSYS:31 }">用于停止 Container 的 Linux 信号。未指定时，使用镜像的默认停止信号（`default-stop-signal`）。</ArgTableRow>
<ArgTableRow arg="stop-time" typ="time">发送停止信号前，Container 优雅停止的时间限制。默认值：`10s`。</ArgTableRow>
<ArgTableRow arg="root-dir" typ="file">存储 Container 文件的目录。请使用附加磁盘，而不是内置存储。</ArgTableRow>
<ArgTableRow arg="layer-dir" typ="file">可在多个 Container 之间共享的镜像层目录。</ArgTableRow>
<ArgTableRow arg="mount" typ="object { src-dst-mode: composite { src: file
, dst-mode: composite { dst: string
, mode: enum (rw | ro | rw,noexec | ro,noexec)
 }
 }
 }">直接定义在 Container 上的挂载，在路由器上作为源，在 Container 内作为目标。</ArgTableRow>
<ArgTableRow arg="tmpfs" typ="object { dst-size-mode: composite { dst: string
, size-mode: composite { size: num
, mode: string
 }
 }
 }">Container 中的临时文件系统挂载点。格式：`size@dir`，例如 `64M@/tmp`。</ArgTableRow>
<ArgTableRow arg="mountlists" typ="multi { mountlist: enum
 }">来自 `/container/mounts` 的挂载列表，供 Container 使用。</ArgTableRow>
<ArgTableRow arg="shm-size" typ="num">Container 中 `/dev/shm` 共享内存文件系统的大小。默认：`64MiB`。</ArgTableRow>
<ArgTableRow arg="dns" typ="multi { dns-server-ip: address (flags=46)
 }">容器的 DNS 服务器。若未设置，容器将使用路由器的 DNS 服务器（`default-dns`）。</ArgTableRow>
<ArgTableRow arg="default-dns" typ="multi { dns-server-ip: address (flags=46)
 }">DNS 服务器取自路由器的 `/ip/dns` 配置。</ArgTableRow>
<ArgTableRow arg="hostname" typ="string">容器的主机名。</ArgTableRow>
<ArgTableRow arg="domain-name" typ="string">容器的域名。</ArgTableRow>
<ArgTableRow arg="workdir" typ="string">入口程序和命令的工作目录。</ArgTableRow>
<ArgTableRow arg="logging" typ="bool">将 Container 的输出写入 RouterOS 日志（主题 `container`）。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="start-on-boot" typ="bool">路由器启动时启动 Container。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="stop-on-unhealthy" typ="bool">如果设置为 `yes`，当健康检查状态变为不健康时停止 Container。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="restart-policy" typ="enum (no | on-failure | always)">
当路由器重启 Container 时：
- `no`（默认）：从不重启。
- `on-failure`：当 Container 以非零代码退出时重启。
- `always`：始终重启。
</ArgTableRow>
<ArgTableRow arg="restart-max-count" typ="num">在 `restart-interval` 内的最大重启尝试次数。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="restart-interval" typ="time">`restart-max-count` 的时间范围。默认值：`0s`。</ArgTableRow>
<ArgTableRow arg="user" typ="string">Container 进程运行所使用的用户和组，例如 `0:0`。</ArgTableRow>
<ArgTableRow arg="cpu-list" typ="multi { cpu: enum
 }">Container 可运行的 CPU 核心。</ArgTableRow>
<ArgTableRow arg="memory-high" typ="num">软内存限制，单位为字节：超过该值后，Container 的进程会被限流，并承受内存回收压力。如果此项和全局值均已设置，则采用较小者。默认值：`unlimited`。</ArgTableRow>
<ArgTableRow arg="memory-max" typ="num">硬内存限制，单位为字节。超过该限制的 Container 会被终止；随后 `/container/print` 会显示注释 `killed due to out of memory`。小于 1 MB 的值会被拒绝。如果此项和 `/container/config` 中的全局值均已设置，则采用较小者。默认值：`unlimited`。</ArgTableRow>
<ArgTableRow arg="swap-max" typ="num">Container 可用的最大交换空间，单位为字节。需要在路由器上启用 swap（请参阅 [交换空间](/docs/hardware/disks)）。默认值：`unlimited`。</ArgTableRow>
<ArgTableRow arg="devices" typ="object { dst-size-mode: composite { device: enum
, container-dev-name: string
 }
 }">传递给 Container 的路由器设备，例如 `devices=serial0:""`。</ArgTableRow>
<ArgTableRow arg="hosts" typ="object { host-entry: composite { host-name: string
, host-addr: address (flags=46)
 }
 }">Container 的主机名到地址条目。格式：`host=ip`。</ArgTableRow>
<ArgTableRow arg="healthcheck-cmd" typ="multi { healthcheck-cmd: string
 }">用于检查 Container 应用程序的命令；退出码为 0 表示健康。未设置时，使用镜像的 healthcheck（`default-healthcheck-cmd`）。</ArgTableRow>
<ArgTableRow arg="healthcheck-interval" typ="time">两次健康检查之间的时间间隔。镜像默认值或 `30s`。</ArgTableRow>
<ArgTableRow arg="healthcheck-timeout" typ="time">检查耗时超过此值即视为失败。镜像默认值或 `30s`。</ArgTableRow>
<ArgTableRow arg="healthcheck-start-period" typ="time">启动后不计入失败检查的时间。镜像默认值或 `0s`。</ArgTableRow>
<ArgTableRow arg="healthcheck-start-interval" typ="time">启动期间检查之间的时间间隔。镜像默认值或 `5s`。</ArgTableRow>
<ArgTableRow arg="healthcheck-retries" typ="num">连续失败检查达到此次数后，Container 进入不健康状态。镜像默认值或 `3`。</ArgTableRow>
<ArgTableRow arg="healthcheck-status" typ="string">上次健康检查的结果和命令的输出，例如 `good, output:`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="tag" typ="string">完整的镜像引用，例如 `registry-1.docker.io/library/nginx:alpine`。</ArgTableRow>
<ArgTableRow arg="os" typ="string">镜像的操作系统。</ArgTableRow>
<ArgTableRow arg="arch" typ="string">镜像的架构，例如 `amd64`。</ArgTableRow>
<ArgTableRow arg="env-current" typ="object { key-and-value: composite { key: string
, value: string
 }
 }">运行中的 Container 的环境变量：来自镜像，`env` 和 `envlists`。</ArgTableRow>
<ArgTableRow arg="image-labels" typ="object { key-and-value: composite { key: string
, value: string
 }
 }"></ArgTableRow>
<ArgTableRow arg="default-entrypoint" typ="string">镜像中定义的 Entrypoint。</ArgTableRow>
<ArgTableRow arg="default-cmd" typ="string">镜像中定义的命令。</ArgTableRow>
<ArgTableRow arg="default-shell" typ="string">镜像中定义的 Shell，例如 `/bin/sh -c`。</ArgTableRow>
<ArgTableRow arg="default-stop-signal" typ="enum (1-SIGHUP | 2-SIGINT | 3-SIGQUIT | 4-SIGILL | 5-SIGTRAP | 6-SIGABTR | 7-SIGBUS | 8-SIGFPE | 9-SIGKILL | 10-SIGUSR1 | 11-SIGSEGV | 12-SIGUSR2 | 13-SIGPIPE | 14-SIGALRM | 15-SIGTERM | 16-SIGSTKFLT | 17-SIGCHLD | 18-SIGCONT | 19-SIGSTOP | 20-SIGTSTP | 21-SIGTTIN | 22-SIGTTOU | 23-SIGURG | 24-SIGXCPU | 25-SIGXFSZ | 26-SIGVTALRM | 27-SIGPROF | 28-SIGWINCH | 29-SIGIO | 30-SIGPWR | 31-SIGSYS) { 1-SIGHUP:1, 2-SIGINT:2, 3-SIGQUIT:3, 4-SIGILL:4, 5-SIGTRAP:5, 6-SIGABTR:6, 7-SIGBUS:7, 8-SIGFPE:8, 9-SIGKILL:9, 10-SIGUSR1:10, 11-SIGSEGV:11, 12-SIGUSR2:12, 13-SIGPIPE:13, 14-SIGALRM:14, 15-SIGTERM:15, 16-SIGSTKFLT:16, 17-SIGCHLD:17, 18-SIGCONT:18, 19-SIGSTOP:19, 20-SIGTSTP:20, 21-SIGTTIN:21, 22-SIGTTOU:22, 23-SIGURG:23, 24-SIGXCPU:24, 25-SIGXFSZ:25, 26-SIGVTALRM:26, 27-SIGPROF:27, 28-SIGWINCH:28, 29-SIGIO:29, 30-SIGPWR:30, 31-SIGSYS:31 }">镜像中定义的停止信号。</ArgTableRow>
<ArgTableRow arg="default-workdir" typ="string">镜像中定义的工作目录。</ArgTableRow>
<ArgTableRow arg="restart-count" typ="num">`restart-policy` 执行的重启次数。</ArgTableRow>
<ArgTableRow arg="default-user" typ="string">镜像中定义的用户。</ArgTableRow>
<ArgTableRow arg="memory-current" typ="num">容器当前使用的内存。</ArgTableRow>
<ArgTableRow arg="swap-current" typ="num">容器当前使用的交换空间。</ArgTableRow>
<ArgTableRow arg="cpu-usage" typ="num">容器的 CPU 使用率。</ArgTableRow>
<ArgTableRow arg="container-size" typ="num">容器文件的大小。</ArgTableRow>
<ArgTableRow arg="data-size" typ="num">Container 数据的大小。</ArgTableRow>
<ArgTableRow arg="image-id" typ="string">镜像的标识符。</ArgTableRow>
<ArgTableRow arg="config-json" typ="string"></ArgTableRow>
<ArgTableRow arg="layers" typ="multi { layer: enum
 }">Container 使用的镜像层（请参阅 `/container/layers`）。</ArgTableRow>
<ArgTableRow arg="default-healthcheck-cmd" typ="multi { default-healthcheck-cmd: string
 }">镜像中定义的健康检查命令。</ArgTableRow>
<ArgTableRow arg="default-healthcheck-interval" typ="time">镜像中定义的健康检查间隔，或 `30s`。</ArgTableRow>
<ArgTableRow arg="default-healthcheck-timeout" typ="time">镜像中定义的健康检查超时时间，或 `30s`。</ArgTableRow>
<ArgTableRow arg="default-healthcheck-start-period" typ="time">镜像中定义的健康检查启动期，或 `0s`。</ArgTableRow>
<ArgTableRow arg="default-healthcheck-start-interval" typ="time">镜像中定义的健康检查启动间隔，或 `5s`。</ArgTableRow>
<ArgTableRow arg="default-healthcheck-retries" typ="num">镜像中定义的健康检查重试次数，或 `3`。</ArgTableRow>
<ArgTableRow arg="check-update-result" typ="enum (none | checking | up-to-date | update-available)"></ArgTableRow>
</ArgTable>
