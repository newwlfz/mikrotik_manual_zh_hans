---
sidebar_key: "authentication-authorization-accounting/certificates"
sidebar_position: 1
title: "Certificates"
description: 'Certificates in MikroTik RouterOS: create a certificate authority and sign certificates on the router, use them for services, export and import them, trust other authorities, request certificates, check revocation lists, enrol with SCEP and get public certificates with ACME.'
tags:
  - 'certificate'
  - 'crl'
  - 'trust-store'
  - 'letsencrypt'
  - 'acme'
  - 'scep'
source: https://manual.mikrotik.com/docs/authentication-authorization-accounting/certificates
captured_at: '2026-12-16T13:58:28.995Z'
translated_at: "2026-12-17T11:26:11.194Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterOS 将证书及其私钥保存在 `/certificate` 菜单中。诸如通过 HTTPS 访问的 WebFig、API、VPN 服务器和客户端、CAPsMAN、RADIUS 和 Fetch 等服务，均通过证书名称引用证书，并使用该菜单信任的颁发机构来验证其他设备的证书。

本页涵盖以下任务：

- 在路由器上创建证书颁发机构（CA），并签发服务器和客户端证书。
- 为服务分配证书。
- 为其他设备导出证书，并导入证书和密钥。
- 信任另一台设备的证书颁发机构。
- 从路由器外部的颁发机构请求证书。
- 吊销证书并检查证书吊销列表（CRL）。
- 备份证书颁发机构、恢复该机构，并将其迁移到另一台路由器。
- 使用 Simple Certificate Enrollment Protocol（SCEP）自动注册证书。
- 使用 Automatic Certificate Management Environment（ACME）客户端获取公共证书。

这些示例使用两台设备。路由器 `192.168.88.1` 是证书颁发机构，也是名称为 `router.example.com` 的 HTTPS 服务器。同一网络中的第二台 RouterOS 设备是客户端。

## 创建证书颁发机构并签发证书 {#create-a-certificate-authority-and-sign-certificates}

证书最初是一个模板。`add` 命令使用主题和密钥设置创建模板，`sign` 命令生成密钥并将模板转换为同名证书。不带 `ca` 参数签发的模板会成为自签名证书。使用 `ca` 时，由指定的颁发机构签发。

在每个模板中设置 `key-usage`。未设置该项的模板会获得所有默认用途，其中包括签发其他证书的权限。颁发机构具有 `key-cert-sign` 和 `crl-sign`，服务器证书具有 `tls-server`，客户端证书具有 `tls-client`。

客户端会将连接所用的名称或地址与服务器证书的 `subject-alt-name` 进行比较。列出访问该服务器所用的所有 DNS 名称和 IP 地址。

创建证书颁发机构、路由器 HTTPS 服务器的证书，以及一个客户端的证书：

```ros
/certificate
add name=ca common-name="Example Root CA" days-valid=3650 \
    key-usage=key-cert-sign,crl-sign
sign ca ca-crl-host=192.168.88.1
add name=router common-name=router.example.com \
    subject-alt-name=DNS:router.example.com,IP:192.168.88.1 \
    key-usage=digital-signature,key-encipherment,tls-server
sign router ca=ca
add name=client1 common-name=client1 key-usage=tls-client
sign client1 ca=ca
```

`ca-crl-host` 参数使证书颁发机构发布证书吊销列表。路由器通过 HTTP 在此地址提供该列表，且证书颁发机构的证书包含指向该列表的链接。由证书颁发机构签发的证书不包含该链接。导入证书颁发机构证书的设备可通过此链接找到该列表。路由器的 `www` 服务在 TCP 端口 80 上提供该列表：请保持该服务启用，并确保检查该列表的设备能够访问。

检查结果：

```ros
[admin@MikroTik] > /certificate/print where name~"ca|router|client1"
Flags: K - PRIVATE-KEY; L - CRL; A - AUTHORITY; I - ISSUED; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#       NAME     TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
1 KLA T ca       all          Example Root CA
2 K  I  router   all          router.example.com  DNS:router.example.com
                                                  IP:192.168.88.1
3 K  I  client1  all          client1
```

该证书颁发机构具有标志 `K`（私钥位于路由器上）、`L`（发布吊销列表）、`A`（证书颁发机构）和 `T`（受信任）。RouterOS 信任其自行创建的自签名证书颁发机构。已签发的证书具有标志 `I`（已签发），且不会被信任为证书颁发机构。

不含 `key-size` 和 `days-valid` 的模板会获得 2048 位 RSA 密钥，有效期为 365 天。对于椭圆曲线密钥，请将 `key-size` 设置为曲线名称，例如 `key-size=prime256v1`。

:::warning
删除 CA 证书时，RouterOS 也会删除它签发的所有证书。
:::

## 为服务分配证书 {#assign-a-certificate-to-a-service}

服务按名称使用证书。使用服务器证书启用路由器的 HTTPS 服务：

```ros
/ip/service
set www-ssl certificate=router disabled=no
```

检查该服务是否已配置证书：

```ros
[admin@MikroTik] > /ip/service/print where name=www-ssl
Columns: NAME, PORT, PROTO, CERTIFICATE, VRF, MAX-SESSIONS
# NAME     PORT  PROTO  CERTIFICATE  VRF   MAX-SESSIONS
0 www-ssl   443  tcp    router       main            20
```

其他服务也以相同方式引用证书。若要通过浏览器访问路由器，请参阅 [WebFig](/docs/management-tools/webfig#enable-https)。

## 导出证书 {#export-certificates}

其他设备需要证书颁发机构的证书来验证路由器，客户端则需要带有私钥的自身证书。请导出不含密钥的颁发机构证书，并以 PKCS12 文件导出带密钥的客户端证书：

```ros
/certificate
export-certificate ca file-name=example-ca
export-certificate client1 type=pkcs12 file-name=client1 \
    export-passphrase=Use-a-long-passphrase
```

文件会出现在文件列表中：

```ros
[admin@MikroTik] > /file/print where name~"example-ca|client1"
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME            TYPE       SIZE  LAST-MODIFIED
1 client1.p12     .p12 file  3316  2026-11-16 09:09:18
2 example-ca.crt  .crt file  1155  2026-11-16 09:09:18
```

- 未指定 `export-passphrase` 时，该命令仅导出证书，导出为扩展名为 `.crt` 的 PEM 文件。私钥仍保留在路由器上。
- 指定 `export-passphrase` 且使用默认 `type=pem` 时，该命令还会将私钥写入 `.key` 文件，并使用该密码短语加密。
- 使用 `type=pkcs12` 时，该命令会写入一个 `.p12` 文件，其中包含证书、其私钥以及证书颁发机构的证书，并使用密码短语加密（AES-256）。
- 未指定 `file-name` 时，文件命名为 `cert_export_<certificate name>`。

`export-certificate` 命令需要 `sensitive` 用户策略。使用 [Files](/docs/system-information-and-utilities/files) 中的一种方法下载这些文件，然后从路由器中删除它们。

## 信任证书颁发机构 {#trust-a-certificate-authority}

设备只有在信任签发证书的机构时才会验证该证书。在第二台设备上，从路由器下载并启用证书校验时会失败，并提示 `no trusted CA certificate found`，直到导入该机构证书为止。

将 `example-ca.crt` 上传到第二台设备并导入：

```ros
/certificate

     certificates-imported: 1
     private-keys-imported: 0
            files-imported: 0
       decryption-failures: 0
  keys-with-no-certificate: 0
```

导入操作会删除该文件。证书已存入证书库，并带有 `T`（受信任）标志：

```ros
[admin@MikroTik] > /certificate/print where name=example-ca
Flags: L - CRL; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME
#    NAME        TRUST-STORE  COMMON-NAME
0 LT example-ca  all          Example Root CA
```

设备必须能够解析路由器的名称。当没有 DNS 服务器知道该名称时，请添加一条静态条目：

```ros
/ip/dns/static
add name=router.example.com address=192.168.88.1
```

确认设备现在会验证路由器。仅当证书颁发机构受信任，且 URL 中的名称位于证书中时，下载才会成功：

```ros
/tool/fetch url=https://router.example.com/ output=none \
    check-certificate=yes
```

```text
  status: connecting

      status: finished
        code: 200
  downloaded: 1KiB
       total: 1KiB
    duration: 1s
```

如果 URL 中的名称不在证书中，则会失败并显示 `name verification failed`。

### 将信任限制到部分服务 {#limit-the-trust-to-some-services}

导入的证书会受所有服务信任。`trust-store` 属性可将其限制为仅受所列服务信任，而 `trusted=no` 会移除信任。只允许 `fetch` 和 `www` 服务使用该颁发机构：

```ros
/certificate
set example-ca trust-store=fetch,www
```

```ros
[admin@MikroTik] > /certificate/print where name=example-ca
Flags: L - CRL; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME
#    NAME        TRUST-STORE  COMMON-NAME
0 LT example-ca  fetch        Example Root CA
                 www
```

不在列表中的服务会拒绝由该机构签发的证书。

导入不是证书颁发机构的证书时，请在 `import` 命令中添加 `trusted=no`。

### 粘贴证书 {#paste-a-certificate}

可以将 PEM 格式的证书直接粘贴到命令行中，而无需作为文件上传。请将完整文本连同换行符放在引号中，置于 `pem=` 之后：

```ros
/certificate
add name=example-ca pem="-----BEGIN CERTIFICATE-----
MIIDKTCCAhGgAwIBAgIIYSWvMzKnLtQwDQYJKoZIhvcNAQELBQAwGjEYMBYGA1UE
...
+Aw0thQcxQIt2pwFk4LLhEQODijRmWjMPrjujInd9bMmzVJoBDeTZtCV39zv
-----END CERTIFICATE-----"
```

The example shows only the first and the last line of the certificate, with `...` for the lines between them. Paste your own certificate with all its lines. Without the line breaks the command fails with `bad PEM data`.

## 导入证书及其私钥 {#import-a-certificate-with-its-private-key}

PKCS12 文件包含证书、其密钥和证书颁发机构。将 `client1.p12` 上传到设备，并使用导出时所用的口令导入：

```ros
/certificate

    passphrase=Use-a-long-passphrase trusted=no
     certificates-imported: 1
     private-keys-imported: 1
            files-imported: 1
       decryption-failures: 0
  keys-with-no-certificate: 0
```

该证书带有 `K` 标志，因此设备可以使用它来标识自身：

```ros
[admin@MikroTik] > /certificate/print where name~"client1|example"
Flags: K - PRIVATE-KEY; L - CRL; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME
#     NAME        TRUST-STORE  COMMON-NAME
1  LT example-ca  all          Example Root CA
2 K   client1     all          client1
```

如果证书和密钥分别位于不同的 PEM 文件中，请先导入证书，再导入密钥文件。密钥会添加到其所属的证书中。加密的密钥需要 `passphrase` 参数。

`pem=` 参数也接受密钥，并且一个字符串中可以包含证书及其后的密钥。`/certificate/import` 命令可接受加密的密钥以及 `passphrase`。`/certificate/add` 命令仅接受未加密的密钥。

要将导入的私钥保留在设备上，请在 `import` 命令中添加 `no-key-export=yes`。此后使用密码短语导出该证书时，会失败并提示 `Private key export is disallowed for this entry!`。

## 从其他证书颁发机构申请证书 {#request-a-certificate-from-another-authority}

当证书颁发机构位于设备外部时，设备会生成密钥和证书请求，并由颁发机构对请求进行签名。私钥保留在设备上。

在需要证书的设备上创建模板和请求：

```ros
/certificate
add name=office common-name=office.example.com \
    subject-alt-name=DNS:office.example.com \
    key-usage=digital-signature,key-encipherment,tls-server
create-certificate-request template=office \
    key-passphrase=Use-a-long-passphrase
```

该命令写入两个文件：请求，以及使用 `key-passphrase` 加密的私钥：

```ros
[admin@MikroTik] > /file/print where name~"certificate-request"
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME                         TYPE       SIZE  LAST-MODIFIED
0 certificate-request_key.pem  .pem file  1834  2026-11-16 09:11:20
1 certificate-request.pem      .pem file  1017  2026-11-16 09:11:20
```

将 `certificate-request.pem` 发送给证书颁发机构。将密钥文件保留在设备上。

当颁发机构为 RouterOS 路由器时，将请求上传到该路由器（此处为 `office.csr`），并对其进行签名：

```ros
/certificate
sign-certificate-request file-name=office.csr ca=ca
```

新证书以请求的通用名称作为其名称：

```ros
[admin@MikroTik] > /certificate/print where name~"office"
Flags: I - ISSUED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#   NAME                TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
1 I office.example.com  all          office.example.com  DNS:office.example.com
```

将其导出：

```ros
/certificate
export-certificate office.example.com file-name=office
```

回到请求设备，上传已签名的证书（此处为 `office.crt`）。先导入证书，再导入密钥文件，然后删除模板：

```ros
/certificate

    passphrase=Use-a-long-passphrase
remove office
```

证书包含其私钥：

```ros
[admin@MikroTik] > /certificate/print where name~"office"
Flags: K - PRIVATE-KEY
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#   NAME         TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
0 K office-cert  all          office.example.com  DNS:office.example.com
```

## 吊销证书并检查吊销状态 {#revoke-a-certificate-and-check-revocation}

配置了 `ca-crl-host` 的证书颁发机构会列出其已吊销的证书。其他设备仅在启用吊销检查时使用该列表。证书颁发机构自身也仅在 `crl-use=yes` 时使用其吊销信息，例如用于其 VPN 服务器的客户端：在默认设置下，其 VPN 服务器会接受已吊销的客户端证书。

在客户端上，启用检查并下载列表：

```ros
/certificate/settings
set crl-use=yes crl-download=yes
/certificate/crl
download
```

RouterOS adds the list of an authority dynamically when the imported authority certificate contains a link to it. With `crl-use=yes`, a connection fails with `crl not found` as long as the list of the authority is not downloaded. The `crl-download` setting lets the device download and update the lists by itself, and the `download` command fetches them immediately.

On the authority, revoke the certificate:

```ros
/certificate
issued-revoke router
```

The certificate now has the `R` (revoked) flag:

```ros
[admin@MikroTik] > /certificate/print where name=router
Flags: K - PRIVATE-KEY; R - REVOKED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#    NAME    TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
0 KR router  all          router.example.com  DNS:router.example.com
                                              IP:192.168.88.1
```

On the client, download the updated list. The `REVOKED` column shows how many certificates the list contains:

```ros
/certificate/crl
download
```

```ros
[admin@MikroTik] > /certificate/crl/print
Flags: D - DYNAMIC
Columns: CERT, TRUST-STORE, LAST-UPDATE, NUM, REVOKED
#   CERT        TRUST-STORE  LAST-UPDATE          NUM  REVOKED
0 D example-ca  all          2026-11-16 14:07:24    1        1
```

Check that the client now refuses the revoked certificate:

```ros
/tool/fetch url=https://router.example.com/ output=none \
    check-certificate=yes
```

```text
  status: connecting

      status: failed
  downloaded: 0KiB

failure: SSL: ssl: cert is revoked by crl - "CN=router.example.com" (6) (/tool/fetch; line 1)
```

The HTTPS service of the authority still uses the revoked certificate. Sign a new certificate and give it to the service:

```ros
/certificate
add name=router2 common-name=router.example.com \
    subject-alt-name=DNS:router.example.com,IP:192.168.88.1 \
    key-usage=digital-signature,key-encipherment,tls-server
sign router2 ca=ca
/ip/service
set www-ssl certificate=router2
```

The client accepts the new certificate:

```ros
[admin@MikroTik] > /tool/fetch url=https://router.example.com/ output=none \
    check-certificate=yes
  status: connecting

      status: finished
        code: 200
  downloaded: 1KiB
       total: 1KiB
    duration: 1s
```

A certificate issued by an authority that publishes a revocation list cannot be removed from the authority, only revoked.

## Back up the certificate authority

The private key of the authority, the certificates it issued and their revocations are kept only on the router. A [configuration export](/docs/getting-started/configuration-management#export-the-configuration) does not contain certificates. For recovery on the same router, keep the authority in a binary [backup](/docs/getting-started/configuration-management/backup), and encrypt the backup with a password, because it contains the private keys:

```ros
/system/backup
save name=ca-backup password=Use-a-long-password
```

The command creates the file `ca-backup.backup`:

```ros
[admin@MikroTik] > /file/print where name~"ca-backup"
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME              TYPE    SIZE     LAST-MODIFIED
0 ca-backup.backup  backup  36.6KiB  2026-12-02 16:50:31
```

Download the file and keep it off the router, see [Files](/docs/system-information-and-utilities/files). Save a new backup after you sign or revoke certificates. A backup restores the private keys only on the router it was made on; for other hardware, also keep the exported keys described in the section Move the authority to another router.

To restore the authority on the same router, for example after the authority certificate was removed, upload the file to the router and load it. The router reboots with the whole configuration of the backup, so changes made after the backup are lost:

```ros
/system/backup
load name=ca-backup password=Use-a-long-password
```

After the reboot, the authority, the certificates it issued and their revocations are back:

```ros
[admin@MikroTik] > /certificate/print where name~"ca|router|client1"
Flags: K - PRIVATE-KEY; L - CRL; A - AUTHORITY; I - ISSUED, R - REVOKED
       T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#       NAME     TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
0 KLA T ca       all          Example Root CA
1 K  R  router   all          router.example.com  DNS:router.example.com
                                                  IP:192.168.88.1
2 K  I  client1  all          client1
3 K  I  router2  all          router.example.com  DNS:router.example.com
                                                  IP:192.168.88.1
```

The router serves the revocation list at the same address again, and the list still contains the revoked certificate. On the client, download the list:

```ros
/certificate/crl
download
```

```ros
[admin@MikroTik] > /certificate/crl/print
Flags: D - DYNAMIC
Columns: CERT, TRUST-STORE, LAST-UPDATE, NUM, REVOKED
#   CERT        TRUST-STORE  LAST-UPDATE          NUM  REVOKED
0 D example-ca  all          2026-12-02 16:51:26    2        1
```

`NUM` is the number of the list. The restored authority creates the list again, so the number is higher than before the restore, and `REVOKED` still counts the revoked certificate.

### Move the authority to another router

The router encrypts the private keys of the certificates with a key bound to its hardware. A backup restored on another router brings the certificates back with the `K` flag, but their private keys are unusable there:

- `export-certificate` with `export-passphrase` fails with `only certificate exported!`.
- The authority fails `issued-revoke` with `bad CA key!`, signs no certificates and serves no revocation list.

To move the authority, export it and the certificates the router uses with their private keys, and import the files on the new router. Export them while the old router works, together with the backup, and again after you sign a certificate the router uses:

```ros
/certificate
export-certificate ca file-name=ca \
    export-passphrase=Use-a-long-passphrase
export-certificate router2 file-name=router2 \
    export-passphrase=Use-a-long-passphrase
```

The command creates the files `ca.crt`, `ca.key`, `router2.crt` and `router2.key`. Download them, keep them with the backup and delete them from the router, see [Files](/docs/system-information-and-utilities/files).

Upload the files to the new router. If the new router got its configuration from a backup of the old router, first remove the restored authority, whose private key is unusable. Removing the authority also removes the certificates it signed:

```ros
/certificate
remove ca
```

Import the files. Import the server certificate with `trusted=no`, as any certificate that is not an authority:

```ros
/certificate

```

Select the imported certificate again in each setting that uses it, for example the `www-ssl` service:

```ros
/ip/service
set www-ssl certificate=router2
```

The authority and the certificate have usable private keys again:

```ros
[admin@MikroTik] > /certificate/print where name=ca or name=router2
Flags: K - PRIVATE-KEY; L - CRL; A - AUTHORITY; I - ISSUED; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#       NAME     TRUST-STORE  COMMON-NAME         SUBJECT-ALT-NAME
1 KLA T ca       all          Example Root CA
2 K  I  router2  all          router.example.com  DNS:router.example.com
                                                  IP:192.168.88.1
```

The authority certificate and its key are the same as on the old router, so devices that trust the authority need no change. The move does not keep:

- The revocations. The revocation list of the imported authority does not contain the certificates revoked before the move.
- The certificates the authority issued and that were not imported, for example `client1`. The authority no longer lists them.
- The address of the revocation list. The imported authority has no `ca-crl-host` and serves a list only after it revokes a certificate. The address of the list contains an internal number of the authority, which changes with the import, so it differs from the link in the authority certificate. Devices that check the list through the link do not find it, and with `crl-use=yes` they reject the certificates of the authority.

## Enrol certificates with SCEP

With the Simple Certificate Enrollment Protocol (SCEP), a device creates its key, sends the request to the authority over HTTP and receives the signed certificate without file transfers. A RouterOS router can be the SCEP server and the SCEP client.

On the authority, add a SCEP server for the authority certificate:

```ros
/certificate/scep-server
add ca-cert=ca path=/scep/example days-valid=365
```

Clients reach the server at `http://192.168.88.1/scep/example`. The SCEP server also uses the `www` service on TCP port 80. If the service is disabled, the certificate on the client shows the `requesting-ca-capabilities-failed` status.

Generate a one-time password for the device you enrol. A request with a valid password is signed without confirmation:

```ros
[admin@MikroTik] > /certificate/scep-server/otp/generate minutes-valid=30
  password: a0209edb24f942297d5e
```

On the client, create a template and enrol it with the password:

```ros
/certificate
add name=branch common-name=branch.example.com \
    key-usage=digital-signature,key-encipherment,tls-client
add-scep template=branch challenge-password=a0209edb24f942297d5e \
    scep-url=http://192.168.88.1/scep/example
```

Check that the client has the certificate with its key:

```ros
[admin@MikroTik] > /certificate/print where name=branch
Flags: K - PRIVATE-KEY; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME
#    NAME    TRUST-STORE  COMMON-NAME
0 KT branch  all          branch.example.com
```

On the authority, the request is listed as authorized:

```ros
[admin@MikroTik] > /certificate/scep-server/requests/print
Columns: AUTHORITY, STATUS, COMMON-NAME, CREATED
#  AUTHORITY  STATUS      COMMON-NAME         CREATED
0  ca         authorized  branch.example.com  2026-11-16 09:12:37
```

A request without a password stays in the `pending` status. Approve it on the authority with `/certificate/scep-server/requests/grant`. The client collects the certificate the next time it asks the server.

## ACME client

The ACME client gets a certificate from a public certificate authority and renews it automatically. Browsers and other devices trust such a certificate without importing anything.

### Let's Encrypt certificate

The `add-acme` command requests the certificate. Without `directory-url`, the client uses Let's Encrypt.

For the [IP Cloud](/docs/network-management/cloud#ddns) name of the router, the client proves the ownership of the name through DNS, so no port has to be open from the internet. Enable the IP Cloud DDNS service first, then request the certificate:

```ros
/certificate
add-acme name=cloud-name domain-names=[/ip/cloud/get dns-name]
```

The certificate appears in `/certificate` with the flags `K` and `a` (ACME managed). Check its status. When the certificate is issued, the status shows the time of the next renewal:

```ros
[admin@MikroTik] > :put [/certificate/get cloud-name acme-status]
next update at 2027.01.27-07:09:16
```

The command also accepts the wildcard of the IP Cloud name, `*.<name>.sn.mynetname.net`. The certificate is then valid for every name under the IP Cloud name.

The client renews the certificate when 80 % of its validity time has passed. To renew it immediately, use `/certificate/acme-renew cloud-name`.

### Certificate for your own domain name

For a name that is not an IP Cloud name, the authority validates the name over HTTP. Three conditions have to be met:

- The name resolves to the public address of the router.
- The `www` service is enabled on TCP port 80.
- TCP port 80 of the router is reachable from the internet.

Request the certificate:

```ros
/certificate
add-acme name=public-name domain-names=router.example.com
```

Check the status in the same way as for the IP Cloud name. When the validation fails, the entry stays in `/certificate` with the error as its comment, for example `http-01 challenge validation failed`. Remove the entry, correct the cause and run `add-acme` again.

:::warning
An open TCP port 80 also makes the WebFig login page of the router reachable from the internet. When the IP Cloud name is enough, use it: it needs no open port.
:::

## Built-in trust store authorities

RouterOS contains a list of public root certificate authorities. Services use the list to verify public servers without importing a certificate, for example [Fetch](/docs/system-information-and-utilities/fetch) with `check-certificate=yes` or [DNS over HTTPS](/docs/network-management/dns).

The authorities are listed in `/certificate/builtin`.

### Settings

The `builtin-trust-store` setting in `/certificate/settings` selects the services that use the list:

- `default` - the services in the read-only `current-defaults` setting: `fetch`, `mqtt`, `email`, `netwatch`, `container`, `lora`, `wiliot`, `dns`, `www` and `reverse-proxy`.
- A list of services, for example `fetch,dns` - only these services.
- `untrusted` - no service. Every authority then has to be imported.

### List of built-in CAs

The following list of built-in CAs is available on all architectures except SMIPS.

| Organization | Common Name | Subject ID |
| :-- | :-- | :-- |
| Amazon | Amazon Root CA 1 | `8418CC8534ECBC0C94942E08599CC7B2104E0A08` |
| DigiCert Inc | DigiCert Assured ID Root CA | `45EBA2AFF492CB82312D518BA7A7219DF36DC80F` |
| DigiCert Inc | DigiCert Assured ID Root G2 | `CEC34AB99955F2B8DB60BFA97EBD56B59736A7D6` |
| DigiCert Inc | DigiCert Assured ID Root G3 | `CBD0BDA9E1980551A14D37A28379CE8D1D2AE484` |
| DigiCert Inc | DigiCert Global Root CA | `03DE503556D14CBB66F0A3E21B1BC397B23DD155` |
| DigiCert Inc | DigiCert Global Root G2 | `4E2254201895E6E36EE60FFAFAB912ED06178F39` |
| DigiCert Inc | DigiCert Global Root G3 | `B3DB48A4F9A1C5D8AE3641CC1163696229BC4BC6` |
| DigiCert Inc | DigiCert High Assurance EV Root CA | `B13EC36903F8BF4701D498261A0802EF63642BC3` |
| DigiCert, Inc. | DigiCert TLS ECC P384 Root G5 | `C151455059AB3EE72C5AFA2022120780887C116A` |
| DigiCert, Inc. | DigiCert TLS RSA4096 Root G5 | `51331CED3640AF17D325CD6968F2AF4E233EB341` |
| DigiCert Inc | DigiCert Trusted Root G4 | `ECD7E382D2715D644CDF2E673FE7BA98AE1C0F4F` |
| GlobalSign | GlobalSign | `3DE629489BEA07CA21444A26DE6EDED283D09F59` |
| GlobalSign nv-sa | GlobalSign Root CA | `607B661A450D97CA89502F7D04CD34A8FFFCFD4B` |
| GlobalSign | GlobalSign | `8FF04B7FA82E4524AE4D50FA639A8BDEE2DD1BBC` |
| GlobalSign | GlobalSign | `AE6C05A39313E2A2E7E2D71CD6C7F07FC86753A0` |
| GlobalSign nv-sa | GlobalSign Root E46 | `310A908FB6C69DD2444B80B5A2E61FB1124F1B95` |
| GlobalSign nv-sa | GlobalSign Root R46 | `035CAB738187A8CCB0A6D594E2369649FF05992C` |
| GoDaddy.com, Inc. | Go Daddy Root Certificate Authority - G2 | `3A9A8507106728B6EFF6BD05416E20C194DA0FDE` |
| SSL Corporation | SSL.com Root Certification Authority ECC | `82D1857330E73504D38E0292FBE5A4D1C421E8CD` |
| Sectigo Limited | Sectigo Public Server Authentication Root E46 | `D122DA4C59F14B5F2638AA9DD6EEEB0DC3FBA961` |
| Sectigo Limited | Sectigo Public Server Authentication Root R46 | `5673586495F9921AB0122A046279A14015882149` |
| The USERTRUST Network | USERTrust ECC Certification Authority | `3AE10986D4CF19C29676744976DCE035C663639A` |
| The USERTRUST Network | USERTrust RSA Certification Authority | `5379BF5AAA2B4ACF5480E1D89BC09DF2B20366CB` |
| Internet Security Research Group | ISRG Root X1 | `79B459E67BB6E5E40173800888C81A58F6E99B6E` |
| Internet Security Research Group | ISRG Root X2 | `7C4296AEDE4B483BFA92F89E8CCF6D8BA9723795` |
| ISRG | Root YE | `A3C8265A8EA14CD03563FC9B23C83AAE56F34F56` |
| ISRG | Root YR | `DEE75B60D0226D40287D3F0D01FEA4B552B45194` |

### SMIPS built-in CAs

SMIPS devices have a reduced built-in CA trust store:

| Organization | Common Name | Subject ID |
| :-- | :-- | :-- |
| DigiCert Inc | DigiCert Global Root G2 | `4E2254201895E6E36EE60FFAFAB912ED06178F39` |
| Internet Security Research Group | ISRG Root X1 | `79B459E67BB6E5E40173800888C81A58F6E99B6E` |
| Internet Security Research Group | ISRG Root X2 | `7C4296AEDE4B483BFA92F89E8CCF6D8BA9723795` |
| ISRG | Root YE | `A3C8265A8EA14CD03563FC9B23C83AAE56F34F56` |
| ISRG | Root YR | `DEE75B60D0226D40287D3F0D01FEA4B552B45194` |

## Technical details

- The `sign` command keeps the name of the template.
- An imported certificate is trusted unless the `import` command has `trusted=no`.
- The `import` command reports how many certificates and private keys it imported.
- A certificate with a weak RSA public exponent (7 or lower) continues to work. It is marked with the comment `key uses insecure RSA public exponent!` in `/certificate/print`. Replace such a certificate with one that has a stronger key.
- Certificate checks compare the validity dates with the clock of the device. Set the clock, for example with the [NTP client](/docs/system-information-and-utilities/ntp), before you rely on them.

For all properties and commands, see [`/certificate`](/docs/cli-reference/certificate), [`/certificate/settings`](/docs/cli-reference/certificate/settings), [`/certificate/crl`](/docs/cli-reference/certificate/crl), [`/certificate/builtin`](/docs/cli-reference/certificate/builtin) and [`/certificate/scep-server`](/docs/cli-reference/certificate/scep-server) in the CLI reference.
