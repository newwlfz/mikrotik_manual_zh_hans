---
sidebar_key: "mobile-networking/dual-sim-application"
sidebar_position: 2
title: "Dual SIM Application"
description: 'The page describes how to configure and automate SIM card switching in MikroTik RouterOS for dual SIM LTE devices, including initial setup steps, roaming status checks, and sample scripts to switch between home/roaming networks based on LTE connection state.'
tags:
  - 'ltm'
  - 'scripting'
source: https://manual.mikrotik.com/docs/mobile-networking/dual-sim-application
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:45:14.631Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## 摘要 {#summary}

第一个脚本示例展示了在 LtAP mini 设备检测到移动漫游时，如何在 SIM 卡槽之间切换。这对于移动车载应用很有用：汽车、公交车或火车可能驶出国境，此时应使用两张 SIM 卡（一张用于归属网络，另一张用于漫游网络）。由于 RouterOS 的 LTE 监控中提供漫游状态（仅在漫游时显示），因此可以在 RouterOS 脚本中利用该状态相应地更换 SIM 卡。

第二个脚本示例展示了在当前选中的 SIM 卡丢失移动连接时，如何在 SIM 卡之间切换。

**注意：** 请记住，这些只是如何使用双 SIM 卡槽的示例。对于实际生产环境，应进行充分测试，因此请根据需要优化并添加新功能。

## 初始设置 {#initial-settings}

首先，请确保已为每张 SIM 卡正确设置 LTE 网络参数（由移动网络运营商提供）。可以使用默认 APN 配置文件，也可以创建两个单独的配置文件，请参阅此链接 - [LTE/5G#Quicksetupexample](/docs/mobile-networking/lte-5g#quick-setup-example)。本示例使用默认 APN 配置文件。

之后，使用以下命令启用数据漫游，以便连接到其他国家的数据提供商。这样可以跟踪漫游状态。

```ros
/interface/lte/set [find name=lte1] allow-roaming=yes

```

然后，选择哪些 SIM 插槽用于归属网络和漫游网络。在本示例中，归属网络使用“down”插槽，漫游网络使用“up”插槽。部分设备型号（如 SXT）的 SIM 插槽名称为“a”和“b”，而不是“up”和“down”。使用以下命令在活动插槽之间切换。

## RouterOS v6 版本中的命令 {#command-in-routeros-v6-version}

```ros
/system/routerboard/modem/set sim-slot=down

```

## RouterOS v7 版本中的命令 {#command-in-routeros-v7-version}

```ros
/interface/lte/settings/set sim-slot=down

```

切换 SIM 卡槽后，LTE 调制解调器将重启。它可能需要一些时间才能完全初始化（取决于调制解调器和主板，大约 30 秒），因此请务必测试调制解调器。

## Roaming script example

Now create a script that will run with a scheduler. This script will go through a few key points:

- Check if the LTE interface is initialized (shown in `/interface/lte` ), otherwise, try a power reset.
- Check if an LTE connection is established (the interface is in a "running" state), otherwise create a log entry and simply wait for the next scheduler.
- Read the currently used LTE slot and decide whether to change SIM slots based on roaming status.

Let's call this script "roamingScript", and see below the source:

```ros
{
# Setup and read current values, "up" SIM slot will be used for roaming, "down" for home network
:global simSlot [/interface/lte/settings/get sim-slot]
:global timeoutLTE 60
:global timeoutConnect 60

# Wait for LTE to initialize for maximum "timeoutLTE" seconds
:local i 0
:local isLTEinit false
:while ($i<$timeoutLTE) do={
    :foreach n in=[/interface/lte/find] do={:set $isLTEinit true}
    :if ($isLTEinit=true) do={
        :set $i $timeoutLTE
    }
    :set $i ($i+1)
    :delay 1s
}

# Check if LTE is initialized, or try power-reset the modem
:if ($isLTEinit=true) do={
    # Wait for LTE interface to connect to mobile network for maximum "timeoutConnect" seconds
    :local isConnected false
    :set $i 0
    :while ($i<$timeoutConnect) do={
        :if ([/interface/lte/get [find name="lte1"] running]=true) do={
            :set $isConnected true
            :set $i $timeoutConnect
        }
        :set $i ($i+1)
        :delay 1s
    }
    # Check if LTE is connected
    if ($isConnected=true) do={
        :local Info [/interface/lte/monitor lte1 once as-value]
        :local isRoaming ($Info->"roaming")
        # Check which SIM slot is used
        :if ($simSlot="down") do={
            # If "down" (home) slot, check roaming status
            :if ($isRoaming=true) do={
                :log info message="Roaming detected, switching to SIM UP (Roaming)"
                /interface/lte/settings/set sim-slot=up
            }
        } else={
            # Else "up" (roaming) slot, check roaming status
            :if (!$isRoaming=true) do={
                :log info message="Not roaming, switching to SIM DOWN (Home)"
                /interface/lte/settings/set sim-slot=down
            }
        }
    } else={
        :log info message="LTE interface did not connect to network, wait for next scheduler"
    }
} else={
    :log info message="LTE modem did not appear, trying power-reset"
    /system/routerboard/usb/power-reset duration=5s
}
}

```

## Failover script example

Now create a script that will run with a scheduler. This script will go through a few key points:

- Check if the LTE interface is initialized (shown in `/interface/lte`), otherwise, try a power reset.
- Check if an LTE connection is established (the interface is in a "running" state), otherwise, create a log entry and simply wait for the next scheduler.
- Read the currently used LTE slot and make a decision whether to change SIM slots based on interface status.

**Note:** Keep in mind that the SIM slot will only be changed if the current one is not able to connect to the network. If you need to switch back to the main SIM card, you need to schedule another action that does it at a certain time. It is not possible to know if the other SIM card is in service without switching back to it.

Let's call this script "failoverScript", and see below the source:

```ros
{
# Setup and read current values
:global simSlot [/interface/lte/settings/get sim-slot]
:global timeoutLTE 60
:global timeoutConnect 60

# Wait for LTE to initialize for maximum "timeoutLTE" seconds
:local i 0
:local isLTEinit false
:while ($i<$timeoutLTE) do={
    :foreach n in=[/interface/lte/find] do={:set $isLTEinit true}
    :if ($isLTEinit=true) do={
        :set $i $timeoutLTE
    }
    :set $i ($i+1)
    :delay 1s
}

# Check if LTE is initialized, or try power-reset the modem
:if ($isLTEinit=true) do={
    # Wait for LTE interface to connect to mobile network for maximum "timeoutConnect" seconds
    :local isConnected false
    :set $i 0
    :while ($i<$timeoutConnect) do={
        :if ([/interface/lte/get [find name="lte1"] running]=true) do={
            :set $isConnected true
            :set $i $timeoutConnect
        }
        :set $i ($i+1)
        :delay 1s
    }
    # Check if LTE is connected
    if ($isConnected=false) do={
    # Check which SIM slot is used
        :if ($simSlot="down") do={
            # If "down" slot, switch to up
        :log info message="LTE down, switching slot to UP"
            /interface/lte/settings/set sim-slot=up
    }
        :if ($simSlot="up") do={
            # If "up" slot, switch to down
        :log info message="LTE down, switching slot to DOWN"
            /interface/lte/settings/set sim-slot=down
            }
        } else={
            # Else "running"
            :if ($isConnected=true) do={
                :log info message="LTE UP"
            } else={
        :log info message="LTE interface did not connect to network, wait for next scheduler"
        }
    } 
    } else={
    :log info message="LTE modem did not appear, trying power-reset"
    /system/routerboard/usb/power-reset duration=5s
}
}
```

## Setting up scheduler

Lastly, create your scheduler that will run the previously created script. Choose a proper scheduler interval, so two or more events do not overlap with each other. For this example above, 3 minutes will be enough.

```ros
/system/scheduler/add interval=3m on-event=roamingScript name=Roaming

```

```ros
/system/scheduler/add interval=3m on-event=failoverScript name=Failover

```

Keep in mind that a "home" SIM card will consume some roaming data because changing SIM slots does not happen instantly.
