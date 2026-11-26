# Xinghuo HMI Wi-Fi Integration

**Firmware upgrade/downgrade reference for Xinghuo T1 and T5 HMIs used with industrial sewing machines.** The goal is to enable the controller's Wi-Fi network list, join a factory network, and investigate connectivity to XinghuoLANServer.

![Xinghuo HMI Wi-Fi Integration banner](images/banner.png)

> [!IMPORTANT]
> This is an independent field guide, not an official Xinghuo or JUKI service manual. Firmware must match the exact controller hardware and OEM configuration. Back up machine parameters and sewing data, keep the machine safely out of production during updates, and follow the manufacturer's recovery instructions. A failed or incompatible firmware update can make the controller unusable or alter machine behavior.

## Overview

The repository contains firmware packages for **T1 and T5 HMIs**, plus mainboard firmware packages for the **CS01, K001, and IS01** board families. These are different hardware targets; do not select firmware by HMI type alone. Verify the exact installed board model/revision and OEM compatibility before flashing.

| HMI workflow | Mainboard firmware | HMI/interface firmware | Reported outcome |
| --- | --- | --- | --- |
| T1 / CS01 | `TZD_CS01_V218.TFL` | `XH_HMI_T1_V172.fcav` | Wi-Fi scanning works and SSID list is shown in the reported setup |
| T5 | Not required for the reported workflow | `XH_HMI_T5_V113.xha` | Wi-Fi SSID list is shown |

**Important distinction:** Seeing available Wi-Fi networks is **not** proof that the HMI has joined a network, obtained an IP address, or connected to XinghuoLANServer. Those are separate validations.

![Integration architecture](images/architecture.png)

## Firmware inventory

| Target | Firmware filename | Purpose / notes |
| --- | --- | --- |
| T1 / CS01 mainboard | `TZD_CS01_V218.TFL` | Mainboard firmware used in the documented T1 Wi-Fi workflow |
| K001 mainboard | `TZD_K001_V218.TFL` | Firmware package for a K001 mainboard |
| IS01 mainboard | `TZD_IS01_V218.TFL` | Firmware package for an IS01 mainboard |
| T1 interface | `XH_HMI_T1_V172.fcav` | HMI/interface firmware for T1 |
| T5 interface | `XH_HMI_T5_V113.xha` | HMI/interface firmware for T5 |

The repository stores firmware packages under `firmware/`, organized by HMI type where applicable. **K001 and IS01 packages are board-specific** and should only be used with the corresponding compatible mainboard. Their inclusion does not establish that they are needed for the T1/T5 Wi-Fi procedure described below. A filename or version number alone does not establish compatibility.

Obtain and verify firmware through the official **[Xinghuo CNC Technology & Download Center](https://www.xhcnc.cn/technology.html)** or the machine supplier. Check the package against the exact controller hardware and OEM configuration before use.

## Prerequisites and safety

Before changing any firmware:

1. Identify and photograph the **machine model**, **mainboard model/revision** (CS01, K001, or IS01), **HMI type (T1 or T5)**, and currently installed firmware versions.
2. Confirm the selected package is approved for the exact installed hardware and OEM configuration. Never cross-flash firmware between board families or HMI types.
3. Export or back up machine settings, sewing patterns/templates, and other configuration through the manufacturer's supported method.
4. Keep a copy of the original firmware and the manufacturer's recovery instructions. Plan downtime and maintain uninterrupted power throughout flashing.
5. Use the documented HMI menu procedure below for the **interface firmware** update. The mainboard firmware update and transfer method are not established by the available screenshots; follow the OEM procedure for the specific board.
6. Keep the machine out of production until HMI communication, machine parameters, emergency stop, homing, and a controlled test cycle have all been validated by qualified personnel.

## HMI interface firmware update — photographed procedure (T5 example)

The following touchscreen sequence is documented from a **T5 HMI** on 2026-11-11. Use it when the corresponding menus are present on your machine; menu wording or workflow may differ on T1. This procedure applies to **HMI/interface firmware only**, not mainboard packages.

### Step 1 — Open Menu

From the **Home** screen, tap **Menu** (bottom left).

![Step 1: Home screen — Menu](images/upgrade-step-1-home.jpg)

### Step 2 — Open Assist Setting

On the **Menu** screen, tap **Assist Setting**.

![Step 2: Menu — Assist Setting](images/upgrade-step-2-menu.jpg)

### Step 3 — Open System Upgrade

From **Assist Setting**, tap **System Upgrade**.

![Step 3: Assist Setting — System Upgrade](images/upgrade-step-3-assist-setting.jpg)

### Step 4 — Select Interface and the firmware file

On **System Upgrade**, choose **Interface** in the dropdown at the left. Locate the correct firmware file in the file list and tap the filename to select it. The example shows `XH_HMI_T5_V113.xha`.

![Step 4: System Upgrade — Interface and file list](images/upgrade-step-4-system-upgrade.jpg)

### Step 5 — Start the interface update

Confirm that the intended firmware file is highlighted, then tap the **Interface** button at the **bottom center** to start the upgrade or downgrade. Do **not** confuse this with the left-hand **Interface** dropdown.

![Step 5: Selected firmware — bottom Interface button](images/upgrade-step-5-select-firmware.jpg)

### Step 6 — Allow the update and restart

Wait for the firmware process to complete. The HMI **may restart automatically**, or a restart may be required according to the device's prompts. **Do not interrupt power during the update.** After restart, verify the displayed HMI firmware version and confirm normal machine communication.

**Visible versions in the photographed T5 example:** mainboard `V.CS01.201` and interface `V2.1.2312.29 T5.113`. This supports the field observation that the T5 route uses an interface update without a mainboard update in that setup; it does not establish compatibility for other board models.

> [!CAUTION]
> The screenshots show the menu path and firmware selection, not a completed flashing operation or a verified server login. Confirm exact firmware compatibility, retain backups, and follow OEM instructions.

## T1 HMI — upgrade/downgrade workflow (~10 minutes)

**Reported order: compatible CS01 mainboard first, then T1 HMI interface.** K001 and IS01 firmware files in this repository are not substitutes for the CS01 package in this workflow.

```text
T1 HMI + compatible CS01 mainboard
              │
              ▼
1. Mainboard firmware
   TZD_CS01_V218.TFL
              │
              ▼
2. HMI / interface firmware
   XH_HMI_T1_V172.fcav
              │
              ▼
3. Restart as required by vendor procedure
              │
              ▼
4. Open Wi-Fi settings and scan for networks
              │
              ▼
5. Verify SSID list → connect → record IP
```

**Steps:**

1. Verify that the mainboard belongs to the compatible **CS01** family and record its firmware version.
2. Using the manufacturer's approved procedure, update or change the **mainboard** firmware with `TZD_CS01_V218.TFL`. Allow the update and any required restart to finish.
3. Using the approved **T1 HMI** update procedure, install `XH_HMI_T1_V172.fcav`. Allow the update and any required restart to finish.
4. Open the network/Wi-Fi settings on the T1 interface and check whether the available SSIDs appear.
5. Connect to a dedicated test network and record the results in the validation table below.

**Field observation:** An earlier T1 V174 test exposed a Wi-Fi menu but could not initially find networks; a subsequent mainboard update allowed scanning. The workflow documented here uses the CS01 mainboard package followed by the T1 interface package. This observation is specific to the tested setup.

## T5 HMI — upgrade/downgrade workflow (~3 minutes)

**Only the HMI interface update is needed in the reported T5 workflow.**

```text
T5 HMI
  │
  ▼
1. HMI / interface firmware
   XH_HMI_T5_V113.xha
  │
  ▼
2. Restart as required by vendor procedure
  │
  ▼
3. Open Wi-Fi settings and scan for networks
  │
  ▼
4. Verify SSID list → connect → record IP
```

**Steps:**

1. Confirm the controller has a **T5 HMI**, and record its installed firmware version.
2. Follow the [photographed HMI interface update procedure](#hmi-interface-firmware-update--photographed-procedure-t5-example) to select and install `XH_HMI_T5_V113.xha` using the bottom **Interface** button.
3. Let the update and any required restart complete; verify the resulting HMI firmware version.
4. Open Wi-Fi settings, verify that the SSID list appears, and test connection to a dedicated network.

> [!WARNING]
> “Upgrade/downgrade” describes changing to the specified tested version, which may be higher or lower than the currently installed version. It **does not** mean every earlier or later firmware is compatible. Do not infer the correct update path for K001 or IS01 from the CS01/T1 or T5 workflow; follow the specific board vendor procedure.

## Connect to factory Wi-Fi and XinghuoLANServer — photographed procedure

After completing the appropriate [T1](#t1-hmi--upgradedowngrade-workflow-10-minutes) or [T5](#t5-hmi--upgradedowngrade-workflow-3-minutes) firmware process, follow the **actual touchscreen sequence** documented in the photos. The labels below describe this observed setup; confirm settings with your network administrator.

### Step 1 — Open Menu

From the **Home** screen, tap **Menu** at the bottom-left corner.

![Wi-Fi step 1: Home screen](images/wifi-step-1-home.jpg)

### Step 2 — Open Assist Setting

Tap **Assist Setting** from the **Menu** screen.

![Wi-Fi step 2: Menu screen](images/wifi-step-2-menu.jpg)

### Step 3 — Open Network Setting

On the **Assist Setting** screen, tap **Network Setting** (upper-right button).

![Wi-Fi step 3: Assist Setting](images/wifi-step-3-assist-setting.jpg)

### Step 4 — Select Wireless Network, then tap WiFi

Set **Network Type** to **Wireless Network**, then tap **WiFi** (bottom row). The photographed screen also shows the **Machine address**, **Server IP**, **Server port**, **Save**, and **Login** controls.

![Wi-Fi step 4: Network Setting](images/wifi-step-4-network-setting.jpg)

### Step 5 — Select a Wi-Fi network

The **Select Wireless Network** screen lists visible SSIDs. Tap **Refresh** if the desired network is missing, then select the factory Wi-Fi network that is allowed to reach XinghuoLANServer.

![Wi-Fi step 5: Choose SSID](images/wifi-step-5-select-network.jpg)

### Step 6 — Enter the wireless password and connect

In the **Please enter the wireless key** dialog, confirm the selected **SSID**, enter its password in **Key**, and tap **Connect**. After the HMI completes the connection attempt, tap **Return** to go back to Network Setting.

![Wi-Fi step 6: SSID and password dialog](images/wifi-step-6-enter-password.jpg)

### Step 7 — Configure the XinghuoLANServer IP and port

Back on the **Network Setting** screen (shown in **Step 4**), enter the address and port for **your own reachable XinghuoLANServer**. For the photographed factory setup:

| HMI field | Photographed example | Notes |
| --- | --- | --- |
| **Network Type** | `Wireless Network` | Use the Wi-Fi connection |
| **Machine address** | Existing machine-specific value | **Do not copy another HMI's address** |
| **Server IP** | `10.5.2.223` | Example factory LAN server address |
| **Server port** | `6002` | Example factory LAN server port |
| **Save** | Button | Save updated network configuration |
| **Login** | Button | Attempt to connect/login to server |

![Step 7: Network Setting screen for server IP and port](images/wifi-step-4-network-setting.jpg)

Tap **Save**, then tap **Login**. Check the HMI for a successful connection indication and confirm the machine appears online in **XinghuoLANServer**. The HMI and server need network reachability; visibility of an SSID alone is insufficient.

> [!NOTE]
> `10.5.2.223:6002` is specific to the photographed installation—not a universal Xinghuo default. SSIDs shown in the photos are examples; a network name containing `5G` does not by itself establish the Wi-Fi band or compatibility.

### Connection verification record

| Verification | Result |
| --- | --- |
| HMI, mainboard family, and firmware versions recorded | ☐ |
| SSID appears in scanned network list | ☐ |
| HMI reports successful Wi-Fi connection | ☐ |
| IP address assigned, if viewable | ☐ |
| Network Type set to `Wireless Network` | ☐ |
| Machine address preserved | ☐ |
| Site-specific server IP and port saved | ☐ |
| Login succeeds | ☐ |
| Machine appears online in XinghuoLANServer | ☐ |
| Machine data available for monitoring | ☐ — not yet established |

### Connection flow

```text
JUKI sewing machine + Xinghuo controller
                │
        T1 or T5 HMI
                │
          Factory Wi-Fi
                │
       Factory LAN / routing
                │
                ▼
    XinghuoLANServer (example)
       10.5.2.223 : 6002
                │
      Confirm login / online status
                │
                ▼
   Optional monitoring / MES integration
            (not yet verified)
```

**Scope:** This guide documents firmware packages, the reported Wi-Fi procedures, and the observed HMI server-settings screen. It does not establish whether XinghuoLANServer provides MQTT, HTTP, database access, or a supported integration API.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| T1 Wi-Fi menu appears, but no networks | Verify that compatible **CS01 mainboard firmware** was updated first and that HMI/mainboard versions are compatible; test near a 2.4 GHz access point. |
| Mainboard firmware package does not match board | Stop. Confirm the board model/revision; CS01, K001, and IS01 packages are board-specific and must not be interchanged. |
| T1 update fails or HMI does not communicate | Stop; verify OEM firmware compatibility, backups, and approved recovery instructions. |
| T5 Wi-Fi menu/list missing | Confirm the installed HMI is **T5** and the approved `XH_HMI_T5_V113.xha` update completed. |
| Network appears but connection fails | Check credentials, security settings, access-point compatibility, and signal. |
| Connected but no IP address | Check DHCP, isolation rules, and access-point logs. |
| Wi-Fi connected but XinghuoLANServer login fails | Check **Network Type**, server IP/port, server listener, routing, firewall and server-side machine registration; review HMI/server error messages. |
| IP works but no XinghuoLANServer connection | Confirm `Save` then `Login` were used and verify the correct site-specific server address/port. Obtain vendor protocol documentation if the problem persists. |

## Repository structure

```text
xinghuo-hmi-wifi-integration/
├── .github/
│   └── workflows/
│       └── docs-check.yml
├── README.md
├── firmware/
│   ├── T1/
│   │   ├── TZD_CS01_V218.TFL
│   │   ├── TZD_K001_V218.TFL
│   │   ├── TZD_IS01_V218.TFL
│   │   └── XH_HMI_T1_V172.fcav
│   └── T5/
│       ├── TZD_IS01_V218.TFL
│       └── XH_HMI_T5_V113.xha
└── images/
    ├── banner.png
    ├── architecture.png / architecture.svg
    ├── upgrade-step-1-home.jpg … upgrade-step-5-select-firmware.jpg
    └── wifi-step-1-home.jpg … wifi-step-6-enter-password.jpg
```

Firmware packages are stored in the repository under `firmware/`. The K001 and IS01 files are mainboard firmware, not HMI/interface firmware; select only the package matching the actual board. The repository also contains documentation images and a workflow that checks README links and selected firmware references.

## Licensing, attribution & disclaimer

This repository is an **independent technical guide** and is not affiliated with, approved by, or endorsed by Xinghuo CNC or JUKI. Xinghuo firmware belongs to its respective rights holder(s); obtain it from authorized sources and comply with the applicable terms. Hardware names and trademarks belong to their owners.

**Repository license: none specified at present.** The absence of a repository license does not grant blanket permission to reuse this guide, and no third-party firmware is licensed by this repository.

Firmware changes can alter machine behavior. Work only on authorized equipment, follow manufacturer safety instructions, and validate all safety functions before returning the machine to service.
