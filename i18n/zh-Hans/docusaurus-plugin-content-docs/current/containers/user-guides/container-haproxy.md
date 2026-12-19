---
sidebar_key: "containers/user-guides/container-haproxy"
sidebar_position: 3
title: "Container - HAProxy"
description: "在 RouterOS Container 中运行 HAProxy，作为其他 Container 的反向代理，并使用 Let's Encrypt 证书提供 HTTPS 服务，该证书由 Certbot 续订并安装到 HAProxy 中，无需重启。"
tags:
  - 'haproxy'
  - 'container'
  - 'https'
source: https://manual.mikrotik.com/docs/containers/user-guides/container-haproxy
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:47:46.515Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

[HAProxy](https://www.haproxy.org/) 是一款反向代理和负载均衡器。在 Container 中，它位于用户与其他 Container 所运行的服务之间，从而使这些服务不会直接暴露于网络。HAProxy 还可以为这些服务终止 HTTPS。

本指南先使用最小化的 HTTP 配置运行 HAProxy，然后添加 HTTPS，使用由 [Certbot](https://certbot.eff.org/) 在第二个 Container 中获取并续订的 [Let's Encrypt](https://letsencrypt.org/) 证书。

## 摘要 {#summary}

先阅读 [Container](/docs/containers) 指南，尤其是 [免责声明](/docs/containers#disclaimer) 和 [要求](/docs/containers#requirements)：必须安装 `container` 软件包，并在 Device-mode 中启用 Container。

示例使用该 Container 指南中的 [Container 网络](/docs/containers#bridge-with-nat)：接口为 `veth1`、地址为 `172.17.0.2` 的 veth 接口，以及名为 `disk1` 的磁盘。使用同一 veth 接口的 Container 会共享其地址，因此 HAProxy 通过 `veth1` 上的 `172.17.0.2` 和后端端口访问后端。

示例使用 SFTP 将文件上传到路由器；必须启用 SSH [服务](/docs/system-information-and-utilities/services)。

## 基本配置 {#basic-configuration}

1. 添加 HAProxy 配置文件夹的挂载：

   ```routeros
   /container/mounts/add list=haproxy_etc src=disk1/haproxy-etc \
       dst=/usr/local/etc/haproxy
   ```

2. 添加 HAProxy Container：

   ```routeros
   /container/add remote-image=haproxy:latest interface=veth1 \
       root-dir=disk1/haproxy mountlists=haproxy_etc user=0:0 \
       name=haproxy logging=yes
   ```

3. 在计算机上创建配置文件 `haproxy.cfg`。此示例将端口 80 上的 HTTP 请求转发到同一 veth 接口端口 8008 上的后端，例如 [Matrix Synapse](/docs/containers/user-guides/container-matrix-synapse) 服务器：

   ```text
   defaults
     mode http
     timeout client 10s
     timeout connect 10s
     timeout server 10s
     timeout http-request 10s

   frontend http_synapse
     bind *:80
     use_backend synapse

   backend synapse
     server server1 172.17.0.2:8008 maxconn 32
   ```

4. 将文件上传到已挂载的文件夹。该文件夹在 Container 首次启动前不存在，因此请先创建它：

   ```shell
   sftp admin@192.168.88.1
   sftp> mkdir disk1/haproxy-etc
   sftp> put haproxy.cfg disk1/haproxy-etc/haproxy.cfg
   sftp> exit
   ```

5. 启动 Container：

   ```routeros
   /container/start [find where name=haproxy]
   ```

要从 LAN 或互联网访问 HAProxy，请将端口 80 和 443 转发到 `172.17.0.2`，与 [Bridge with NAT](/docs/containers#bridge-with-nat) 示例中针对其他端口的做法相同。

## 使用 Certbot 配置 HTTPS {#https-with-certbot}

本示例使用来自 Let's Encrypt 的证书提供 HTTPS，并自动续订该证书：

- Certbot Container 使用 DNS-01 验证获取证书：它通过 [RFC 2136](https://www.rfc-editor.org/rfc/rfc2136) 动态 DNS 更新在域名中创建 TXT 记录，因此验证时无需开放端口 80 和 443；
- deploy hook 将每个新证书复制到 HAProxy 配置文件夹，并通过其 runtime API 更新正在运行的 HAProxy，无需重启；
- RouterOS 调度器每天启动一次 Certbot Container；证书到期时 Certbot 会续订证书。

两个 Container 都使用 `veth1`，因此 hook 可通过 `127.0.0.1` 访问 HAProxy runtime API。

需要准备：

- 一个指向路由器的域名，本例中为 `router.example.com`；
- 该域名的 DNS 服务器，需接受使用 TSIG 密钥签名的 RFC 2136 更新，以及该密钥的名称、算法和密钥本身。

将以下所有文件和命令中的 `router.example.com`、`admin@example.com` 和 DNS 详细信息替换为你自己的内容。

### HAProxy

1. 添加挂载点和 HAProxy Container：

   ```routeros
   /container/mounts/add list=MOUNT_HAPROXY \
       src=disk1/volumes/haproxy/config dst=/usr/local/etc/haproxy
   /container/add remote-image=haproxy:latest interface=veth1 \
       root-dir=disk1/images/haproxy mountlists=MOUNT_HAPROXY \
       name=haproxy start-on-boot=yes user=0:0 logging=yes
   ```

2. 在计算机上创建 `haproxy.cfg`，并根据需要调整。该配置将 HTTP 重定向到 HTTPS，加载 `certs` 文件夹中的所有证书，拒绝由在 10 秒内发送超过 10000 个请求的客户端地址发起的请求，并将请求转发到端口 8080 上的后端：

   ```text
   global
     log stdout format raw local0 info
     stats socket ipv4@127.0.0.1:9999 level admin
     ssl-default-bind-ciphers EECDH+AESGCM:EDH+AESGCM
     ssl-default-server-ciphers EECDH+AESGCM:EDH+AESGCM
     ssl-default-bind-options ssl-min-ver TLSv1.2
     ssl-default-server-options ssl-min-ver TLSv1.2
     tune.ssl.default-dh-param 2048

   defaults
     log global
     timeout client 10s
     timeout connect 10s
     timeout server 10s
     timeout http-request 10s

   frontend frontend_webapp
     mode http
     option httplog
     option http-server-close
     option forwardfor except 127.0.0.0/8
     stick-table type ipv6 size 100k expire 30s store http_req_rate(10s)
     http-request track-sc0 src
     http-request deny deny_status 429 if { sc_http_req_rate(0) gt 10000 }
     bind *:80
     bind *:443 ssl crt /usr/local/etc/haproxy/certs/
     http-request redirect scheme https unless { ssl_fc }
     http-request set-header X-Forwarded-Host %[req.hdr(host)]
     use_backend backend_webapp

   backend backend_webapp
     mode http
     balance roundrobin
     option http-server-close
     option forwardfor
     server server1 172.17.0.2:8080
   ```

   - `stats socket ipv4@127.0.0.1:9999 level admin` - 部署钩子使用的运行时 API。它无需身份验证即可接受命令，因此仅监听 `127.0.0.1`，只有 `veth1` 上的 Container 可以访问该地址。
   - `option forwardfor` - HAProxy 会为转发到后端的每个请求添加包含客户端地址的 `X-Forwarded-For` 请求头。

3. 上传文件。此时不要启动 HAProxy：如果 `certs` 文件夹中没有证书，HAProxy 将无法启动。

   ```shell
   sftp admin@192.168.88.1
   sftp> mkdir disk1/volumes
   sftp> mkdir disk1/volumes/haproxy
   sftp> mkdir disk1/volumes/haproxy/config
   sftp> put haproxy.cfg disk1/volumes/haproxy/config/haproxy.cfg
   sftp> exit
   ```

### Certbot

Certbot 从 `/etc/letsencrypt/cli.ini` 读取其选项。使用该文件中的选项时，容器的 `cmd` 只需指定 Certbot 命令和域名。

1. 在计算机上创建以下三个文件。

   `rfc2136.ini`：用于更新的 DNS 服务器和 TSIG 密钥：

   ```text
   dns_rfc2136_server = 192.0.2.53
   dns_rfc2136_port = 53
   dns_rfc2136_name = certbot.
   dns_rfc2136_secret = <TSIG secret>
   dns_rfc2136_algorithm = HMAC-SHA512
   ```

   `cli.ini`，Certbot 选项：

   ```text
   non-interactive = true
   agree-tos = true
   email = admin@example.com
   authenticator = dns-rfc2136
   dns-rfc2136-credentials = /etc/letsencrypt/rfc2136.ini
   deploy-hook = sh /etc/letsencrypt/haproxy-deploy.sh
   ```

   `haproxy-deploy.sh`，部署钩子。Certbot 在收到新证书后运行该脚本，并将 `RENEWED_LINEAGE` 设置为证书所在的文件夹 `/etc/letsencrypt/live/router.example.com`：

   ```shell
   #!/bin/sh
   # Certbot deploy hook: install a new certificate in HAProxy.
   # Certbot sets RENEWED_LINEAGE to /etc/letsencrypt/live/<name>.
   name=$(basename "$RENEWED_LINEAGE")
   mkdir -p /etc/haproxy/certs
   cat "$RENEWED_LINEAGE/fullchain.pem" "$RENEWED_LINEAGE/privkey.pem" \
     > "/etc/haproxy/certs/$name.pem"
   # Update a running HAProxy through its runtime API (path as HAProxy sees it).
   crt=/usr/local/etc/haproxy/certs/$name.pem
   { echo "set ssl cert $crt <<"; cat "/etc/haproxy/certs/$name.pem"; echo; } \
     | nc 127.0.0.1 9999
   echo "commit ssl cert $crt" | nc 127.0.0.1 9999
   ```

   上传到路由器的文件在 Container 中不可执行，因此 `cli.ini` 使用 `sh` 运行该钩子。

2. 将文件上传到 Certbot 配置文件夹：

   ```shell
   sftp admin@192.168.88.1
   sftp> mkdir disk1/volumes/certbot
   sftp> mkdir disk1/volumes/certbot/config
   sftp> cd disk1/volumes/certbot/config
   sftp> put rfc2136.ini
   sftp> put cli.ini
   sftp> put haproxy-deploy.sh
   sftp> exit
   ```

3. 添加挂载点和 Certbot Container。第四个挂载点将 HAProxy 配置文件夹提供给 Certbot，hook 在该文件夹中写入证书：

   ```routeros
   /container/mounts
   add list=MOUNT_CERTBOT src=disk1/volumes/certbot/config \
       dst=/etc/letsencrypt
   add list=MOUNT_CERTBOT src=disk1/volumes/certbot/data \
       dst=/var/lib/letsencrypt
   add list=MOUNT_CERTBOT src=disk1/volumes/certbot/log \
       dst=/var/log/letsencrypt
   add list=MOUNT_CERTBOT src=disk1/volumes/haproxy/config \
       dst=/etc/haproxy
   /container/add remote-image=certbot/dns-rfc2136 \
       cmd="certonly -d router.example.com" interface=veth1 \
       root-dir=disk1/images/certbot mountlists=MOUNT_CERTBOT \
       name=certbot start-on-boot=yes logging=yes
   ```

4. 镜像解包完成后（容器状态为 `stopped`），启动 Certbot Container：

   ```routeros
   /container/start [find where name=certbot]
   ```

5. 查看日志。Certbot 等待 60 秒让 DNS 记录传播，随后获取证书并停止（部分行已省略）：

   ```routeros
   /log/print where topics~"container" and message~"certbot"
   ```

   ```text
    2026-11-24 06:57:28 container,info,debug certbot: Account registered.
    2026-11-24 06:57:28 container,info,debug certbot: Requesting a certificate for router.example.com
    2026-11-24 06:57:28 container,info,debug certbot: Unsafe permissions on credentials configuration file: /etc/letsencrypt/rfc2136.ini
    2026-11-24 06:57:28 container,info,debug certbot: Waiting 60 seconds for DNS changes to propagate
    2026-11-24 06:58:31 container,info,debug certbot: Hook 'deploy-hook' reported error code 1
    2026-11-24 06:58:31 container,info,debug certbot: Successfully received certificate.
    2026-11-24 06:58:31 container,info,debug certbot: Certificate is saved at: /etc/letsencrypt/live/router.example.com/fullchain.pem
    2026-11-24 06:58:31 container,info,debug certbot: Key is saved at:         /etc/letsencrypt/live/router.example.com/privkey.pem
   ```

   Certbot 会警告 `Unsafe permissions`，因为上传到路由器的文件对容器内的所有用户都可读；容器内仅运行 Certbot。

   首次运行时，HAProxy 尚未运行，因此 hook 无法访问运行时 API，Certbot 会记录 `Hook 'deploy-hook' reported error code 1`。证书已经在 `certs` 文件夹中，HAProxy 启动时会加载它。

6. Start HAProxy:

   ```routeros
   /container/start [find where name=haproxy]
   ```

7. 每天启动 Certbot Container，例如在 06:30。证书到期时 Certbot 会续订；否则它会停止并输出 `Certificate not yet due for renewal; no action taken.`

   ```routeros
   /system/scheduler/add name=certbot-renew interval=1d \
       start-time=06:30:00 \
       on-event="/container/start [find where name=certbot]"
   ```

当 Certbot 续订证书时，hook 会在运行中的 HAProxy 里替换证书，日志中会显示运行时 API 的响应（省略了部分行）：

```text
 2026-11-24 06:59:04 container,info,debug certbot: Renewing an existing certificate for router.example.com
 2026-11-24 06:59:04 container,info,debug certbot: Waiting 60 seconds for DNS changes to propagate
 2026-11-24 07:00:07 container,info,debug certbot: Hook 'deploy-hook' ran with output:
 2026-11-24 07:00:07 container,info,debug certbot:  Transaction created for certificate /usr/local/etc/haproxy/certs/router.example.com.pem!
 2026-11-24 07:00:07 container,info,debug certbot:  Committing /usr/local/etc/haproxy/certs/router.example.com.pem.
 2026-11-24 07:00:07 container,info,debug certbot:  Success!
 2026-11-24 07:00:07 container,info,debug certbot: Successfully received certificate.
```

本指南中使用的命令请参阅 [`/container`](/docs/cli-reference/container)、[`/container/mounts`](/docs/cli-reference/container/mounts) 和 [`/system/scheduler`](/docs/cli-reference/system/scheduler)。
