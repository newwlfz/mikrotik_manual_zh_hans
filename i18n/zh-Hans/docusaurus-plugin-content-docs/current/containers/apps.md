---
sidebar_key: "containers/apps"
title: "Apps"
description: 'Install, manage, and create container applications with the RouterOS Apps menu, including the setup wizard and custom compose YAML files.'
tags:
  - 'container'
  - 'apps'
  - 'security'
source: https://manual.mikrotik.com/docs/containers/apps
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:18:38.219Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Apps 菜单提供可在 RouterOS 上运行的应用程序目录。一个应用可以包含一个或多个 Container，RouterOS 会创建所需的 Container 配置、VETH 接口、网桥端口、防火墙规则和反向代理条目。该目录由 MikroTik 维护，镜像来自 Docker Hub、GCR、Quay 和其他注册表。启用应用前可以编辑其配置，并随时查看其 YAML。

[可用 Apps 列表](/docs/containers/apps/available-apps)展示了该目录。目录应用和自定义应用使用相同的 YAML 格式。

## 前提条件 {#prerequisites}

- 安装 `container` 软件包。
- 使用 arm64、arm32 或 x86 设备。配备 EN7562CT CPU 的设备（例如 hEX Refresh）仅能运行 arm32v5 镜像，因此只有 `supported-archs` 中列出 `arm_v5` 的应用可用。
- 使用 `/system/device-mode/update container=yes` 启用 Container 模式。这需要物理接触，并通过复位按钮确认；在 x86 上则需要冷重启。请参阅 [Device mode](/docs/system-information-and-utilities/device-mode)。
- 将存储磁盘格式化为 ext4、btrfs 或 xfs，并挂载到 `/disk`。建议使用外部存储。配备 16 MB SPI 闪存的设备需要外部存储来存放 Container 镜像。
- 为 Container 提供足够的内存。应用当前的内存使用量显示在 `/app/print detail` 的 `memory-current` 中。
- 在 `/app/settings` 中或通过[设置向导](/docs/containers/apps#setup-wizard)配置应用磁盘、路由器 IP 地址和 LAN 网桥。
- 对于 HTTPS 应用 URL，路由器需要从云服务获取可用的应用证书。

:::warning
运行第三方 Container 镜像会使设备面临与镜像本身相同的安全风险。被入侵的路由器还可能利用 Container 安装恶意软件。启用 Container 模式前，请查阅 [Container](/docs/containers)。
:::

## 设置向导 {#setup-wizard}

在终端中运行 `/app/setup`，或在 WebFig 中选择 Setup。向导会将各项值写入 `/app/settings`，之后可在其中修改。

### 选择应用磁盘 {#select-the-app-disk}

向导会列出已格式化并已挂载的磁盘。在运行向导之前，请先在 `/disk` 中使用 ext4、Btrfs 或 xfs 格式化磁盘。

使用顺序读写速度至少为 100 MB/s、随机 IOPS 至少为 10,000 的磁盘。使用 `/disk/test` 验证磁盘。

向导会将媒体路径设置为 `<disk>/media`，将下载路径设置为 `<disk>/media/downloads`。应用镜像和数据存储在 `<disk>/apps` 下。

### Select the LAN bridge

Select the bridge that represents your LAN. Apps with `network=lan` attach their VETH interface to this bridge and get their address from the DHCP server of the LAN, so the LAN needs a DHCP server. Some apps use the LAN for autodiscovery.

### Set the router IP

Select the IP address at which clients reach the router. Apps use this address in generated URLs and port-forwarding rules, so set it before you enable apps. When `router-ip` is not set, `/app/settings/print` shows `assumed-router-ip`, the address that RouterOS uses instead, for example the address of the LAN bridge. An app enabled without any router IP stays in `status=waiting for router ip to be configured`.

### Review the settings

The wizard stores the selected values in `/app/settings`. Check them with:

```routeros
/app/settings/print
```

## Install and run an app

Catalog apps are present but disabled. Enable an app in WebFig or in the terminal:

```routeros
/app/print
/app/enable <app>
```

The first enable pulls and extracts the images, creates the network, and starts the containers. Check the progress with:

```routeros
/app/print detail where name="<app>"
```

While the app starts, `status` shows `downloading/extracting` or `starting`. When the app runs, `status` is empty, flag `R` appears, and `ui-url` contains the access URL.

With `use-https=yes`, RouterOS creates a reverse proxy rule and uses the app certificate from `/app/settings`. The URL uses the cloud hostname. Without a working app certificate, an app with `use-https=yes` stays in `status=wait for reverse proxy`; set `use-https=no` on the app to use plain HTTP instead. With `use-https=no`, the URL is `http://<router-ip>:<port>`. An app with a port named `web` gets a UI URL. See [Container apps](/docs/network-management/proxy/reverse-proxy#container-apps) for the reverse proxy details.

## Manage apps

### Flags and status

| Flag | Meaning |
| :-- | :-- |
| `X` | The app is disabled. |
| `R` | The app is running. |
| `c` | The app is a custom app. |
| `s` | The app comes from a custom app store. |

`app print` can show different columns depending on the terminal width. Use `print detail` or `proplist` to read a specific field.

`status` is empty while the app is running. During startup or after a failure it can show values such as `waiting for router ip to be configured`, `wait for reverse proxy`, `downloading/extracting`, or `starting`.

### Update, restart, and stop apps

```routeros
/app/update <app>
/app/restart <app>
/app/disable <app>
/app/enable <app>
```

`/app/update` pulls the app images again, extracts them, and restarts the app; when the image has not changed, the log shows `skip importing same version` and the existing image is started. `/app/restart` stops and starts the containers without pulling images. `/app/disable` stops the containers and keeps them and the app data.

Set `auto-update=yes` on an app to check for a new image when the app starts after a reboot. The global `auto-update` setting in `/app/settings` provides the default for installed apps. When the image has not changed, RouterOS skips the import and starts the existing image.

### Remove apps

`/app/cleanup` stops the app and removes its containers, data, and network configuration. The app entry remains, disabled. This operation cannot be undone:

```text
/app/cleanup <app>
App data will be lost, continue? [y/N]:
```

Use `/app/remove` to delete the app entry itself. Run cleanup first to remove the app data.

:::warning
Cleanup permanently deletes application data, configuration, and state. Back up any data you need before you continue.
:::

### Network settings

- `network` selects the app network. `internal` places the app behind NAT, `lan` attaches the VETH interface to the LAN bridge, and `default` uses the app's default network.
- `network-pvid` sets the PVID of the app's bridge port. The default is `1`.
- `network-outgoing-access=no` blocks outgoing connections from the app with a mangle drop rule. Please keep in mind this may interfere with your existing firewall.
- `use-https` controls whether the app uses the HTTPS reverse proxy and cloud URL or plain HTTP with a port forwarded to the router IP.

## Custom apps

Create a custom app when the catalog does not contain the service you need or when you need a different container configuration. Custom apps use the same compose YAML format as catalog apps and are marked with flag `c`. You can also publish custom apps in a custom app store.

### Create a blank app

Create an app and assign it to the LAN network:

```routeros
/app/add network=lan
```

The app is created disabled with the name `app` and no service containers. Add the YAML configuration in the terminal:

```routeros
/app/edit app yaml
```

Paste the YAML, press <kbd>Control</kbd>+<kbd>O</kbd> to save, and enable the app.

### Import a YAML file

Save the compose file, upload it to the device, and use its contents as the app YAML:

```routeros
/app/add yaml=[/file/get <filename> contents]
```

The app is created disabled. Enable it after you check the imported configuration.

### Add a custom app store

Set one or more app store URLs in `/app/settings`:

```routeros
/app/settings/set app-store-urls="<url>"
```

Each URL must return a YAML array in which every element is an app definition. Apps loaded from a custom store appear with flag `s`.

### Write YAML for a custom app

This example creates an iperf3 server from an openEuler image that already contains iperf3:

```yaml
name: openeuler-iperf
descr: openEuler container running iperf3 server
page: https://iperf.fr/
category: networking
default-credentials: none
services:
  iperf:
    image: docker.io/openeuler/iperf:latest
    ports:
      - 5201:5201:tcp
      - 5201:5201/udp:udp
    command: /bin/sh -c "iperf3 -s"
```

The image already contains `iperf3`, the ports are forwarded to the router IP, and `command` starts the server when the container starts.

To install iperf3 at container startup, use a plain base image:

```yaml
name: alpine-iperf
descr: Alpine Linux container running iperf3 server
page: https://iperf.fr/
category: networking
default-credentials: none
services:
  iperf:
    image: docker.io/alpine:latest
    command: /bin/sh -c "apk add --no-cache iperf3 && iperf3 -s"
networks:
  default:
    name: lan
    external: true
```

This example installs iperf3 and starts it at every container start. The container needs internet access to download the package. The `networks` section places the app directly on the LAN instead of forwarding ports.

To install a package only when it is missing, use a conditional command:

```yaml
command: /bin/sh -c "if ! command -v iperf3 >/dev/null 2>&1; then apk add --no-cache iperf3; fi; exec iperf3 -s"
```

### Map ports

Use `<router-port>:<container-port>` or `<router-port>:<container-port>:<name>`:

```yaml
ports:
  - 8080:80:web
  - 9000:9000:api
  - 6000:6000/udp:dns
```

Ports are TCP unless you add `/udp`. The first TCP port becomes the web port if no port is named `web`. A port named `web` gets a reverse proxy entry and a UI URL. A `web` port with no listener inside the container keeps the app in `starting`, so name the ports explicitly.

### Set a URL path

Use `url-path` to append a path to the generated app URL:

```yaml
url-path: /admin
```

The UI URL then ends with `/admin`.

## YAML reference

A YAML document defines one app. The app-level section contains metadata, and the `services` section contains one or more container definitions.

### App-level fields

| Field | Type | Description |
| :-- | :-- | :-- |
| `name` | *string* | Unique name of the app. |
| `descr` | *string* | Description of the app. |
| `page` | *string* | URL of the project page, shown as the `project-page` property. |
| `category` | *string* | Classification group shown in the app list. |
| `default-credentials` | *string* | Login credentials in `username:password` format. Informative only. |
| `icon` | *string* | URL of an icon shown in WebFig. |
| `url-path` | *string* | Path appended to the app URL, for example `/login` or `/web`. |
| `auto-update` | *boolean* | Update the app when a new image is available. |
| `supported-archs` | *list of strings* | Supported architectures: `arm`, `arm64`, `arm_v5`, and `x86`. The catalog uses this list to select apps for the device. |
| `compatible-boards` | *list of strings* | Supported board names, for example `RDS2216`. The `*` wildcard is accepted. The catalog uses this list to select apps for the device. |
| `services` | *map* | Container service definitions. At least one service is required. |
| `volumes` | *map* | Named volume declarations used by the services. |
| `secrets` | *map* | Secret names referenced with `[secret:name]` in `environment`. |
| `configs` | *map* | Configuration file declarations mounted into the services. |
| `networks` | *map* | Network declarations used by the services. |

Custom apps remain visible even when their `supported-archs` value does not match the device.

### Service fields

| Field | Type | Description |
| :-- | :-- | :-- |
| `image` | *string* | App image to use for the container. Required. |
| `container_name` | *string* | Name used for the container in `/container`. |
| `command` | *string* | Startup command executed inside the container. |
| `entrypoint` | *string* | Executable used as the container entry point. |
| `environment` | *list or map* | Environment variables passed to the container. |
| `volumes` | *list* | Mount points attached to the container. |
| `ports` | *list* | Port mappings from the router to the container. |
| `expose` | *list* | Ports exposed to other containers without publishing them on the router. |
| `restart` | *string* | Restart policy: `unless-stopped`, `always`, or `on-failure`. |
| `depends_on` | *list* | Service names that must start before this service. |
| `healthcheck` | *map* | Probe that checks whether the service is running. |
| `shm_size` | *string* | Shared memory size, for example `512mb` or `1gb`. |
| `stop_grace_period` | *string* or *int* | Timeout for graceful shutdown, for example `30s` or `0`. |
| `devices` | *list* | Hardware devices passed through to the container. |
| `user` | *string* | Linux user or UID the container runs as. |
| `hostname` | *string* | Hostname set in the container. |
| `security_opt` | *list* | Container security options. |
| `build` | *map* | Build configuration for a locally built image. |
| `secrets` | *list* | Secret names available to this service as files at `/run/secrets/<name>`. |
| `configs` | *list* | Configuration files mounted into this service. |

### Healthcheck

A health check probes the service and considers it healthy when the command exits with code 0. Use `CMD` with separate arguments for an executable:

```yaml
healthcheck:
  test: ["CMD", "wget", "-qO-", "http://localhost/"]
  interval: 30s
  retries: 3
  start_period: 30s
  timeout: 10s
```

Use `CMD-SHELL` when the command contains shell syntax such as `||` or a pipeline:

```yaml
healthcheck:
  test: ["CMD-SHELL", "wget -qO- http://localhost/ || exit 1"]
  interval: 30s
  retries: 3
  start_period: 30s
  timeout: 10s
```

With `CMD`, each list element becomes one argument. A shell expression placed in a single `CMD` argument is passed as text and fails.

### Runtime placeholders

Environment values and `default-credentials` can contain placeholders that RouterOS replaces when the app runs.

| Placeholder | Description |
| :-- | :-- |
| `[accessIP]` | IP address or hostname used to access the app from outside. |
| `[accessPort]` | Router port mapped to the app web interface. |
| `[accessProto]` | Protocol used to access the app: `http` or `https`. |
| `[containerIP]` | IP address assigned to the container. |
| `[containerInterface]` | Name of the VETH interface inside the container. The name is limited to 15 characters. |
| `[routerIP]` | IP address of the router from `/app/settings router-ip`. |
| `[networkRouterIP]` | Router IP address on the app network. |
| `[env:variable]` | Value of an environment variable of the app. |
| `[env:service:variable]` | Value of an environment variable of the named service. |
| `[secret:name]` | Value of the secret declared in the app-level `secrets` section. |

Example environment values:

```yaml
environment:
  - NEXTCLOUD_TRUSTED_DOMAINS=[accessIP]
  - APP_URL=[accessProto]://[accessIP]:[accessPort]
```

### Volumes

Add persistent data to a service:

```yaml
services:
  app:
    image: docker.io/example/app:latest
    volumes:
      - data:/data
      - appdata/conf:/etc/app
```

`data` is a named volume in the app storage. A path such as `appdata/conf` is a subdirectory of the app storage and is mounted at `/etc/app`.

### Secrets

Declare secrets in the app-level `secrets` section and reference them with `[secret:name]`. RouterOS generates the value when the app runs:

```yaml
secrets:
  db_password:
  admin_password:
services:
  db:
    image: docker.io/postgres:17
    environment:
      POSTGRES_PASSWORD: "[secret:db_password]"
  server:
    image: docker.io/example/server:latest
    environment:
      ADMIN_PASSWORD: "[secret:admin_password]"
```

To mount a secret as a file, list it under the service. The file is available at `/run/secrets/<name>`:

```yaml
services:
  server:
    image: docker.io/example/server:latest
    environment:
      DB_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
```

### Configs

Configs provide configuration files to containers as text. Declare the content in the app-level `configs` section and mount it into a service with `source`, `target`, and optional `mode`:

```yaml
configs:
  mosquitto_conf:
    content: |
      listener 1883
      allow_anonymous true
services:
  mosquitto:
    image: docker.io/eclipse-mosquitto:latest
    configs:
      - source: mosquitto_conf
        target: /mosquitto/config/mosquitto.conf
        mode: 0644
```

`source` is the name of the app-level config declaration, `target` is the path inside the container, and `mode` is the file permission.

### Networks

By default, an app runs on an internal network behind NAT and services are reached through mapped ports. To place the app directly on a network, define the default network with an external network:

```yaml
networks:
  default:
    name: lan
    external: true
```

The app then attaches its VETH interface to the LAN bridge from `/app/settings`.

### Custom app store

A custom app store is a YAML array in which every element is an app definition. The file must be reachable by the router:

```yaml
- name: code-server
  descr: Code-server is VS Code running on a remote server, accessible through the browser.
  page: https://coder.com
  category: development
  icon: https://raw.githubusercontent.com/linuxserver/docker-templates/master/linuxserver.io/img/code-server-logo.png
  default-credentials: <no_username>:password
  services:
    code-server:
      image: lscr.io/linuxserver/code-server:latest
      container_name: code-server
      user: "0:0"
      environment:
        PUID: 0
        PGID: 0
        PASSWORD: password
        PWA_APPNAME: code-server
      volumes:
        - config:/config
        - media:/data/media
      ports:
        - 8443:8443:web
```

Add more list items to publish more apps.

## App properties

The app menu has the following properties. `/app/add` creates new apps disabled.

| Property | Type | Default | Description |
| :-- | :-- | :-- | :-- |
| **auto-update** | *yes* &#124; *no* | *no* | Checks for a new image when the app starts after a reboot. |
| **check-certificate** | *yes* &#124; *no* | *yes* | Verifies the registry certificate against the router certificate store. |
| **container-command-lines** | *string* | *(empty)* | Container commands generated from the YAML. |
| **devices** | *string* | *(empty)* | Additional hardware devices passed to the container. |
| **disabled** | *yes* &#124; *no* | *yes* | Whether the app is disabled. New apps are created disabled. |
| **environment** | *string* | *(empty)* | Environment variables in `service:key=value` form. |
| **extra-mounts** | *string* | *(empty)* | Additional mount points attached to the container. |
| **firewall-redirects** | *string* | *(empty)* | Port redirects in `router-port:container-port:protocol:name` form. |
| **network** | *default* &#124; *lan* &#124; *internal* | *default* | Network used by the app. `default` uses the app's default network. |
| **network-outgoing-access** | *yes* &#124; *no* | *yes* | Allows outgoing connections from the app. When set to `no`, RouterOS adds a mangle drop rule. |
| **network-pvid** | *integer* | *1* | PVID of the app's bridge port. |
| **required-hw-devices** | *string* | *(empty)* | Hardware devices that must be present for the app to start. |
| **required-mounts** | *string* | *(empty)* | Mount directories required by the app. |
| **use-https** | *yes* &#124; *no* | *yes* | Uses HTTPS and the reverse proxy for the app URL. |
| **yaml** | *string* | *(empty)* | Compose YAML that defines the app. |

Read-only values:

| Property | Description |
| :-- | :-- |
| **app-size** | Size of the app image in MiB. |
| **app-store-url** | URL of the custom app store the app came from. |
| **data-size** | Size of the app data. |
| **default-credentials** | Default login credentials from the YAML. |
| **default-network** | Default network from the YAML. |
| **description** | App description from the YAML. |
| **interface** | VETH interface used by the app. |
| **ip-address** | IP address assigned to the VETH interface. |
| **memory-current** | Current memory use of the app. |
| **name** | App name. |
| **project-page** | Project page URL from the YAML. |
| **status** | Current startup or error state. Empty while the app is running. |
| **ui-url** | Generated URL for the app web interface. |
| **variables-to-use-in-environment** | Placeholders and their current values. |

The `/app/settings` parameters are documented in the CLI reference.

## Technical details

An enabled app creates the following objects:

- A VETH interface named `veth-app-<app>`.
- A bridge port on the internal bridge or the LAN bridge.
- For an internal network, the `internal` bridge, the `172.18.0.1/24` address, and a source NAT masquerade rule.
- One destination NAT rule for each mapped port.
- A reverse proxy rule for the `web` port when `use-https=yes`.
- One container per service. The container of an app with one service is named `app-<app>`.
- A swap file, `<disk>/swap` (about 1 GiB), added in `/disk` as a file disk with `swap=yes` when the first app is enabled.

Storage paths on the selected disk:

- `<disk>/apps/layers` holds shared image layers.
- `<disk>/apps/<app>/<service>_root` holds the container root directory.
- `<disk>/apps/<app>/<volume>` holds named volumes.
- `<disk>/apps/<app>/secret-<name>` holds secret files.
- `<disk>/apps/<app>/config-<name>` holds configuration files.

Set `router-ip` before enabling an app so that its generated URLs and environment values use the final address.

## Related topics

- [Container](/docs/containers) for manual container configuration.
- [VETH](/docs/containers/veth) for virtual Ethernet interfaces.
- [Reverse proxy](/docs/network-management/proxy/reverse-proxy#container-apps) for HTTPS app URLs.
- [Certificates](/docs/authentication-authorization-accounting/certificates) for certificate management.
- [List of available Apps](/docs/containers/apps/available-apps).
