---
title: "WWAN and GNSS priority automatization"
source: https://manual.mikrotik.com/docs/7.24/mobile-networking/bg77-modem-at-commands/wwan-and-gnss-priority-automatization
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T19:00:22.695Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

# 概述 {#overview}

蜂窝连接和 GNSS 无法同时工作（BG77 模块中的 WWAN 和 GNSS 接收链路共用某些硬件模块，这意味着该模块不支持 WWAN 和 GNSS 并发运行）。因此引入了 ***at+qgpscfg="priority",(0-1)*** 命令。借助该命令，可以手动更改其中一方的优先级。

***at+qgpscfg="priority",0*** 命令设置 **GNSS 的最高优先级**。

***at+qgpscfg="priority",1*** 命令设置 **LTE（WWAN）的最高优先级**。

在实际应用中，手动更改优先级并不方便，因此，如需自动更改优先级，建议使用下文所示的方法。

:::info
从 7.1rc3 固件版本开始，可以查看设备上次获取 NMEA 数据（GPS 数据）的时间。此信息可用于故障排查。可在 CLI 中使用命令“system gps monitor once”检查该参数。“data-age”参数表示设备上次收到 NMEA 消息的时间。
:::

## 未检测到出站流量时自动切换到 GNSS {#automatic-switch-to-gnss-when-no-outgoing-traffic-is-detected}

可通过 ppp profile 的“**on-down**”脚本、“**idle-timeout**”功能和 PPP 接口的“**dial on demand**”设置实现自动化。

启用后，BG77 调制解调器在有互联网流量时将使用蜂窝数据（在此期间不接收 GNSS 坐标），并在未检测到互联网流量时自动启用 GPS 接收。

**Idle-timeout** 参数指定链路在无活动时经过多长时间后被终止。

**On-down** 脚本字段允许配置一个脚本，每次 PPP 接口断开时都会运行该脚本（包括在 **idle-timeout** 无活动超时之后）。该脚本会将调制解调器的优先级设置为 GNSS 接收。

**Dial-on-demand** 可确保 PPP 接口仅在存在出站流量时才尝试建立连接（此外，调制解调器会自动设置 WWAN/蜂窝连接的优先级）。这可确保在 **idle-timeout** 发生后，除非检测到出站数据包，否则不会自动重新建立连接。

通过组合这三个功能，可以实现以下场景：

- 当存在出站流量时，PPP 接口将处于 up 状态（因为“**dial on demand**”），并将优先级设置为蜂窝连接。此时会发送用于 WWAN 优先级的 PPP 接口调制解调器初始化 AT 命令（该命令在 PPP 接口的 `modem-init="AT+QGPSCFG="priority",1"` 设置下配置）。在此期间，将不会接收 GPS 坐标。
- 如果在“**idle-timeout**”无活动时间过后未检测到流量，PPP 接口将转为 down 状态，并且由于“**dial on demand**”设置，在检测到出站数据包之前不会建立连接。此时会运行“**on-down**”脚本，将 WWAN 优先级切换为 GNSS 优先级。
要实现该场景，只需添加一个新的 PPP 配置文件：

```ros
/ppp profile add idle-timeout=30s name=BG77 on-down="/interface ppp-client at-chat [find where modem-init=\"AT+QGPSCFG=\\\"priority\\\",1\"] input=\"AT+QGPSCFG=\\\"priority\\\",0\""
```

上述示例创建了一个名为“BG77”的新配置文件，将 **idle-timeout** 设置为 30 秒，并启用 **on-down** 脚本，该脚本将发送 GNSS 优先级 AT 命令。

之后，请确保将此新建的配置文件应用到 PPP 接口：

```ros
/interface ppp-client set profile=BG77 0
```

并确认已应用（`profile=BG77`）：

```ros
/interface ppp-client print
Flags: X - disabled; R - running 
0 R name="ppp-out1" max-mtu=1500 max-mru=1500 mrru=disabled port=modem data-channel=2 info-channel=2 
apn="internet" pin="" user="" password="" profile=BG77 phone="" dial-command="ATDT" 
modem-init="AT+QGPSCFG="priority",1" null-modem=no dial-on-demand=yes add-default-route=yes 
default-route-distance=1 use-peer-dns=yes keepalive-timeout=30 allow=pap,chap,mschap1,mschap2 
```

## 使用脚本和调度器切换到 GNSS {#switch-to-gnss-using-scripts-and-scheduler}

下面的脚本应配合调度器进行配置。调度器将确保脚本每 ***x*** 小时/分钟启动一次（按需设置）。

```
:global lat
:global lon
:global spd
:global alt
/interface ppp-client set ppp-out1 disabled=yes
log info ("disabling WWAN to get GPS coordinates")
/interface ppp-client at-chat ppp-out1 input="AT+QGPSCFG=\"priority\",0"
log info ("enabling priority for GPS")
###the time in the delay below is the time that the device will wait for to get the coordinate fix
delay 32000ms
log info ("reading GPS coordinates")
/system gps monitor once do={
:set $lat $("latitude")
:set $lon $("longitude")
:set $spd $("speed")
:set $alt $("altitude")
}
:set $spd [:pick $spd 0 [find $spd " km"]]
:set $alt [:pick $alt 0 [find $alt "m"]]
if ($lat != "none") do={\
log info ("enabling priority back to WWAN")
/interface ppp-client at-chat ppp-out1 input="AT+QGPSCFG=\"priority\",1"
log info ("enabling WWAN")
/interface ppp-client set ppp-out1 disabled=no
delay 1000ms
###if dial on demand is enabled
###/ping 1.1.1.1 count=1
#the delay below waits for 5 seconds for the ppp connection to get established - this time can differ based on the signal strength
delay 5000ms
log info ("posting coordinates via fetch")
/tool fetch http-method=post output=user http-header-field="content-type:application/json" http-data="[\
{\
                \"payload\":{\
                             \"lat\":$lat,\
                              \"lng\":$lon,\
                               \"speed\":$spd,\
                                \"altitude\":$alt\
                                    }\
    }\
]" url="https://change-this-URL-accordingly"}\
else={
log info ("could not read GPS coordinates...enabling back WWAN")
/interface ppp-client at-chat ppp-out1 input="AT+QGPSCFG=\"priority\",1"
/interface ppp-client set ppp-out1 disabled=no
delay 1000ms
###if dial on demand is enabled
###/ping 1.1.1.1 count=1
}
```

如果启用了“dial on demand”，请取消脚本中 ping 行“/ping 1.1.1.1 count=1”的注释（删除“###”），因为如果没有出站流量 → ppp 接口将无法建立连接。

What this script is going to do is it going to disable ppp interface, send the GNSS priority command and wait for 32 seconds until the device gets the coordinates (it is the time/period that is suggested for the Quectel modem to get the coordinate fix). You can alter this time based on your preference and signal strength. Each individual case might be unique. After a 32-second delay, if the coordinates were successfully received (if latitude does not equal "none" but equals any other value), the script will send a WWAN priority command, enable back the ppp interface, and use "/tool fetch" to post the coordinates to the configured HTTP server. If the coordinates were not received after a 32-second delay (if latitude is going to be "none"), the script is going to send WWAN priority command and enable back the ppp interface without posting any results.

Do not forget to alter the "/tool fetch" part of the script accordingly to your HTTP server configuration/requirement.

You can also use MQTT instead of HTTP post. In order to do that, change the "/tool fetch" part of the configuration from:

```
/tool fetch http-method=post output=user http-header-field="content-type:application/json" http-data="[\
{\
                \"payload\":{\
                             \"lat\":$lat,\
                              \"lng\":$lon,\
                               \"speed\":$spd,\
                                \"altitude\":$alt\
                                    }\
    }\
]" url="https://change-this-URL-accordingly"}\
```

To MQTT:

```
/iot mqtt publish broker="AWS" topic="my/test/topic" message="{\
                                 \"lat\":$lat,\
                                  \"lng\":$lon,\
                                   \"speed\":$spd,\
                                    \"altitude\":$alt \                                
  }"}\
```

Alter the broker, topic, and message as you see fit. You can find more information on how to configure MQTT following the link.

For example, if the MQTT server/broker is AWS, the posted result would look like this:

![](/img/f483ecce75148524.webp)

## Switch to GNSS when no outgoing traffic is detected using scripts and scheduler

The 1st script is used to check whether there is any traffic and to switch the priority back and forth based on that.

The 2nd script can be used to enable WWAN priority and to publish the GPS coordinates to the server of your choice. You can use any supported protocol, like HTTPS post (fetch) or MQTT to post the coordinates.

### 1st script

This script below will automatically create a scheduler:

```
/system scheduler
add name="GPS/WWAN enabler" on-event=":delay 30s\r\
    \n\r\
    \n:local pppName ppp-out1\r\
    \n:local pppModemInitInit \"AT+QGPSCFG=\\\"priority\\\",1\"\r\
    \n:local gpsCmd \"AT+QGPSCFG=\\\"priority\\\",0\"\r\
    \n:local idleCount 5\r\
    \n\r\
    \n\r\
    \n:local pppStats\r\
    \n:local pppStatsPrev\r\
    \n:local pppStatsReset\r\
    \n:local idleCounter\r\
    \n\r\
    \n:while (true) do={\r\
    \n\r\
    \n:if ( \\\r\
    \n  [/interface ppp-client get \$pppName running] \\\r\
    \n  && [/system gps get enabled] \\\r\
    \n  && [/interface ppp-client get \$pppName dial-on-demand] \\\r\
    \n  && \$pppModemInitInit=[/interface ppp-client get \$pppName modem-init]\
    \_) \\\r\
    \n  do={\r\
    \n    :set pppStats [:toarray ([/interface print stats as-value where name\
    =ppp-out1]->0)] \r\
    \n    :if ( \\\r\
    \n      \$pppStats->\"rx-packet\"=\$pppStatsPrev->\"rx-packet\" \\\r\
    \n      && \$pppStats->\"tx-packet\"=\$pppStatsPrev->\"tx-packet\" ) \\\r\
    \n      do={\r\
    \n        :set idleCounter (\$idleCounter+1)\r\
    \n:put (\"debug: idle \".\$idleCounter)\r\
    \n        :if ( \\\r\
    \n          \$idleCounter>=\$idleCount \\\r\
    \n          && \$pppStats->\"rx-packet\"!=\$pppStatsReset->\"rx-packet\" \
    \\\r\
    \n          && \$pppStats->\"tx-packet\"!=\$pppStatsReset->\"tx-packet\" )\
    \_\\\r\
    \n          do={\r\
    \n            :set pppStatsReset \$pppStats\r\
    \n            :set idleCounter 0\r\
    \n            :log info (\$pppName.\" idling - reseting dial-on-demand, pr\
    ioritizing GPS\")\r\
    \n            /interface ppp-client set \$pppName disabled=yes\r\
    \n            :do { /interface ppp-client at-chat \$pppName input=\$gpsCmd\
    \_} \\\r\
    \n                on-error={\r\
    \n:put (\"debug: GPS at-chat error\")                \r\
    \n                  :set idleCounter 0\r\
    \n                  :set pppStatsReset ({})\r\
    \n                  }\r\
    \n            /interface ppp-client set \$pppName disabled=no\r\
    \n            }\r\
    \n          :delay 1s\r\
    \n        } \\\r\
    \n      else={\r\
    \n:put (\"debug: no idle\")      \r\
    \n        :set idleCounter 0\r\
    \n        :set pppStatsPrev \$pppStats\r\
    \n        :delay 1s \r\
    \n        }\r\
    \n    } \\\r\
    \n  else={\r\
    \n:put (\"debug: unsupported config\")\r\
    \n    :set idleCounter 0\r\
    \n    :set pppStatsReset ({})\r\
    \n    :delay 1s\r\
    \n    }\r\
    \n}" policy=\
    ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon \
    start-time=startup
```

Copy all the lines above and paste them into a new script. Run the script and you will create a "scheduler". You can check the "scheduler" under System>Scheduler>"GPS/WWAN enabler".

The raw script looks like this:

```
:local pppName ppp-out1
:local pppModemInitInit "AT+QGPSCFG=\"priority\",1"
:local gpsCmd "AT+QGPSCFG=\"priority\",0"
:local idleCount 5
:local pppStats
:local pppStatsPrev
:local pppStatsReset
:local idleCounter
:while (true) do={
:if ( \
  [/interface ppp-client get $pppName running] \
  && [/system gps get enabled] \
  && [/interface ppp-client get $pppName dial-on-demand] \
  && $pppModemInitInit=[/interface ppp-client get $pppName modem-init] ) \
  do={
    :set pppStats [:toarray ([/interface print stats as-value where name=ppp-out1]->0)] 
    :if ( \
      $pppStats->"rx-packet"=$pppStatsPrev->"rx-packet" \
      && $pppStats->"tx-packet"=$pppStatsPrev->"tx-packet" ) \
      do={
        :set idleCounter ($idleCounter+1)
:put ("debug: idle ".$idleCounter)
        :if ( \
          $idleCounter>=$idleCount \
          && $pppStats->"rx-packet"!=$pppStatsReset->"rx-packet" \
          && $pppStats->"tx-packet"!=$pppStatsReset->"tx-packet" ) \
          do={
            :set pppStatsReset $pppStats
            :set idleCounter 0
            :log info ($pppName." idling - reseting dial-on-demand, prioritizing GPS")
            /interface ppp-client set $pppName disabled=yes
            :do { /interface ppp-client at-chat $pppName input=$gpsCmd } \
                on-error={
:put ("debug: GPS at-chat error")                
                  :set idleCounter 0
                  :set pppStatsReset ({})
                  }
            /interface ppp-client set $pppName disabled=no
            }
          :delay 1s
        } \
      else={
:put ("debug: no idle")      
        :set idleCounter 0
        :set pppStatsPrev $pppStats
        :delay 1s 
        }
    } \
  else={
:put ("debug: unsupported config")
    :set idleCounter 0
    :set pppStatsReset ({})
    :delay 1s
    }
}
```

In order for the script to work, a few conditions must be met.

The first condition is that both ppp interface (Interfaces>Interface) and GPS (System>GPS) must be enabled and work simultaneously. You may need to disable ppp before enabling GPS because they both use the same serial port. When both GPS and ppp are enabled, make sure that the second condition is met.

The second condition is that AT command "***AT+QGPSCFG="priority",1***" is configured for the ppp interface under the "Modem Init" field:

![](/img/9ee14b1061e7bca1.webp)

What this is going to do, is send a WWAN priority command whenever ppp connection gets successfully established.

Lastly, the third condition, is that "dial on demand" is enabled for the ppp interface:

![](/img/95433141e4a71f06.webp)

This is required because otherwise, when "dial on demand" is disabled → ppp interface will automatically send the AT command with a WWAN priority setting (attempt to establish the connection), whenever the port is enabled back on. When "dial on demand" is enabled → after the interface gets enabled back on, ppp connection will not be established and the AT command for WWAN priority will not be sent until outgoing packets are detected.

When all 3 conditions are met → the script is going to do the following:

The script is going to compare "counters" to figure out whether there is traffic present or not (based on Tx packets and Rx packets for the ppp interface). If there is no traffic, the "counter" goes up, and when it reaches the "idleCount", ppp interface is disabled, enabled back on, and the GNS priority command is sent. During this time, if there is still no outgoing traffic present, GPS coordinates should be updated (under System>GPS). As soon as any traffic is detected, the "counter" is reset and the WWAN priority command is sent by establishing ppp connection.

Once all 3 conditions are met and the scheduler is ready, reboot the device for the script to take action.

### 2nd script

The second script is used to collect GPS coordinates and send them further to the server.

```
:global lat
:global lon
:global spd
:global alt
/system gps monitor once do={
:set $lat $("latitude")
:set $lon $("longitude")
:set $spd $("speed")
:set $alt $("altitude")
}
:set $spd [:pick $spd 0 [find $spd " km"]]
:set $alt [:pick $alt 0 [find $alt "m"]]
:if ($lat != "none") do={
/ping 1.1.1.1 count=1
:delay 3000ms;
/tool fetch http-method=post output=user http-header-field="content-type:application/json" http-data="[\
{\
                \"payload\":{\
                             \"lat\":$lat,\
                              \"lng\":$lon,\
                               \"speed\":$spd,\
                                \"altitude\":$alt\
                                    }\
    }\
]" url="https://change-this-URL"}\
else={log info ("could not read GPS coordinates")}
```

The script is going to "read" GPS coordinates, and if latitude could be "read" successfully (if latitude does not equal "none" but equals any other value), ping "1.1.1.1" once (to generate outgoing traffic), wait for 3 seconds for the ppp connection to get established and initiate "/tool fetch" (HTTP post). Otherwise, if latitude could not be determined (when the script was initiated), nothing will happen (you will see a log message that the device could not read GPS coordinates).

You can change the "delay" line in the script to the actual time that it takes your device to successfully establish a ppp (CAT-M/NB-IoT) connection with the ISP.

You can set up a scheduler to run the script whenever you like.

The "/tool fetch" part of the script should be configured accordingly to your server settings.

You can also use MQTT instead of HTTP post. If you wish to do that, change the "/tool fetch" part, from:

```
/tool fetch http-method=post output=user http-header-field="content-type:application/json" http-data="[\
{\
                \"payload\":{\
                             \"lat\":$lat,\
                              \"lng\":$lon,\
                               \"speed\":$spd,\
                                \"altitude\":$alt\
                                    }\
    }\
]" url="https://change-this-URL-accordingly"}\
```

To:

```
/iot mqtt publish broker="AWS" topic="my/test/topic" message="&#123;\
                                 \"lat\":$lat,\
                                  \"lng\":$lon,\
                                   \"speed\":$spd,\
                                    \"altitude\":$alt \                                  
  }"}\
```

Do not forget to alter the broker, topic, and message as you see fit. You can find more information on how to configure MQTT following the link.

For example, if the MQTT server is AWS, the result would look like this:

![](/img/f483ecce75148524.webp)
