# Fort Firewall User Guide

<!-- guide-version: 3.21.5 -->

*Applies to Fort Firewall 3.21.5.*

Fort Firewall is a firewall for Windows 7 and later. It allows or blocks network access *per program*. It can also filter by address, port, protocol, direction, network area and network profile, and limit bandwidth.

Fort uses its own Windows Filtering Platform (WFP) driver; it does not configure Windows Defender Firewall.

## Contents

*Getting started*
- [Overview](#overview)
- [Installation](#installation)
- [Getting around: tray icon and My Fort](#getting-around-tray-icon-and-my-fort)

*How it works*
- [How Fort decides](#how-fort-decides)
- [Filter modes](#filter-modes)
- [Ask to Connect](#ask-to-connect)

*Features*
- [Programs](#programs)
- [Groups](#groups)
- [Speed Limits](#speed-limits)
- [Time Periods](#time-periods)
- [Zones](#zones)
- [Rules](#rules)
- [Proxies](#proxies)
- [Interfaces](#interfaces)
- [Traffic, connections and Filter Simulator](#traffic-connections-and-filter-simulator)

*Reference*
- [Options reference](#options-reference)
- [Security](#security)
- [Command line](#command-line)
- [Limits](#limits)

*Help*
- [Common tasks](#common-tasks)
- [Troubleshooting](#troubleshooting)
- [Further documentation](#further-documentation)

> [!TIP]
> Most windows open from the tray menu (right-click the Fort icon) or from the tool bar of the [My Fort](#main-window) window. Most windows also have these buttons in the top-right corner:
> - a cog button, which opens **Options**;
> - a chart button, which opens **Traffic**; its arrow opens the **Statistics** menu (**Traffic**, **Activity**, **Connections**, **Connections History**, **Filter Simulator**);
> - a menu button, which opens the tray menu;
> - on the windows that can be docked into My Fort, an arrow button, which opens the window's menu: **Dock to My Fort**, **Help** and **Close**. See [Docking](#docking).
>
> **F1** opens the window's section of this guide; in **Options** and the Edit Program dialog, the section of the current tab; in My Fort, the section of the focused panel.

---

## Overview

Fort identifies the program behind every connection by its executable path. It then decides whether to allow or block the connection: see [How Fort decides](#how-fort-decides).

<img width="1178" alt="2026-10-05_150758" src="https://github.com/user-attachments/assets/7642412e-c4fa-41d5-8b12-820deec9476e" />

### Main features

- Per-program **Allow** / **Block** / **Ask** / **Kill Process**.
- **Ask to Connect**: a connection is paused till you allow or block it.
- Wildcard paths and rules inheritance from parent processes.
- Per-service filtering for `svchost.exe`.
- **Groups**, **Speed Limits** and **Time Periods** (schedules).
- **Zones**: address lists, including downloadable block lists.
- Text-based **Rules**.
- Traffic statistics, the live **Activity** of the programs' connections, a connection log with block reasons, and live **Traffic Graphs**, also in the taskbar.
- The **My Fort** window, into which the other windows dock as panels.
- A **Filter Simulator**, which shows how Fort would decide on a connection.
- Password protection and a command line.

### Components

| Component | Role |
|---|---|
| Driver (`fortfw.sys`) | Makes every allow/block decision and shapes traffic. |
| Windows Service (`FortFirewallSvc`) | Recommended. Owns the driver and databases, and keeps filtering when no one is signed in. |
| User interface (`FortFirewall.exe`) | The tray icon and windows. A client of the service when the service is installed. |

---

## Installation

### Step by step guide to install the software
![fort_installation](https://github.com/tnodir/fort/assets/77551811/38924bb3-7baf-45db-a853-4fd970fcc77e)

### Requirements

Download the installer from [Releases](https://github.com/tnodir/fort/releases/latest):

| Installer | Windows | CPU |
|---|---|---|
| `FortFirewall-<version>-windows10-x86_64.exe` | 10 (1809+), 11 | x64 |
| `FortFirewall-<version>-windows10-arm64.exe` | 10 on ARM (2004+), 11 on ARM | ARM64 |
| `FortFirewall-<version>-windows-x86.exe` | 7 SP1, 8, 8.1, 10, 11 | x86 or x64 |

You also need:

- *Windows 10 and later:* Memory integrity (HVCI) must be off. See [below](#hvci--memory-integrity).
- *Windows 7:* update KB4474419, for SHA-2 driver signatures.
  - On a new install, the x86 installer checks whether Windows can verify the driver's signature.
  - If it cannot, the installer points you to KB4474419.
- *Administrator rights* to install the driver. Without the Windows Service, Fort must also *run* as Administrator.
- *Fort 3.21.0 and older:* also the *Microsoft Visual C++ Redistributable*, see the [FAQ](FAQ#fort-firewall-3210-or-older-fails-to-start-due-to-a-missing-dll).

> [!NOTE]
> The installer's Windows-version, HVCI and KB4474419 checks run only on a *new* install, not on an upgrade.

### HVCI / Memory integrity

The Fort driver is a signed loader. It loads the verified driver image into memory that is both writable and executable, which Windows Memory integrity (HVCI) forbids.

On a new install, the installer stops with *"This program is not compatible with HVCI (Core Isolation)."* if HVCI is on. If HVCI is turned on later, Windows blocks the driver, and Fort shows *"The Driver isn't started: Memory Integrity (HVCI) is enabled!"* with the steps below and a link to the HVCI wiki page.

*To turn it off:*

1. Open Windows Security (Windows 11: Settings ▸ Privacy & security ▸ Windows Security).
2. Go to Device security ▸ Core isolation details.
3. Set Memory integrity to Off.
4. Restart Windows.

The [HVCI wiki page](https://github.com/tnodir/fort/wiki/HVCI) has the details.

<img width="1026" alt="2026-10-05_151154" src="https://github.com/user-attachments/assets/235da87c-e60e-4457-ad6d-31454bfa5f62" />

> [!CAUTION]
> Turning Memory integrity off removes a layer of kernel protection. If your organization's policy requires HVCI, get approval first.

### Installer options

| Task | Default | Effect |
|---|---|---|
| **Create a desktop shortcut** | On | Adds a desktop shortcut. |
| **Windows Explorer integration** | On | Adds **Fort Firewall ...** to the right-click menu of `.exe` files. See [Programs](#windows-explorer-integration). |
| **Windows Service** | On | Installs and starts `FortFirewallSvc`. On a new install it also sets **Auto-run:** to **For all users**. Recommended. |
| **Portable** | Off | Portable mode. See [below](#portable-mode). |

You can change the service, Explorer integration and auto-run later in the [Installation](#installation-window) window.

<img width="499" alt="2026-10-05_151323" src="https://github.com/user-attachments/assets/b92df2c8-3f9f-40f6-acff-da2526b7531a" />

### Quick start

1. Turn off Memory integrity (Windows 10+). Install with **Windows Service** on.
2. The [Setup Wizard](#setup-wizard) opens. Fort starts in **Auto-Learn** mode: every new program is allowed and added to the list.
   - Auto-Learn lasts for **Auto-learn duration:** (1 minute by default) after the service starts.
   - Start your usual Internet programs now.
3. Then Fort switches to **Ask to Connect**. The connections of the programs not in the list, or marked with an alert, are paused till you allow or block them. See [Ask to Connect](#ask-to-connect).
4. Open **Programs**. Allow the programs you trust and block the rest.
5. If something doesn't work, check **Connections**. See [Troubleshooting](#troubleshooting).
6. Optional: enable update checks. See [Updating](#updating).

### Setup Wizard

The **Setup Wizard** helps to make the main choices. It opens at the first start with a new configuration, and can be opened again from the main window's **Window ▸ Setup Wizard** menu. An update from an older version doesn't open it.

| Page | What you choose |
|---|---|
| **Filter Mode** | The [Filter Mode](#filter-modes) and **Auto-learn duration:**. |
| **Basic Services** | The Windows services to add to the Programs list as allowed: DNS Client (`Dnscache`), Windows Time (`W32Time`) and Cryptographic Services (`CryptSvc`). |
| **DNS** | **Filter DNS**, the **DNS provider:** and the blocklists of **Block the names of the lists:**: **OISD Big**, **StevenBlack Hosts**, **HaGeZi Microsoft Tracker**, **OISD NSFW Small** and **Sinfonietta Gambling**. A checked list is added as a [Zone](#hosts-zones) to the **Block Zones** and downloaded on **Finish**, and checks **Zones Downloader** on the next page; unchecking one removes its Zone from the **Block Zones**, the Zone itself stays. See [DNS tab](#dns-tab). Needs the Windows Service. |
| **Schedule** | Which of the tasks run on a schedule: **Fort Firewall Update Checker**, **Countries Downloader** and **Zones Downloader**. See [Schedule tab](#schedule-tab). |

- Use **Back**, **Next** or the buttons on the left to move between the pages.
- Nothing is applied until **Finish**, which is enabled on the last page. **Cancel** or closing the window leaves the settings as they are, and the wizard doesn't open by itself again. Auto-Learn goes on while the wizard is open, so it may end before you finish.
- **Basic Services:** a service you have blocked in the Programs list is unchecked; an already allowed one can't be unchecked here. Some of these services may share a process with other ones: the checked ones get their own processes after a restart of the computer. That needs administrator rights or the Windows Service.

### Portable mode

Fort keeps its data in a `Data` folder next to `FortFirewall.exe`. It recognizes portable mode by a `README.portable` file in the same folder. The driver still needs Administrator rights.

A portable copy can use the Windows Service too: **Installation ▸ Windows Service ▸ Install** also installs the driver, and then Fort runs without Administrator rights. **Remove** removes both. On **Quit**, such a copy asks *"Remove the Windows Service and the Driver before quitting?"*: **Yes** removes them (with a UAC prompt) and quits, **No** just quits, **Cancel** keeps Fort running.

There is no uninstaller. To remove portable Fort:

1. Run Fort as Administrator and use **Installation ▸ Portable ▸ Uninstall**.
2. Choose **Quit** from the tray menu and wait for Fort to exit.
3. Delete the folder.

### Updating

1. In **Options ▸ Schedule**, enable **Fort Firewall Update Checker**. It is off by default; the interval is daily.
2. When a release is found, a *"New version vX.Y.Z available!"* notification opens the [Updates](#updates-window) window. My Fort's **Help ▸ Check for Updates** opens it too.
3. There, use **Download**, then **Install**, which runs the installer's wizard, or **Install Silently**, which installs the new version without questions and restarts Fort. **Check for Updates** checks right away.

Fort starts a downloaded installer only if its SHA-256 checksum matches the one of the release on GitHub. The **Updates** window shows why a download or an installation failed; the reason of a failed check is in the tool tip of the task's last run in **Options ▸ Schedule**.

**Options ▸ Options ▸ Auto Update** has three switches, all off by default:

| Option | Effect |
|---|---|
| **Auto-download new version** | Downloads a new release when it is found. |
| **Auto-install after download** | Installs it silently after downloading. |
| **Keep current version** | Keeps the current release available in **Updates** for download or reinstall when no newer release exists, and keeps its downloaded installer. |

<img width="676" alt="2026-10-05_151527" src="https://github.com/user-attachments/assets/42eecf59-02b6-4d20-b210-bf4b04b56a7f" />

### Where Fort stores its data

| Setup | Configuration, programs, statistics | Per-user UI settings |
|---|---|---|
| With the Windows Service | `%ProgramData%\Fort Firewall` | `%LOCALAPPDATA%\Fort Firewall` |
| Without the service | `%LOCALAPPDATA%\Fort Firewall` | same folder |
| Portable | `Data` next to `FortFirewall.exe` | same folder |

To move these folders:

- `-p <folder>` moves the main profile. Statistics and cache follow it; per-user UI settings do not.
- To move each folder separately, set these keys in `FortFirewall.exe.ini` next to the executable:
  - `global/profileDir`
  - `global/statDir`
  - `global/cacheDir`
  - `global/userDir`

### Uninstalling

Use Windows Settings ▸ Apps, or the Start-menu uninstall shortcut.

- At the end, the uninstaller asks **Delete config & data files?**. The default answer is No.
- **Yes** deletes `%ProgramData%\Fort Firewall` and your `%LOCALAPPDATA%\Fort Firewall`.
- With **Check password on Uninstall**, the installer and uninstaller ask for the Fort password. See [Security](#security).

---

## Getting around: tray icon and My Fort

### Tray icon

| Icon | Meaning |
|---|---|
| *Teal* | Normal. |
| *Red cross overlay* | Filtering is off, or the driver is not available. Turn off **Show Disabled Icon** in **Options ▸ Interface ▸ Tray** to hide it. |
| *Orange* | Internet or LAN traffic is blocked. |
| *Red* | Internet and LAN traffic are blocked. |
| *Black with red F* | All traffic is blocked, except broadcast while **Filter Local Addresses** is off. |
| *Yellow triangle overlay* | A new program was alerted. It clears when you open Programs or the alert window. |

The icons can be replaced by your own: see [Custom icons](https://github.com/tnodir/fort/wiki/Custom-icons).

Hovering over the icon shows a popup with the state, instead of a tooltip:

| Row | Shows |
|---|---|
| **Filter** | **Enabled** or **Disabled**: the **Filter Enabled** switch. |
| **Driver** | **Installed** or **Not Installed**. |
| **Filter Mode** | See [Filter modes](#filter-modes). |
| **Block Traffic** | The global block mode. |
| **Snooze Alerts** | **Enabled** or **Disabled**. |
| **My IP** | The public IP address with its country and city, by [ip-api.com](https://ip-api.com). Shown only with **Show My IP** on in **Options ▸ Interface ▸ Tray** (off by default): the address is requested on showing the popup, at most once a minute. |

Windows remembers whether the icon is shown on the taskbar or among the hidden icons by Fort's executable path: a copy in another folder, e.g. a portable one, has its own setting.

Default clicks (change them in **Options ▸ Interface ▸ Tray**):

| Click | Action |
|---|---|
| **Single Click** | **Show Programs Or Alert Window** |
| **Ctrl + Single Click** | **Show Options** |
| **Middle Click** | **Show Traffic** |
| **Right Click** | **Show Tray Menu** |

### Tray menu

| Item | Description |
|---|---|
| **My Fort**, **Programs** | Open these windows. |
| **Options** ▸ | The **Options**, **Rules**, **Zones**, **Groups**, **Speed Limits**, **Time Periods**, **Proxies**, **Interfaces** and **Services** windows. |
| **Statistics** ▸ | The **Traffic**, **Activity**, **Connections**, **Connections History** and **Filter Simulator** windows. |
| **Graphs** ▸ | **Traffic Graph** and the other graphs: each item shows or hides its graph. **Graphs** opens the [Graphs](#traffic-graphs) window. |
| **Filter Enabled** | The master switch for *network* filtering. |
| **Snooze Alerts** | Stops the alert window from opening automatically. |
| **Block Traffic** ▸ | The global block modes. |
| **Filter Mode** ▸ | See [Filter modes](#filter-modes). |
| **Default Proxy** ▸ | **Off** or a proxy: see [Default Proxy](#default-proxy). Shown while proxies exist. |
| Group and Rule items | Toggle Groups, and Rules that have **Tray Menu** set. |
| **Quit** | Closes the UI. |

Notes on the menu:

- **Services** needs admin rights or the Windows Service.
- **Kill Process** and **Kill child processes** keep working while **Filter Enabled** is off.
- With **Snooze Alerts** on, notifications and sounds still occur.
- **Block Traffic** offers **No Block**, **Block Internet Traffic**, **Block LAN Traffic**, **Block Internet and LAN Traffic** and **Block All Traffic**.
- After **Quit**, filtering continues if the service is installed. Without the service, Fort's program settings stop applying.
- While Fort is locked by its password, or while **Options** is open, these items are disabled: **Filter Enabled**, **Snooze Alerts**, **Block Traffic**, **Filter Mode** and the Group items.

<img width="164" alt="2026-10-05_151911" src="https://github.com/user-attachments/assets/43f3b7a4-a02f-4a95-9af9-a023a9e0102d" />

### Main window

The main window is named **My Fort**. It opens from the tray menu's **My Fort**, by the **Show My Fort** click action, by `-c home show`, or by starting `FortFirewall.exe` again while Fort is running. It holds the other windows docked as panels (see [Docking](#docking)); with no panels, it shows a hint how to add them.

The menu bar:

| Menu | Items |
|---|---|
| **File** | **Lock**, **Unlock** (see [Password](#password)), **Backup** ▸ (see below), **Quit**. |
| **Tools** | **Review Alerts**: opens the alert window. See [Alerts](#alerts). |
| **Window** | [**Setup Wizard**](#setup-wizard), **Installation** (see [below](#installation-window)), **Reset Layout** (see [Docking](#docking)). |
| **Help** | **Help** (F1); the links **Profile**, **Logs**, **Service Logs** (with the service) and **Releases**, which open these folders and the releases' page; **Check for Updates** (see [below](#updates-window)); **About**. |

The tool bar has, from the left:

- the tray menu's switches: **Filter Enabled**, **Snooze Alerts**, **Block Traffic** and **Filter Mode**, whose buttons show the selected mode's icon;
- **Lock** and **Unlock**; **Lock** is disabled with the hint **No Password** while no password is set;
- the **Installation** button, which opens the [Installation](#installation-window) window; its icon is gray while the driver isn't installed;
- the Options, Statistics and menu buttons, as in the other windows;
- the **Panels** menu (the plus button), which docks the windows as panels (see [Docking](#docking)); it is disabled while the password is required.

The tray menu's items keep their hot keys in My Fort, and the windows opened from its menus follow the tray's **Switch Window visibility** option.

**File ▸ Backup** ▸ has these choices; they are disabled while the password is required:

> [!WARNING]
> - **Export** saves the options, Programs, Rules, Zones, Groups, Speed Limits, Time Periods, Proxies and the traffic statistics to a folder, but not the Connections, Connections History and Activity logs.
>   - Of a Zone from a local file, only the file's path is saved: copy the file yourself. The downloaded Zones are downloaded again if needed.
>   - On another computer, check the programs' paths, e.g. the ones with the user's name.
>   - The Proxies' passwords are saved as plain text: keep the folder private.
> - **Import** *replaces* all of these with the backup. All the windows are closed, My Fort too, and restored by the backup's settings.
> - **Import new programs** only adds programs whose path is not yet in the list, and leaves existing entries unchanged.
>   - The added programs keep basic flags, such as the Allow/Block action, and are marked as alerts.
>   - They lose their Groups, Zones, Rule, Speed Limits and custom icon. Review and reassign those.

Also:

- Closing My Fort closes its panels, but not the windows opened separately. **Esc** doesn't close it.
- While the tray icon is hidden, My Fort opens on startup (**Options ▸ Interface ▸ My Fort ▸ Auto-Show Window**), and closing it quits Fort.
- My Fort itself isn't password-protected: its panels are restored on its opening, but stay disabled till the password is entered.
- Without the service and Administrator rights, Fort cannot access the driver: at startup it offers to install the Windows Service.

#### Docking

These windows can be docked into My Fort as panels: **Programs**, **Services**, **Rules**, **Traffic**, **Activity**, **Connections**, **Connections History**, **Zones**, **Groups**, **Speed Limits**, **Proxies**, **Interfaces** and **Time Periods**. **Activity** is docked by default. Their variants, such as a program's Program Connections window, and the edit dialogs are always separate windows.

- The tool bar's **Panels** menu lists these windows and ticks the docked ones: tick a window to open it as a panel, untick it to close the panel.
- To dock a window, you can also use **Dock to My Fort** in its window menu (the arrow button in its top-right corner). To undock a panel, use **Undock from My Fort** in its title bar, or drag the panel by its title bar out of My Fort: it becomes a window there.
- Drag a panel by its title bar to place it beside another panel or onto it, as a tab.
- **Window ▸ Reset Layout** gathers the open panels into one group of tabs.
- A window opens where it was last: docked or separate. My Fort reopens its panels as they were.
- A panel's title bar shows the window's own controls, e.g. the search field, and its window menu: **Undock from My Fort**, **Help**, **Close**. A panel hides its Options, Statistics and menu buttons: the tool bar has them.
- **Ctrl+Tab** and **Ctrl+Shift+Tab** switch to the next and the previous tab of the current panel's group. The same hot key set in **Options ▸ Interface** takes precedence.
- A panel's shortcuts work while the focus is in it. **Esc** closes only a separate window.

### Installation window

Opens from My Fort's **Window ▸ Installation** or its tool bar's **Installation** button. It has four sections:

| Section | Contents |
|---|---|
| **Driver** | Status, **Reinstall**, and **Remove** (shown only without the service). |
| **Windows Service** | **Install** or **Remove**. Without Administrator rights, Windows asks for them (UAC). |
| **Portable** | **Uninstall** (portable mode only). |
| **Integration** | **Windows Explorer integration**, **Control Panel: Sounds integration**, **Auto-run:** (**Disabled** / **For current user** / **For all users**). |

The driver, portable and all-users controls require Administrator rights. The window is password-protected.

### Updates window

Opens from My Fort's **Help ▸ Check for Updates**, from the new version's notification, or by a double click on the **Fort Firewall Update Checker** task in **Options ▸ Schedule**. It shows **New Version** with the release's notes, **Current Version** (with **Keep current version**), or **No Update**, and the **Download**, **Install**, **Install Silently** and **Check for Updates** buttons. **Install Silently** and the **Open Folder** button, which opens the folder of the downloaded installer, are shown once the installer is downloaded. See [Updating](#updating). The window is password-protected.

**Help ▸ About** shows Fort's version, copyright and home page.

---

## How Fort decides

The driver checks each new connection (inbound or outbound, IPv4 or IPv6) in this order. *The first step that decides wins.* The **Reason** column in [Connections](#connections) shows which step decided. The [Filter Simulator](#filter-simulator) shows it for a connection you describe, without making it.

*Which program:* a connection belongs to the process that made it. Two kinds of the System's (PID 4) packets are given to the process that sent them, so its program's settings decide them and the Connections show it:

- the packets injected by another driver for a program, e.g. by WinDivert for zapret's `winws.exe` or GoodbyeDPI: allow such a program in **Programs**. Their **Reason**'s tooltip shows **Injected Packets**;
- the ICMP echo requests, e.g. of `ping` and `tracert`.

The packets the System sends on its own stay the System's.

| # | Step | Configure in | Reason shown |
|:-:|---|---|---|
| 1 | Loopback and broadcast are allowed (see note 1) | **Options ▸ IP Addresses** | *not logged* |
| 2 | **Filter Enabled** off: allow everything | Tray, **Options** | *not logged* |
| 3 | **Block All Traffic** | Tray, **Options** | *not logged* |
| 4 | **Block ports 53 and 853 for other programs:** outbound connections to ports 53 and 853 are blocked (see note 10) | **Options ▸ DNS** | **Block DNS port**, **Block DNS over TLS port** |
| 5 | The other **Block Traffic** modes (see note 2) | Tray, **Options** | *not logged* |
| 6 | LAN addresses are allowed unless **Filter Local Network** is on | **Options ▸ IP Addresses** | *not logged* |
| 7 | Addresses in **Block Addresses** are blocked, then those in **Allow Addresses** are allowed, for every program (see note 8) | **Options ▸ IP Addresses** | **Blocked Internet address**, **Allowed Internet address** |
| 8 | Fort Firewall's Service is allowed while **Filter DNS** is on (see note 11) | **Options ▸ DNS** | **DNS Forwarder** |
| 9 | **Global Rules, applied before App Rules** (see note 3) | **Rules** | **Global Rule before App Rules** |
| 10 | *Unknown program:* the Filter Mode decides (see note 4) | [Filter modes](#filter-modes) | **Filter Mode** |
| 11 | The program's action is **Block** or **Kill Process** | **Programs** | **Program** |
| 12 | **Block:** **In**, for inbound connections | **Edit Program** | **Block Inbound** |
| 13 | **Block:** **Out**, for outbound connections | **Edit Program** | **Block Outbound** |
| 14 | **Block:** **Internet**, for non-LAN addresses | **Edit Program** | **Block Internet** |
| 15 | None of the program's Groups is active (see note 5) | [Groups](#groups) | **Disabled Group** |
| 16 | The program's Zones (see note 6) | [Zones](#zones) | **Zone** |
| 17 | The Rules of the program's active Groups, then its Network Filters, then its own Rules (see note 7) | [Rules](#rules), [Network Filters](#network-filters-tab), [Rules tab](#rules-tab) | **Rule**, **Program's Network Filter** |
| 18 | **Global Rules, applied after App Rules** | **Rules** | **Global Rule after App Rules** |
| 19 | Nothing decided: the program is allowed, or asked if its action is **Ask** (see note 9) | — | **Program** |
| 20 | *Proxied programs:* an allowed or asked connection that can't go through the program's proxy is blocked; the relay's connection to the proxy is allowed when the program's connection is (see note 12) | [Proxies](#proxies) | **Not proxied**, **Proxy**, **Proxy relay of unknown program** |
| 21 | *Programs with an interface:* an allowed or asked connection to the Internet that doesn't go by the program's network interface is blocked (see note 13) | [Interfaces](#interfaces) | **Not bound to its interface** |

*Notes*

1. *Loopback and broadcast:* they are allowed unless **Filter Local Addresses** is on.
   - While **Filter DNS** is on, the DNS queries to Fort's forwarder (`127.0.0.1` or `::1`, port 53) are allowed even with **Filter Local Addresses** on.
   - While **Proxy Enabled** is on, the proxy relay accepts the programs' redirected connections on the loopback even with **Filter Local Addresses** on.
   - A program whose proxy has **Filter Localhost** on has its outbound loopback connections decided by its rules, as with **Filter Local Addresses** (see [Proxies](#edit-proxy-dialog)).
   - **Block All Traffic** blocks loopback, but *not* broadcast. To block broadcast too, turn on **Filter Local Addresses**.
   - The LAN block modes block broadcast.
2. *Internet:* in the **Block Traffic** modes, "Internet" means any address not in **Local Network Addresses**.
3. *Ignore mode:* unknown programs in Ignore mode skip step 9 and every later step.
4. *Unknown programs:* the Filter Mode either blocks them here, or allows them; in that case only step 18 still applies. **Ask to Connect** asks them, and also the alerted programs.
5. *Groups:* if the program has exclusive Groups, only those count. This step requires **Block traffic for disabled Groups**.
6. *Zones:*
   - An address in a rejected zone is blocked.
   - An address in an accepted zone is allowed.
   - Once accepted zones are set, any other address is blocked.
7. *Rules and Network Filters:*
   - The Group Rules run in ascending Group ID order. The first rule that decides wins.
   - The program's own Rules run in their listed order, after its Network Filters. The first rule that decides wins.
   - A rule with a **Terminating Rule** always decides: if nothing else matched, the terminating action applies, and the later checks of steps 17–18 are skipped. E.g. a Group's Rule with a Terminating Rule leaves the program's Network Filters and Rules unused.
   - The program's own **Terminating Rule** is checked last, after its Network Filters and Rules.
8. *Allow Addresses:* an allowed address skips the later steps but step 20, and an unknown program is still added to the list. Both lists apply to LAN addresses only while **Filter Local Network** is on.
9. *Ask:* a connection decided by the **Ask** action of the program, a Rule or a filter, or by the **Ask to Connect** mode, is paused till your decision. See [Ask to Connect](#ask-to-connect).
10. *DNS ports:* only while **Filter DNS** is on, for UDP and TCP (port 853: DNS over TLS and over QUIC), the LAN's servers too. Fort's Service, whose DNS Forwarder asks the upstream servers, and loopback connections, e.g. to the forwarder on `127.0.0.1`, are not blocked. See the [DNS tab](#dns-tab).
11. *Fort Firewall's Service:* its DNS Forwarder must reach the upstream servers, so it is allowed only while **Filter DNS** is on and Fort runs as a service. Unknown, it is added to the list as the other new programs are, but allowed and without an alert. Otherwise, e.g. with **Filter DNS** off or without the service, Fort's process is filtered as the other programs.
    The DNS over HTTP/3 queries are sent by the System (see the [DNS tab](#dns-tab)): its outbound UDP connections to port 443 of the configured `h3://` servers' addresses are allowed too, while the DNS Forwarder is on or a **Test** of such servers runs, whatever the System's own action is.
12. *Proxies:* only while **Proxy Enabled** is on. See [How proxied connections work](#how-proxied-connections-work).
    - A program's connection redirected to its proxy is decided by its original address, by the steps above. A blocked one keeps its reason.
   - With **Filter Localhost** on, the proxied program's outbound loopback connections go to its steps instead of step 1, even without **Filter Local Addresses**; the relay's and the DNS Forwarder's stay allowed. A program connecting to itself needs a rule allowing the localhost.
   - With **Proxy IPv6** off, the program's IPv6 connection is blocked at once with **Not proxied**, so it falls back to IPv4.
    - An allowed connection of a program with a proxy is then blocked with **Not proxied**, unless it goes through the program's proxy or the proxy doesn't take it (inbound, loopback, LAN without **Proxy local addresses**, the addresses the proxy's Zones skip): e.g. QUIC, UDP with an HTTP proxy or **Proxy UDP** off, ICMP, a connection redirected by another program, or one whose proxy the program no longer has. An asked one that can't go through the proxy is blocked at once, without asking.
    - Step 6 doesn't allow the proxied connections and the relay's ones: they go on to the program's steps. A LAN connection step 6 allows is still blocked with **Not proxied** when the program's proxy has **Proxy local addresses** on.
    - The relay's connection to the proxy is decided as the program's, by its steps; when allowed or asked, it is allowed with **Proxy**, and a VPN's block can't cut it (the program's own connection to the relay is the one asked). Once allowed, it stays allowed till it closes, even after **Block All Traffic**.
    - **Proxy relay of unknown program**: the relay's connection to the proxy whose program has exited is blocked before step 8, not decided by the rules of Fort's service.
    - *Allow Addresses* (step 7) skip the program's steps, not this one: a proxied program's connection to an allowed address is still blocked with **Not proxied** when it can't go through the proxy, the relay's connection to a proxy at an allowed address is allowed with **Proxy**, and the relay's connection of an exited program is blocked with **Proxy relay of unknown program**.
13. *Interfaces:* only the outbound connections to the Internet are checked, not the loopback and LAN ones, and only when the program has no active proxy. Such a connection is blocked at once, without asking. *Allow Addresses* (step 7) skip the program's steps, not this one.

> [!IMPORTANT]
> - *LAN traffic is not filtered by default.* Step 6 allows it before programs, Groups and Rules are checked, and it is not speed-limited. `127.0.0.0/8` and `255.255.255.255` are in the default LAN list too.
> - A Global Rule applied before App Rules can override a program's **Block**.
> - An allowed program can still be blocked by steps 12–18 and 20.

---

## Filter modes

The Filter Mode decides only about programs that are *not yet* in the Programs list. **Ask to Connect** also asks about the alerted programs.

| Mode | Unknown programs are… | Added to the list as |
|---|---|---|
| **Auto-Learn** (default) | allowed | allowed, with an alert mark |
| **Ask to Connect** | paused till your decision, see [Ask to Connect](#ask-to-connect) | blocked, with an alert mark |
| **Block, if not allowed** | blocked | blocked, with an alert mark |
| **Allow, if not blocked** | allowed | allowed, with an alert mark |
| **Ignore, if not blocked or allowed** | left to other WFP filters, e.g. Windows Defender Firewall | not added, not logged |

You can set the mode in the tray **Filter Mode** menu, in **Options ▸ Options**, or with `-c filter-mode`.

How the mode behaves:

- *Auto-Learn timer:*
  - **Auto-Learn** ends after **Auto-learn duration:** and switches to **Ask to Connect**.
  - The timer starts when Auto-Learn is turned on, and again at every service start while Auto-Learn is still active.
  - **Disabled** keeps Auto-Learn on indefinitely.
- *Adding programs:*
  - In **Ask to Connect**, **Block** and **Allow** modes, programs are added only when **Collect New Programs** is on. Without it, **Ask to Connect** blocks unknown programs without asking.
  - Connections decided before step 8 of [How Fort decides](#how-fort-decides), e.g. LAN traffic, never add a program. Addresses in **Allow Addresses** are the exception.
- **Alerts:** by default, Fort shows the alert window, a *"New program detected!"* notification and a sound in Ask to Connect, Block and Allow modes, but not in Auto-Learn. You can change this in **Options ▸ Interface ▸ Programs**, except for Ask to Connect.

---

## Ask to Connect

Ask to Connect pauses a connection until you allow or block it. A connection is asked:

- in the **Ask to Connect** Filter Mode: when the program is unknown or alerted;
- in any Filter Mode, when it is decided by an **Ask** action:
  - of the program (**Edit Program ▸ General**, or **Ask** in the Programs window);
  - of a Rule (**Edit Rule ▸ General**);
  - of a filter (**Action:** **Ask** in the [filter dialog](#filter-dialog), `act(ask)` in rule text);
  - of a **Terminating Rule:**.

A program with the **Ask** action is checked like an allowed one: see [How Fort decides](#how-fort-decides). Only the connections that would be allowed at step 19 are asked.

When a connection is paused:

- The **Alert Program** window opens for the program with the oldest paused connection, unless **Snooze Alerts** is on. It shows [the paused connection's card](#the-paused-connections-card).
- In the program's Edit Program dialog, the **Paused Connections** button (a pause icon with their count) appears next to the **Connections** button. It opens the **Paused Connections** window.
- If you don't decide within **Ask to Connect timeout:** (**Options ▸ Options**, 30 seconds by default), the connection is blocked.

### The paused connection's card

For a program with paused connections, the **Alert Program** window shows a card instead of the program's tabs. The card holds one paused connection at a time: the program, the address, the protocol with the direction, the process and the time left. The connections of the same process to the same protocol, address and port make one card and are decided at once. With several cards, the arrows move between them.

| Button | Effect |
|---|---|
| **Connection:** **Allow once** or **Block once** | Decides the card's connections only. |
| **Connection:** **Continue** | Shown for an inbound connection instead of **Allow once** and **Block once**: decides it by the current settings. |
| **Allow Process**, **Add Filter** | As in the [Paused Connections](#ask-to-connect) window below. |
| **Program:** **Allow** or **Block** | Saves the program with this action, and its paused connections are decided by it. |
| The arrow of **Program:** **Allow** | Allows the program for the chosen time, from **1 minute** to **6 hours**. Then the program's action becomes **Ask**: its connections are asked again. |
| **Program:** **Rule** | Opens the Rules window: the chosen Rule is added to the program's Rules, and the program is allowed. What else is blocked depends on the Rule. |

- The **Program:** buttons are disabled for a connection asked by a Rule: the program's action doesn't decide it.
- The card changes only by your decision or the arrows. A new connection is only counted, and a timed out one stays on screen as **No longer paused**.
- For a child process that inherits its parent's rules (see [Rules inheritance](#rules-inheritance)), the card shows the parent program: it decides the connection. **Process:** shows the child's file name too, e.g. `child.exe, PID 400`, with its full path in the tooltip.
- After **Program:** **Allow** or **Rule**, the window stays on the program while it has connections asked by a Rule: decide them by the **Connection:** buttons. **Program:** **Block** blocks them too.
- After the last decision, the window moves on to the next program with paused connections, or closes. After a **Program:** button, it also moves on to a program with an alert but no paused connections, and shows its tabs.
- The pencil button shows the program's tabs, and the **Paused Connection** button next to the **Paused Connections** one brings the card back. Fort remembers the chosen view.

The **Paused Connections** window lists the program's paused connections. A decided connection stays in the list, but no longer pending. Its buttons act on the selected connections:

| Button | Effect |
|---|---|
| **Allow once** | Allows this connection only. The program's next connections are asked again. |
| **Allow Process** | Allows the connection's process, not the program, till the process exits. Its arrow picks a time instead: from **10 seconds** to **6 hours**. The process's other paused connections are allowed too, and its next ones are not asked. |
| **Block once** | Blocks this connection only. |
| **Continue** | Decides the connection by the current settings, e.g. after you changed the program's Rules. A connection that would still be asked is blocked. |
| **Add Filter** | Opens the [filter dialog](#filter-dialog) filled from the selected connection, to add it to the program's **Network Filters**. Double-clicking a row does the same. |

Notes:

- Saving the program, e.g. by **OK** in the Alert Program window, decides its paused connections by its new settings, unless its action is still **Ask**. Connections asked by a Rule or a filter wait for your decision, unless the program is blocked: then they are blocked too.
- An inbound connection can't be allowed or blocked once: use **Continue** or **Allow Process**.
- A program can have up to 9 outbound and 1 inbound paused connections. Its further connections are dropped silently, so the programs retry them later.
- Without a running Fort UI to decide them, paused connections are blocked after the timeout.
- Paused connections are not shown in **Connections**. A decided connection is logged there by the logging switches, with the reason **Allowed once by "Ask to Connect"**, **Blocked by "Ask to Connect"**, **Blocked by "Ask to Connect" timeout** or **Process allowed by "Ask to Connect"**. **"Ask to Connect" limit reached** means it could not be paused.

---

## Programs

A program entry holds:

- an action: **Allow**, **Block**, **Ask** (see [Ask to Connect](#ask-to-connect)) or **Kill Process**;
- optional network filters, Groups, a schedule, logging flags, notes and an icon.

**Kill Process** stops the program from starting, even while **Filter Enabled** is off. It normally also terminates running instances.

### Programs window

| Control | Description |
|---|---|
| **Allow** / **Block** / **Ask** / **Remove** | Act on the selected programs. |
| **Search /** | Searches name, path and notes. A leading `/` searches by regular expression. |
| Filters button | Shows only **Alerts**, **Wildcard Paths**, **Parked**, **Ask**, **Kill Process** or **Obsolete** programs, or those in selected **Groups**. |
| Counters | Click the allowed, blocked, asked or alerted counter to sort those programs to the top. |
| **Edit** menu | The commands below. Also available on right-click. |

| Edit menu command | Shortcut | Effect |
|---|---|---|
| **Timer** ▸ | — | Allow now and block after the chosen time. **Disable** blocks now. |
| **Allow** / **Block** / **Ask** / **Kill Process** | Alt+A / Alt+B / Alt+S / Ctrl+Alt+K | Set the action. |
| **Add** / **Add Wildcard** | Ctrl+N / Ctrl+Shift+N | Add a program entry or a [wildcard](#wildcard-paths) entry. |
| **Edit** / **Remove** | Enter / Del | Edit or remove the selected programs. |
| **Copy Path** / **Open Folder** | Ctrl+Shift+C / Ctrl+Shift+O | Copy the path, or open the folder. |
| **Connections** | — | Opens a [Program Connections](#program-connections-window) window for the selected program. |
| **Review Alerts**, **Clear Alerts**, **Remove Alerted Programs** | — | Work through the alert marks. See [Alerts](#alerts) for how they differ. |
| **Purge Obsolete** | Ctrl+Alt+P | Removes programs whose file is gone. Keeps **Parked** programs, wildcard entries and service entries. |

The columns are:

- **Name**: struck through if the file is missing.
- **Zones**, **Filters**, **Rule**, **Groups**, **Speed Limits**, **Scheduled**: icons showing what is set. **Filters** shows that the program has **Block:** options (**In**, **Out**, **Internet**) or filters in its [Network Filters](#network-filters-tab): hover the icon for their list. Hover the **Rule** icon for the names of the program's Rules.
- **Action**: a yellow triangle marks alerted programs.
- **File Path**, **Creation Time**.
- **Group**, **Notes**: hidden by default.

You can also drag an `.exe` onto the window to add it.

> [!WARNING]
> **Edit** with several programs selected writes *all* of the current program's settings to every selected program, including Notes, icon and Rules. Only each program's path and name are kept.

<img width="1030" alt="2026-10-05_1507581" src="https://github.com/user-attachments/assets/96735eac-c257-4f74-a34f-ee09bc53ebe3" />

### Edit Program dialog

The title is **Edit Program**, or **Edit Wildcard** for wildcard entries.

#### General tab

| Control | Description |
|---|---|
| **File Path:** / **Wildcard Paths:** | The program path, or patterns one per line (see the editing rules below). |
| **Name:**, **Notes**, icon | Display information. |
| **Rules inheritance:** | How settings pass between parent and child processes. See [Rules inheritance](#rules-inheritance). |
| **Groups** | The Groups this program belongs to. |
| **Allow** / **Block** / **Ask** / **Kill Process** | The action. |
| **Schedule** | Run **Block**, **Allow**, **Remove**, **Kill Process** or **Ask** **In:** N minutes or **At:** a date and time. |
| Quick buttons | Shown while **Schedule** is off (see below). |

Editing rules for the path fields:

- **File Path:** is editable only when adding an entry.
- **Wildcard Paths:** stay editable.
- Neither can be edited when several programs are selected.
- A program on a network drive is found by its network path only: enter `\\server\share\app.exe` instead of `Z:\app.exe`, in the wildcard patterns too. A selected file's path, or one dropped onto the Programs window, is converted by itself; for an entered one the dialog shows a warning with the path to use.

The quick buttons save at once:

- **Allow** and **Block** (the tool tips **Allow and Save** and **Block and Save**) switch the action now; each is hidden while its action is chosen.
- **Allow Temporarily** or **Block Temporarily** switches the action for N minutes.
- **Remove Later** removes the entry after N minutes.

#### Network Filters tab

Available only when the action is **Allow** or **Ask**.

| Control | Description |
|---|---|
| **Download:** / **Upload:** | Assign a [Speed Limit](#speed-limits). |
| **Block:** **In** / **Out** | Block incoming / outgoing connections. |
| **Block:** **Internet** | Allow the LAN only. |
| **Zones** | See [Zones](#zones). |
| Proxy | **No Proxy**, **Default (…)** or a proxy: see [Proxies](#proxies). The button next to it opens the **Proxies** window. |
| Interface | **Any Interface** or a network interface: see [Interfaces](#interfaces). The button next to it opens the **Interfaces** window. |
| Filters list | The program's own filters, checked one by one *before* its [Rules](#rules-tab). **Add Filter** / **Edit** open the [filter dialog](#filter-dialog); **Move Up** / **Move Down** set the order. The first matching filter decides. **Add Filter** in the [Program Connections](#program-connections-window) window fills the dialog from a connection. |

> [!NOTE]
> The filters are checked first, then the program's [Rules](#rules-tab), then its **Terminating Rule:**. *A filter that matches leaves the Rules unused.* See step 17 of [How Fort decides](#how-fort-decides).

#### Rules tab

Available only when the action is **Allow** or **Ask**. The tab's title shows the number of the program's Rules.

| Control | Description |
|---|---|
| Rules list | The program's [Application and Preset Rules](#rules), checked one by one *after* its Network Filters. **Add Rule** adds one, **Remove** removes it, **Edit** opens the [Edit Rule](#edit-rule-dialog) dialog; **Move Up** / **Move Down** set the order. The first rule that decides wins. |
| **Terminating Rule:** | If neither a filter nor a rule decided, apply **Allow**, **Block**, **Ask** or **Drop** (optionally with **Alert**) anyway. Without it, the connection goes on to the Global Rules after App Rules. |

#### More tab

| Option | Default | Description |
|---|---|---|
| **Kill child processes** | Off | Stops this program from starting new child processes (see the note below). |
| **Parked** | Off | Never purge this program as obsolete. |
| **Collect Traffic Statistics** | On | Records this program's traffic. |
| **Collect allowed connections** | On | Logs this program's allowed connections, if the global switch in **Options ▸ Statistics** is also on. |
| **Collect blocked connections** | On | Logs this program's blocked connections, if the global switch is also on. |

> [!NOTE]
> **Kill child processes** works even while **Filter Enabled** is off. Children that are already running are not terminated. *Restart the program after changing this option:* a running instance keeps its previous behavior.

#### Filter dialog

The **Add Filter** / **Edit Filter** dialog builds one filter line; the **Text** box shows it, **Copy Text** copies it. **Paste Text** fills the fields from a filter line in the clipboard, keeping the dialog's **Action:**.

| Field | Description |
|---|---|
| **Action:** | **By Rule** (the action of the Rule), **Allow**, **Block**, **Ask** (see [Ask to Connect](#ask-to-connect)) or **Drop** (block silently, without a response). |
| **Direction:** | **Inbound**, **Outbound**. |
| **Protocol:** | **TCP**, **UDP**, **ICMP**, **ICMPv6**, and others in the text field, comma-separated: names or numbers, e.g. `IGMP, 47, 50-51`. |
| **Area:** | **Localhost**, **LAN** (by **Local Network Addresses** in Options), **Internet**. |
| **Country:** | Countries of the remote address, comma-separated two-letter codes, e.g. `FR, KZ`. Empty means any. See `country` in [Rule syntax](#rule-syntax). |
| **Host:** | Host names, one per line, e.g. `example.com`, `*.example.com`, `.example.com`, `ads*.example.com`. See `host` in [Rule syntax](#rule-syntax). |
| **Remote IP:**, **Remote Port:**, **Local IP:**, **Local Port:** | Empty means any. **Remote IP:** takes an address, a range or a subnet per line, the others comma-separated values, e.g. ports `53, 80-8080`. |
| **ICMP Type:**, **ICMP Code:** | Shown instead of the ports when only **ICMP** and/or **ICMPv6** is ticked in **Protocol:**. Empty means any. Enter comma-separated numbers or ranges, e.g. type `0, 8, 13-14`, code `0-3`, or pick a name from the list: the types of the ticked protocol (of both, if both are ticked: the ICMPv6's names are marked), the codes of the type's number. **Custom** is shown for a value that isn't a name of the list. Picking a type clears the **ICMP Code:**. In the **Text** they are `ICMP_Type()` and `ICMP_Code()`. |
| **Options:** | **Log**, **No Log**, **Alert**. |

- Nothing ticked in **Direction:**, **Protocol:** or **Area:** means any.
- The `=` / `≠` button before a field inverts it: *all, except these*.
- The button after **Local IP:** / **Local Port:** makes the local value equal to the remote one: `=Local_Port` in the **Text**. See `=` in [Rule syntax](#rule-syntax).
- The clear button clears a non-empty field.

#### Program Connections window

The **Connections** button in the corner of the dialog's tab bar opens and closes the **Program Connections** window: this program's logged connections, also those inherited from it (see [Rules inheritance](#rules-inheritance)). A new program's connections are shown by its path.

- The window opens next to the dialog and closes with it.
- On the **Network Filters** tab, its **Add Filter** fills the [filter dialog](#filter-dialog) from the selected connection. Double-clicking a row does the same.
- Its **Clear All** removes the program's connections from the log.
- Its logging buttons only show whether the allowed and the blocked connections are logged.
- The **Paused Connections** button before the **Connections** button opens and closes the program's [Paused Connections](#ask-to-connect) window. It is shown while the program has paused connections or the window is open.
- **Edit ▸ Connections** in the Programs window opens it for the selected program, too.

<img width="1021" alt="2026-10-05_152846" src="https://github.com/user-attachments/assets/014d924f-a14e-4c24-ab20-c9d5fa3fa076" />

*TODO: The screenshot may be outdated: it shows the former Connections tab of the dialog.*

### Alerts

An *alert* marks a program that still waits for your decision:

- a new program that Fort added to the list by itself (see [Filter modes](#filter-modes));
- a program whose connection matched a filter with the **Alert** option.

Alerted programs have a yellow triangle in the **Action** column of the Programs window. **Filters ▸ Alerts** or the alerted counter lists them.

The **Alert Program** window is the Edit Program dialog for the newest alerted program. A program with paused connections comes first: see [Ask to Connect](#ask-to-connect).

- Choose an action and click **OK**, or use a quick button. The window then moves on to the next alert.
- Programs you skip stay alerted; find them with **Review Alerts**.

<img width="554" alt="2026-10-05_153211" src="https://github.com/user-attachments/assets/4e3290d1-b995-473b-8c2c-6d23b1e9fde5" />

*TODO: The screenshot may be outdated.*

The commands that remove alert marks differ:

| Command | Effect |
|---|---|
| **Allow**, **Block**, **Ask** or **Kill Process** in the Programs window; **OK** in the Alert Program window or the Edit Program dialog | *Reviews* the program: sets its action and clears its mark. The program is not alerted again, even if its action did not change. |
| **Clear Alerts**, also **Auto-Clear alerts on window close** | Clears the marks and keeps the programs' actions, e.g. as the Filter Mode set them. The programs are not alerted again. |
| **Remove Alerted Programs** | Removes the alerted programs from the list. The next connection of such a program adds and alerts it again, as a new program. |

> [!TIP]
> To decide on all alerted programs at once: in **Programs** use **Filters ▸ Alerts**, select the programs (Ctrl+A for all) and click **Allow** or **Block**.

Every new alert shows the *"New program detected!"* notification, plays the sound and opens the Alert Program window. These settings control it:

| Setting | Where | Effect |
|---|---|---|
| **Collect New Programs** | **Options ▸ Options** | When off, **Ask to Connect**, **Block, if not allowed** and **Allow, if not blocked** modes don't add unknown programs to the list: they are just blocked or allowed by the mode, without alerts. **Auto-Learn** adds them anyway. |
| **Auto-Show Alert Window for New Programs** | **Options ▸ Interface ▸ Programs** | When off, the Alert Program window doesn't open by itself; the alert marks, the notification and the sound remain. The button next to it picks the filter modes that show the notification, the sound and the window (see [Interface tab](#interface-tab)); the alert marks are set in any mode. A paused connection opens the window anyway. |
| **Snooze Alerts** | tray menu, **Options ▸ Interface ▸ Programs** | Like turning off **Auto-Show Alert Window for New Programs**, but quick to switch back. |
| **Use System Notifications for New Programs**, **Sound Alert** | **Options ▸ Interface ▸ Programs** | Turn off the notification or the sound. The notification isn't shown while you are busy: a full-screen program or game, the presentation mode, the locked screen or the screen saver. |

### Wildcard paths

Create wildcard entries with **Add Wildcard**, or with **Switch Wildcard** in the dialog. *Wildcards work only in wildcard entries.*

- One pattern per line.
- A line beginning with `#` is a comment. Comments at the end of a line are not supported.
- Matching is case-insensitive. `/` and `\` both work.

| Pattern | Matches |
|---|---|
| `C:\Dl\*.exe` | `.exe` files directly in `C:\Dl`. |
| `C:\Dl\*\*.exe` | `.exe` files exactly one folder below. |
| `C:\Dl\**` | Everything in `C:\Dl` and its subfolders. |
| `C:\Dl\**\*.exe` | `.exe` files in `C:\Dl` and all its subfolders. |
| `**\app.exe` | `app.exe` anywhere. |
| `?:\Dl\**` | Any drive. |
| `[CD]:\Dl\**` | Drive C: or D:. |
| `[!C]:\Dl\**` | Any drive except C:. |
| `^C:\Dl\app[12].exe` | A leading `^` forces wildcard matching when the line has no `*` or `?`. |
| `C:\Dl\app.exe` | A line without wildcards is an exact path. |
| `\\server\share\**` | Everything in a network folder, also when it is opened by a network drive's letter. |

Matching rules:

- `*`, `?` and `[...]` never cross `\`. `**` crosses folders only as a whole path segment.
- `\` is never an escape character.
- Lookup order:
  1. exact paths;
  2. wildcard patterns, where the alphabetically first match wins;
  3. trailing-`**` prefixes, where the longest wins.

**Environment variables** in wildcard entries:

- Variables such as `%SystemRoot%`, and the built-in `%FORTHOME%` (Fort's folder), are expanded only in wildcard entries.
- With the Windows Service, they resolve as *Local System*. For example, `%USERPROFILE%` becomes `C:\Windows\System32\config\systemprofile`.

### Rules inheritance

**Rules inheritance:** has three options:

| Option | Effect |
|---|---|
| **Propagate to all child processes** | Child processes, recursively, are treated as this program. |
| **Propagate to designated child processes** | Only children set to **Receive from the parent process** inherit. |
| **Receive from the parent process** | This program takes its settings from a parent that propagates them. |

How changes apply:

- Changes apply to processes started afterwards.
- A child that inherits its parent's network settings still keeps its own **Kill Process** setting.

### Windows services

Many services share one `svchost.exe` process. **Options ▸ Services** lists them with their **Service Name**, **Display Name**, **PID** and **Command Line**. It is available when the Windows Service is installed, or when Fort runs as Administrator.

| Command | Effect |
|---|---|
| **Make Trackable** | Runs the service in its own process, so Fort sees it as `\SvcHost\<ServiceName>`. Fort offers to restart the service or the computer if needed. |
| **Revert Changes** | Restores the original service configuration. |
| **Restart Service** / **Refresh** | Restarts the service / reloads the list. |
| **Add Program** | Opens **Edit Program** for `\SvcHost\<ServiceName>`. |

Notes:

- If Windows Update resets a trackable service, Fort makes it trackable again at startup.
- On Windows 10+, many services already run separately, so **Make Trackable** is rarely needed.

<img width="833" alt="2026-10-05_153503" src="https://github.com/user-attachments/assets/0ff259cb-8157-42fe-a8c1-17fdd0d3b7c0" />

### Windows Explorer integration

Right-click an `.exe` and choose **Fort Firewall ...** to open **Edit Program** for that file.

- On Windows 11 it is under Show more options.
- The integration is per user.
- It works only when **Command Line:** of the [Options tab](#options-tab) is **Full** or **Confirmed**. In the [Confirmed mode](#confirmed-mode) it asks to confirm the command by the password.

<img width="1217" alt="2026-10-05_153700" src="https://github.com/user-attachments/assets/850cc438-1fd2-480e-9ca8-30b93deaca3d" />

---

## Groups

A Group is a shared on/off switch for programs, optionally on a [Time Period](#time-periods). Open it from the tray: **Options ▸ Groups**.

Each program joins Groups in **Edit Program ▸ General ▸ Groups**; a program can be in several.

| Field | Meaning |
|---|---|
| **Enabled** | Turns the Group on or off. You can also use the tray menu or a hotkey. |
| **Exclusive** | Programs with exclusive Groups are enabled only while one of *those* Groups is active. |
| **Rule:** | Applied to the Group's programs before the program's Network Filters and Rules, while the Group is active. |
| **Time Period:** | The Group is active only during this period. |

How Groups work:

- A program whose Groups are all inactive is blocked, provided **Block traffic for disabled Groups** is on (the default).
- Programs without Groups are unaffected.
- If a program is in several active Groups, their Rules run in ascending Group ID order (the number shown in the Groups window). The first Rule that decides wins.

<img width="504" alt="2026-10-05_153906" src="https://github.com/user-attachments/assets/1beb12e4-7fab-41b1-9bc6-5adfb6d6d4ab" />

---

## Speed Limits

A Speed Limit caps bandwidth in one direction. Open it from the tray: **Options ▸ Speed Limits**. Assign limits per program in **Edit Program ▸ Network Filters**.

| Field | Meaning |
|---|---|
| **Download** / **Upload** | The direction. It can be set only when the limit is created. |
| **Speed:** | In Kb/s (1 Kb = 1024 bits). The minimum is 1. |
| **Latency:** / **Packet Loss:** | Optional delay and simulated packet loss. |
| **Buffer Size:** | Queue size in bytes. 0 means unlimited. Packets that overflow are dropped. |
| **Time Period:** | The limit is active only during this period. |

How limits behave:

- *Programs that use the same Speed Limit share its bandwidth.*
- Limits work only while **Filter Enabled** and **Speed Limiter Enabled** are on.
- The window's **Queue** and **Dropped** columns show the limiter at work.
- A limit with speed 0 can only come from an older configuration. It is ignored, including its latency and packet loss.

<img width="704" alt="2026-10-05_154015" src="https://github.com/user-attachments/assets/cb4baa65-909b-4e1d-adf3-b3fc614f42c6" />

---

## Time Periods

A Time Period is a weekly schedule used by Groups, Speed Limits, Rules and the Statistics' active period. Open it from the tray: **Options ▸ Time Periods**.

- A period is active during *any* of its intervals.
- A new period starts with one interval, 09:00–18:00 on all days. **Add Interval** adds another with the same defaults.
- An interval with the same start and end time lasts 24 hours.
- If the start time is later than the end time, the interval runs past midnight. The week days are the days on which the interval *starts*.
- A disabled period never restricts anything. An enabled period with no intervals is never active.
- Fort checks periods every minute.

<img width="704" alt="2026-10-05_154120" src="https://github.com/user-attachments/assets/6878601c-53b4-48da-a690-166ac4cb0fa6" />

---

## Zones

A Zone is a named address list, or a list of host names. Open it from the tray: **Options ▸ Zones**.

| **Source:** | Notes |
|---|---|
| **Addresses from Inline Text** | Addresses typed into the dialog. |
| **Addresses from Local File** | Put the file path in **URL:**. |
| **Addresses from Local JSON File** | The addresses of a JSON file selected by the **JSON Filter:** (see [JSON Zones](#json-zones)): put the file path in **URL:**. |
| **WindowsSpyBlocker** | Downloaded list. |
| **FireHOL Level-1 (attacks)** | Downloaded list of attack sources. |
| **TAS-IX Addresses** | Downloaded list. |
| **NetAPI Honeypot Attackers (attacks)** | Downloaded list of attack sources. |
| **GitHub Meta** | Downloaded JSON of GitHub's addresses; the filter `web, api, git` takes those of its web site, API and Git. |
| **AWS IP Ranges** | Downloaded JSON of Amazon Web Services' addresses; the filter `prefixes.ip_prefix, ipv6_prefixes.ipv6_prefix` takes all of them. |
| **Hosts from Inline Text** | Host names typed into the dialog (see [Hosts Zones](#hosts-zones)). |
| **Hosts from Local File** | Host names from a file: put the file path in **URL:**. |
| **Hosts with Subdomains from Local File** | Likewise, each name matches its subdomains too, as `.example.com`. |
| **Hosts with Subdomains from Hosts File** | The names of a `hosts` file (`0.0.0.0 example.com`), each with its subdomains: put the file path in **URL:**. |
| **OISD Big** | Downloaded list of ad and tracker host names, with their subdomains. |
| **StevenBlack Hosts** | Downloaded `hosts` file of ad and malware host names, with their subdomains. |
| **HaGeZi Microsoft Tracker** | Downloaded list of the telemetry and ad host names of Windows and Office, with their subdomains. |
| **OISD NSFW Small** | Downloaded list of popular adult sites' host names, with their subdomains. |
| **Sinfonietta Gambling** | Downloaded `hosts` file of gambling sites' host names, with their subdomains. |

**Custom URL** overrides a source's **URL:**, **Form Data:** and **JSON Filter:**.

The **Edit Zone** dialog's **Usages** tab lists where the zone is used, grouped by **IP Addresses** (the [IP Addresses tab](#ip-addresses-tab)), **Programs** and the rule types. Double-click an item, or press Enter, to open it.

### Hosts Zones

A Hosts Zone lists host names, one per line:

- `example.com` matches this name only;
- `*.example.com` matches its subdomains of any depth, but not `example.com` itself;
- `.example.com` matches the name and its subdomains;
- `ads*.example.com`: `*` in a label matches any characters of it.

Names are case-insensitive. A Hosts Zone gets no addresses from the **Zones Downloader**: the Service's DNS Forwarder adds the addresses of its names from the DNS answers, each for the answer's time to live, if the Zone is used by the IP Addresses, a Program or a Rule. This needs **Filter DNS** in the [DNS tab](#dns-tab). A Hosts Zone selected in **Block Zones** there blocks its names instead.

### JSON Zones

A JSON Zone takes its addresses from the strings of a JSON document selected by the **JSON Filter:**. A selected string that isn't an address, a range or a subnet is skipped. The filter is a list of paths separated by commas:

- a path's keys are separated by dots: `prefixes.ip_prefix`; `*` is any key;
- a key applies to each item of an array;
- the `[key=value]` conditions select the objects whose key has this value: `prefixes[service=EC2][region=eu-*].ip_prefix`. The value is case-insensitive, `*` matches any characters; a number is compared by its text;
- a path ending at an array or an object takes all its strings, at any depth: `web` takes all the addresses of GitHub's web site;
- an empty filter, or `*`, takes all the strings of the document.

For example, `prefixes[service=EC2].ip_prefix` of **AWS IP Ranges** takes the IPv4 addresses of Amazon EC2 only. The filter of a downloaded source is changed by **Custom URL**.

### When addresses are loaded

Addresses are loaded only when the **Zones Downloader** runs. It runs:

- when you click **Update Zones** in the Zones window;
- when you answer *Update Zones?* after editing a zone;
- on its schedule, if enabled in **Options ▸ Schedule**.

Until then, a new zone is empty. At startup, Fort uses the last download.

### Where Zones are used

The zone selector has three states:

| State | Meaning |
|---|---|
| Checked | *Accepted* |
| Unchecked | *Rejected* |
| Partially checked (default) | *Not used* |

| Place | Effect |
|---|---|
| **Edit Program ▸ Network Filters** | A rejected zone is blocked. An accepted zone is allowed right away, skipping the program's Rules. Once accepted zones are set, all other addresses are blocked. |
| **Edit Rule** | Without **Inline Zones**: the rule matches if its zones match *or* its text matches. With **Inline Zones**: zones are tested only through the `zones` filter. |
| **Options ▸ IP Addresses** | Treat as LAN, or block for all programs. |
| **Edit Proxy** | Proxy only to the accepted zones, if any is accepted, and not to the rejected ones; the other addresses go directly. |

> [!WARNING]
> - *Zones and rule text are combined with OR, not AND.* For example, an Allow Rule with an accepted zone and the text `tcp(443)` allows *any* port to that zone, plus TCP 443 to any address. To require both, turn on **Inline Zones** and write `zones:tcp(443)`.
> - *Accepted zones restrict even when they cannot match.* Only enabled zones with downloaded addresses match. If a program's accepted zones are disabled or empty, its connections that reach the zone check are blocked. To remove the restriction, set the zone back to partially checked.

<img width="904" alt="2026-10-05_154229" src="https://github.com/user-attachments/assets/1412e690-4de3-4d69-bbdc-716d173c9475" />

---

## Rules

Open the Rules window from the tray: **Options ▸ Rules**. It groups rules by type:

| Type | Applied to |
|---|---|
| **Application Rules** | Programs and Groups that select the rule: a Group selects one, a Program several. |
| **Global Rules, applied before App Rules** | All connections, at step 9 of [How Fort decides](#how-fort-decides). |
| **Global Rules, applied after App Rules** | Connections that are still undecided, at step 18. |
| **Preset Rules** | Building blocks that you add to other rules. |

**Search /** filters the rules by name and notes; a leading `/` searches by regular expression. The **Edit** menu, also the right-click menu, has **Add**, **Edit**, **Duplicate** (opens the Edit Rule dialog with a copy of the selected rule, named with ` (Copy)`, and its presets), **Remove** and **Add Default Preset Rules** (adds the default Preset Rules missing from the list, also the ones you removed).

### Edit Rule dialog

| Tab | Field | Meaning |
|---|---|---|
| **General** | **Name:** | Global Rules run in case-insensitive alphabetical order of their names. Use `01 …`, `02 …` prefixes. |
| | **Notes** | Your notes. |
| | **Type:** | The rule's type, see above. |
| | **Enabled** / **Tray Menu** | Turn the rule on or off; show it as a tray toggle. |
| | **Allow** / **Block** / **Ask** | The action when the rule matches. **Ask** pauses the connection till your decision: see [Ask to Connect](#ask-to-connect). |
| | **Exclusive** | Allow rules only. The rule's own condition must match before its presets are checked. |
| | **Zones** / **Inline Zones** | See [Zones](#where-zones-are-used). |
| | **Add Filter** | Appends a line built by the [filter dialog](#filter-dialog) to the rule text. |
| | Rule text | The condition. See [Rule syntax](#rule-syntax). |
| | **Terminating Rule:** | If nothing matched, apply **Allow**, **Block**, **Ask** or **Drop** (optionally with **Alert**) anyway. The rule then always decides, so the later rules are not checked: a Group's Rule leaves the program's Network Filters and Rules unused. |
| | **Time Period:** | The rule is active only during this [Time Period](#time-periods); otherwise it is skipped. In the Rules window, a clock icon marks it; hover it for the period's name. |
| **Presets** | Preset rules | Sub-rules, tried in the listed order. Use **Add Preset Rule**, **Move Up** and **Move Down**. |
| **More** | **Collect allowed connections** / **Collect blocked connections** | On by default. Untick to stop logging what this rule decides (see the note below). |
| **Usages** | Usages list | Where the rule is used, grouped by **Programs**, **Groups** and the rule types (the rules that include it as a preset). Double-click an item, or press Enter, to open its edit dialog. |

> [!NOTE]
> *Logging exceptions:*
> - A matching line with `opt(log)` still logs; `opt(nolog)` never logs.
> - When a Preset Rule decides, its own checkboxes count too. A preset with logging on still logs. A preset with logging off suppresses logging, even if the containing rule's box is ticked.
> - The global and per-program logging switches still apply.

<img width="510" alt="2026-10-05_154901" src="https://github.com/user-attachments/assets/ee0eafa4-ba5b-4edd-88b4-e49b8c0c7665" />

*TODO: The screenshot may be outdated.*

### Rule syntax

| Element | Meaning | Example |
|---|---|---|
| new line or `\|` | OR | `1.1.1.1` ⏎ `8.8.8.8` |
| `:` or a space | AND | `1.1.1.1:53` |
| `name(a, b)` | Filter with OR'ed values | `tcp(80, 443)` |
| `a-b` | Range | `port(1024-65535)` |
| `/n` | Network mask | `ip(10.0.0.0/8)` |
| `[ ]` | Required around *every* IPv6 address | `[2001:db8::1]:443` |
| `{ }` | Nested group of lines | see below |
| `!` | NOT | `!ip(10.0.0.0/8)` |
| `=` | Local value equals remote value | `tcp(21)=local_port:dir(in)` |
| `#` | Comment | `# DNS` |

Unnamed values:

- An unnamed value at the start of a line is `ip`.
- An unnamed value right after `ip`, `area`, `zones`, `host` or `country` is `port`.
- Any other unnamed value is an error.

| Filter (alias) | Matches |
|---|---|
| `ip`, `port` | Remote address and port. |
| `local_ip`, `local_port` | Local address and port. |
| `proto` (`protocol`) | `tcp`, `udp`, `icmp`, … or a number. |
| `tcp(...)`, `udp(...)` | The protocol *and* the remote port. A bare `tcp` is ignored; use `proto(tcp)`. |
| `ip_ver` (`ip_version`) | `4`, `6` |
| `dir` (`direction`) | `in`, `out` |
| `area` | `localhost`, `lan`, `inet` |
| `profile` | `public`, `private`, `domain`. One value per filter. |
| `zones` | The rule's zones: no value or `result`, `accepted`, `rejected`. Needs **Inline Zones**. |
| `host` | Remote addresses of host names, as in [Hosts Zones](#hosts-zones): `example.com`, `*.example.com`. Matches the addresses from the DNS answers of these names; needs **Filter DNS** in the [DNS tab](#dns-tab). |
| `country` | The remote address's country: ISO 3166-1 alpha-2 codes, e.g. `ru`, `kz`; `zz` is an address unknown to the countries' database, also a private one (use `area(lan)` for the local network). Needs the database downloaded by the **Countries Downloader** task in the [Schedule tab](#schedule-tab): without it no country matches (and `!country(...)` matches any address). The country is looked up by a GeoIP database, updated monthly: it may be wrong for CDN, anycast and VPN addresses. |
| `path` | The path of the connection's own process, not of its program: a child process of a program with [Rules inheritance](#rules-inheritance) matches by its own image, a `svchost.exe` service by `\svchost\<service name>`. A value is an exact path, a prefix (`C:\tools\**`) or a wildcard pattern as in the program's path (`*` within a folder, `**` across folders, `?` one character); `^` before a value makes it a pattern. A value with a drive's `:`, spaces, brackets or commas is quoted: `path("C:\Program Files\App\*.exe", **\ssh.exe)`. Not case sensitive; no environment variables. |
| `icmp_type`, `icmp_code` | ICMP type and code. |
| `act` (`action`) | `allow`, `block`, `ask`, `drop` for this line. One value. |
| `opt` (`option`) | `log`, `nolog`, `alert`. `log` overrides the rule's unticked logging checkbox. |

Examples:

```text
# DNS to two resolvers
ip(1.1.1.1, 8.8.8.8):udp(53)

# Outgoing DNS to the Internet
area(inet):udp(53):dir(out)

# Inbound RDP from the LAN (needs "Filter Local Network" on)
area(lan):proto(tcp):local_port(3389):dir(in)

# HTTPS to a site and its subdomains
host(example.com, *.example.com):443

# Block HTTPS to these countries
country(fr, kz):443:act(block)

# Block the processes run from a folder, whatever their program
path("C:\tools\**"):act(block)

# Always block this address, whatever the rule's action
1.2.3.4:act(block)

# Nested group: outgoing web or DNS
dir(out):{
tcp(80)
udp(53)
}
```

> [!TIP]
> - In **Connections**, right-click a row and choose **Copy as Filter** to get rule text for that connection. For more examples, see the [Rules wiki page](https://github.com/tnodir/fort/wiki/Rules).
> - To check a rule, describe a connection in the [Filter Simulator](#filter-simulator): it shows the deciding **Rule:**.
> - To edit a rule's text in a file, use `-c rule get-text` and `-c rule set-text`. See [Command line](#command-line).

---

## Proxies

A Proxy redirects a program's outbound TCP and UDP connections through a SOCKS5 or HTTP proxy server. Open the **Proxies** window from the tray: **Options ▸ Proxies**, or by the button next to the program's proxy in **Edit Program ▸ Network Filters**. Up to 32 proxies. Not on Windows 7.

To proxy a program:

1. Add the proxy in the **Proxies** window, and press **Check** in its dialog.
2. Turn on **Proxy Enabled** in **Options ▸ Options**.
3. Choose the proxy in **Edit Program ▸ Network Filters**: a proxy by its name, **Default (…)** for the [Default Proxy](#default-proxy), or **No Proxy** (the default).

### Proxies window

| Column | Meaning |
|---|---|
| **Proxy** | The name. The Default Proxy has a link icon; its tool tip says **Default Proxy**. |
| **Type** | **SOCKS5** or **HTTP**. |
| **Address** | The host and port. An error icon: the host name is not resolved. |
| **State** | The relay's open connections through the proxy, **TCP: n, UDP: n**; **Error: …** after a failed connection to the proxy; **UDP is not supported** when the SOCKS5 proxy refuses UDP. The tool tip adds the last error and its time. |
| **Change Time** | When the proxy was last saved. |

Above the list, the state of the relay, Fort's local server passing the programs' connections to their proxies: **Relay is running**, **Relay is stopped**, **Relay is running with errors. Not listening: …** (e.g. UDP IPv6), or **Relay error**; the error icon's tool tip shows the error. A new relay error also shows a tray message, which opens this window.

The **Edit** menu (also on right-click):

| Item | Description |
|---|---|
| **Add** / **Edit** / **Remove** | Open the [Edit Proxy dialog](#edit-proxy-dialog), or remove the selected proxy. The programs of a removed proxy connect directly. |
| **Set as Default Proxy** | Makes the selected proxy the [Default Proxy](#default-proxy). |
| **Reset Default Proxy** | Turns the Default Proxy off. |

### Edit Proxy dialog

| Field | Meaning |
|---|---|
| **Name:** | The name shown in the lists. |
| **Type:** | **SOCKS5** (default) or **HTTP** (by `CONNECT`). |
| **Host:** / **Port:** | The proxy server. Fort resolves a host name, and again every 10 minutes. |
| **User Name:** / **Password:** | Optional authentication: SOCKS5's user name and password, or HTTP's Basic. *The password is stored as plain text.* |
| **Proxy local addresses** | Off (default): the connections to the LAN, the **Local Network Addresses** of the [IP Addresses tab](#ip-addresses-tab), go directly. On: they are proxied too. |
| Zones | Proxy only to the accepted Zones, if any is accepted, and not to the rejected ones; the other addresses go directly. See [Where Zones are used](#where-zones-are-used). The addresses of a [Hosts Zone](#hosts-zones) are known from the DNS Forwarder only. |
| **Filter Localhost** | Off (default): the program's connections to the localhost are not proxied and not filtered. On: its rules decide them, as **Filter Local Addresses** does. A program connecting to itself then needs a rule allowing the localhost. |
| **Proxy UDP** | On (default), SOCKS5 only: the UDP connections are proxied too, by SOCKS5's `UDP ASSOCIATE`. Off, or with an HTTP proxy: the program's UDP connections are blocked. |
| **Proxy IPv6** | On (default): the IPv6 connections are proxied too. Off: they are blocked at once, so the program falls back to IPv4, e.g. when the proxy has no IPv6. |
| **Proxy DNS** | Off (default). On: the program's DNS queries go through the proxy, by TCP, to the upstream DNS servers of the [DNS Forwarder](#dns-tab). Needs the DNS Forwarder with plain upstream DNS servers (not DNS over HTTPS) and the Windows' DNS Client events (not on Windows 7); the [DNS report](#command-line) warns otherwise. |
| **Notes:** | Free text. |
| **Check** | Connects to the proxy by the dialog's fields, saved or not: SOCKS5's greeting and authentication, then, both for SOCKS5 and HTTP, `CONNECT example.com:443`; with **Proxy UDP**, SOCKS5's `UDP ASSOCIATE` is checked by a second connection. Shows **Proxy is working, latency: N ms** or the error; a failed `CONNECT` is shown as **Target error**, i.e. the proxy answered but its upstream failed. Gives up after 30 seconds. |

### Default Proxy

The programs set to **Default (…)** use the Default Proxy, so one switch moves them all to another proxy. Choose it by the tray menu's **Default Proxy** submenu (shown while proxies exist), the window's **Set as Default Proxy**, or `proxy default` (see [Command line](#command-line)). While it is **Off** (the default; also **Reset Default Proxy**, `proxy default off`, or the removal of the Default Proxy), these programs connect directly.

### How proxied connections work

- Fort's driver redirects the program's connection to the relay, on the loopback address, which connects to the proxy. The relay runs in Fort's service, or in the UI process without the service.
- The connection is filtered by its original address, as any other: a blocked one never reaches the proxy. [Ask to Connect](#ask-to-connect) asks about it as about any other.
- In [Connections](#connections), the program's connection has **Proxy: <name>** (or **Direct**, when the proxy's networks or Zones skip it) in its **Reason**'s tool tip, and the [Filter Simulator](#filter-simulator) shows the proxy too; the relay's connection to the proxy is shown under the program with the **Proxy** reason. Its traffic is counted for the program, and the program's [Speed Limits](#speed-limits) apply to it.
- These connections are never proxied and go directly: the incoming ones, the loopback ones (with **Filter Localhost** the program's rules decide them), those of Fort's service, those to the LAN without **Proxy local addresses**, and those to the addresses the proxy's Zones skip.
- A proxied program never connects directly by mistake: a connection that can't go through its proxy is blocked with the **Not proxied** reason, whose tool tip tells why (step 20 of [How Fort decides](#how-fort-decides)). Such are: UDP with an HTTP proxy or with **Proxy UDP** off; IPv6 with **Proxy IPv6** off, so the program falls back to IPv4; QUIC (UDP port 443), so the browsers fall back to TCP; the other protocols, e.g. ICMP, except to the LAN without **Proxy local addresses**; a connection redirected by another program (a VPN client, Proxifier); a connection while the relay isn't listening, or when the driver's redirect failed (see the System event log). Ask to Connect blocks such a connection at once, without asking.
- Changing or removing a program's proxy, or turning **Proxy Enabled** off, cuts the program's proxied connections; changing a proxy's server cuts its connections.
- A SOCKS5 proxy refusing UDP: the **State** shows **UDP is not supported**, and the program's UDP datagrams are dropped, though its connections look allowed. Clear **Proxy UDP** to block them instead.
- A SOCKS5 proxy's UDP needs a control connection of the relay, made as Fort's service's own: in the Block [filter mode](#filter-modes), allow Fort's service to reach a remote proxy.
- The relay passes the address only, not the host name: the names are resolved locally. To keep the DNS queries private, turn on **Proxy DNS**: the DNS Forwarder then sends the program's queries through its proxy, by TCP, to its upstream DNS servers. Without it, use the DNS Forwarder with DNS over HTTPS (see the [DNS tab](#dns-tab)).
- The proxies are managed from the command line too: `proxy add`, `proxy del`, `proxy default`, `proxy report`, and the `prog` command's `proxy` key. See [Command line](#command-line).

---

## Interfaces

An Interface binds a program to a network interface, e.g. a VPN's: its outbound connections to the Internet go by this interface only, and are blocked while the interface isn't connected. Open the **Interfaces** window from the tray: **Options ▸ Interfaces**, or by the button next to the program's interface in **Edit Program ▸ Network Filters**. Up to 32 interfaces. It works on Windows 7 too.

To bind a program:

1. Connect the VPN: its network interface may be listed only while it is connected.
2. Add the interface in the **Interfaces** window.
3. Choose it in **Edit Program ▸ Network Filters** instead of **Any Interface** (the default).
4. Restart the program if it is running: its UDP sockets opened before are blocked.

### Interfaces window

| Column | Meaning |
|---|---|
| **Name** | The name shown in the lists. |
| **Network Interface** | The name of the Windows' network interface. **Not found**: it doesn't exist now, e.g. the VPN is disconnected or the adapter is disabled. |
| **Address** | The IPv4 and IPv6 addresses the programs connect from. **No address**, with an error icon: the connections of the interface's programs are blocked. |
| **Change Time** | When the interface was last saved. |

The **Edit** menu (also on right-click) has **Add**, **Edit** and **Remove**. The programs of a removed interface connect by any interface.

### Edit Interface dialog

| Field | Meaning |
|---|---|
| **Name:** | The name shown in the lists. |
| **Network Interface:** | The Windows' network interface. It is remembered by its identifier, so renaming it in Windows changes nothing. A VPN client that creates a new interface on each connection can't be used. |
| **Bind UDP** | On (default): the UDP goes by the interface too, to the local network as well, and the program can't send UDP to the localhost (`127.0.0.1`) from the same socket. Off: the program's UDP connections to the Internet are blocked. |

### How bound connections work

- Fort's driver sets the interface's address as the connection's local one, so Windows sends it by this interface, whatever the other routes are. The interface needs a route to the address, as a VPN's one usually has.
- A bound program never connects by another interface by mistake: such a connection is blocked with the **Not bound to its interface** reason, whose tool tip tells why (step 21 of [How Fort decides](#how-fort-decides)). Such are: any connection while the interface isn't connected; IPv6 when the interface has only an IPv4 address; UDP with **Bind UDP** off; the other protocols, e.g. ICMP.
- When the interface's address or the program's interface is changed, the open connections of the old address are closed or blocked, and the new ones use the new address without restarting the program.
- The connections to the localhost and to the LAN, the **Local Network Addresses** of the [IP Addresses tab](#ip-addresses-tab), aren't bound (but UDP with **Bind UDP**) and aren't blocked. To bind the connections to a VPN's own private network, e.g. `10.0.0.0/8`, exclude its addresses from this list.
- A program's active [Proxy](#proxies) goes first: with it the interface isn't used.
- The names are resolved by the Windows' DNS Client, not by the program, so its DNS queries aren't bound.
- With **Filter Enabled** off, the programs are still bound, but nothing is blocked.

---

## Traffic, connections and Filter Simulator

These windows (**Traffic**, **Activity**, **Connections**, **Connections History**, **Filter Simulator**) open from the tray **Statistics** ▸ menu, or from the chart button in the top-right corner of most windows.

### Traffic

Open it from the tray: **Statistics ▸ Traffic** (or **Middle Click** on the tray icon).

The **Traffic** window shows per-program **Download** and **Upload** in **Hourly**, **Daily**, **Monthly** and **Total** views.

- The **All** row is the sum of all programs.
- **Search /** filters the programs. A leading `/` searches by regular expression.
- **Units:** sets the units of the values: **Adaptive**, **Bytes**, KB … PB.
- The **Group by Programs** button (on by default) shows the paths of a [wildcard](#wildcard-paths) program as one row, by the program's name. **Remove Program** removes the statistics of all its paths.
  - A path joins the row when it is started after the wildcard is added. The old versions, not started since then, stay in their own rows.
  - A path added as a program of its own, e.g. by **Collect New Programs** before the wildcard, stays apart: the exact path wins over the wildcard, for the filtering too. To group it, delete that program and restart the application.
  - A child process of another path, filtered by its parent's rules ([Rules inheritance](#rules-inheritance)), stays apart too.
- The **Graph** button next to it switches the table to a graph of the view's periods: a column per hour, day or month, the latest at the right. Hover a column to see its values; scroll to the older periods by the mouse wheel or the scroll bar. With the graph, the list of the programs is always of the latest period.
- **Refresh** reloads the traffic: the open window doesn't update it by itself.
- The **Edit** menu has **Add Program**, **Remove Program**, **Reset Total** and **Clear All**.
- *Ctrl + double-click* a view's tab to make it the active one when the window opens.

<img width="1027" alt="2026-10-05_155002" src="https://github.com/user-attachments/assets/a1a147df-491b-4217-bdcf-f805ec434c48" />

*TODO: The screenshot may be outdated.*

### Activity

Open it from the tray: **Statistics ▸ Activity**. It is docked into [My Fort](#main-window) by default.

The **Activity** window shows the live allowed connections with their speeds, as a tree:

- the programs: by their names, in bold;
- their processes: **Process <PID>**, or the executable's name and PID for another executable of a [wildcard](#wildcard-paths) program. A `svchost.exe` process is named by the Windows services it runs, e.g. `Dnscache, NlaSvc (1234)`;
- the processes' connections: by the remote host's name or address and port, with the protocol in parentheses, if not TCP, and the direction's arrow icon. A name in *italics* is the address's reverse (PTR) name: the name the program resolved isn't known, e.g. for a connection made before the service started;
- the processes' listening TCP sockets, as inbound rows named **Listen** with the local port, after the connections.

The grid lines separate the rows and columns.

A program's and a process's speeds and totals are the sums of their connections'. The values are updated twice a second.

The **DL Speed** and **UL Speed** cells are highlighted, the brighter the faster: from 800 Kb/s, 8 Mb/s and 80 Mb/s (100 KB/s, 1 MB/s and 10 MB/s).

The row at the bottom shows the current row's program: its path, product name with the version, and company. Its buttons are **Copy Path** and **Open Folder**.

| Columns | Notes |
|---|---|
| **Program**, **PID**, **Parent** | **PID** is hidden by default. **Parent** is the parent process, its path in the tooltip. |
| **Protocol**, **Local Address**, **Local Port**, **Remote Address**, **Remote Port**, **Host Name** | Hidden by default. |
| **Country** | The remote address's country, as in [Connections](#connections): its flag, the code and name in the tooltip; the **Loopback** or **LAN** icon instead of the flag for a loopback or a LAN address. |
| **Direction**, **Reason** | Hidden by default. Icons, as in [Connections](#connections): hover the **Reason** icon for its details. |
| **DL Speed**, **UL Speed**, **DL Total**, **UL Total** | Download and upload, per second and in total. |
| **Connections**, **Time** | The count of the connections, and when a connection was made. |

Right-click the header to show or hide the columns, or to **Resize column to contents** and **Resize all columns to contents**, and click a column's header to sort by it. The new rows are inserted by the current sort, but the changed values don't move the rows.

**Search /** filters the connections as the [Connections](#connections) search does; only the programs and processes with found connections are shown. A `svchost.exe` process is found by its services' names too. **Find** (Ctrl+F) focuses it.

The check boxes:

- **Group by Programs** (on by default): the processes are shown under their programs. Off: the processes are at the top, in bold, named by their paths, so sorting by **PID** orders all of them;
- **All Processes** (off by default): shows the processes without connections or listening sockets too, e.g. to find a process and add its program. Off: only the processes with connections or listening sockets;
- **Expand All**: expands all the programs and processes, the new ones too, as they appear. Off, they are shown collapsed.

The **Graph** button next to them (off by default) shows a graph of the download and upload speeds below the tree:

- It is of the current row: a program, a process or a connection. Without a current row it is of **All Traffic**. When the current connection is closed, its process becomes the current row.
- It shows the last 5 to 10 minutes, by the window's width, with the **Peak** speeds above. Hover it to see the speeds of a second.
- Its history is collected only while the graph is on and the window is shown: it begins anew after the window is hidden or minimized.

The right-click menu has:

- **Add Program**: opens the Edit Program dialog for the current row's program or process, also for a process without connections;
- **Copy as Filter** (Ctrl+Shift+C): the selected connections;
- **Lookup IP** (Ctrl+Shift+L): the remote address;
- **Filter Simulator**: opens the [Filter Simulator](#filter-simulator) for this connection.

> [!NOTE]
> - Only the live connections are shown: a closed connection is removed at once. Only the graph has a history. For the closed ones, see [Connections History](#connections-history).
> - Blocked connections aren't shown, nor those allowed by the options alone, before the program is checked: e.g. loopback and the LAN while **Filter Local Network** is off (steps 1 and 6 of [How Fort decides](#how-fort-decides)).
> - With **Filter Enabled** off, the connections are shown while **Collect Traffic, when Filter Disabled** is on, with the **Unknown** reason.

### Connections

Open it from the tray: **Statistics ▸ Connections**.

The **Connections** window is the connection log. Hover the **Reason** icon to see which step of [How Fort decides](#how-fort-decides) decided, and which **Rule:** or **Zone:**. The **Rule:** is the program's, Group's or Global Rule, also when one of its Preset Rules decided: the [Filter Simulator](#filter-simulator) shows the whole chain. It also shows **Loopback** for a loopback connection, **Inherited from:** with the parent program's path for a connection decided by the inherited settings (see [Rules inheritance](#rules-inheritance)), and **Injected Packets** for the packets another driver injected for the program (see [Which program](#how-fort-decides)).

**Search /** filters the connections:

- Space-separated words must *all* be found, case-insensitively. A leading `/` searches by regular expression.
- It searches the program's file name, path and name, the process ID, the protocol, the local and remote IP addresses and ports (also by service names, e.g. `https`), the remote host name resolved by the program (see **Remote Host Name** below), the country's code, the direction, the action and the reason with its rule or zone name.
- It does not search the local host names, the addresses' reverse (PTR) names and the time.

The buttons next to it filter them too:

- **Filters**; its icon changes while a filter is set:
  - **Last connections:** shows only the last ones: **All** (default), **100**, **500**, **1K**, **5K** or a custom count. While searching or filtering, the log is looked through backwards, in batches, till that many found connections are collected or its oldest one is reached; **searching...** is shown meanwhile. **All** keeps up to 100000 found connections;
  - the program's name, a check box shown after **Filter by Program** of the Edit menu (see below): checked shows only that program's connections;
  - **Alerted**, **Terminating Rule**: checked shows only the connections that are, unchecked only those that are not, partially checked (default) both;
  - **Clear Filters** resets them;
- **Action**: **All** (default), **Allowed** or **Blocked**;
- **Direction**: **All** (default), **Out** or **In**.

| Columns | Notes |
|---|---|
| **Program**, **File Name**, **File Path** | **File Name** and **File Path** are hidden by default: they tell apart the programs with the same name. |
| **Process ID**, **Protocol** | — |
| **Local Host Name**, **Local IP**, **Local Port** | **Local IP** is hidden by default. |
| **Remote Host Name**, **Remote IP**, **Remote Port** | **Remote IP** is hidden by default. **Remote Host Name** is the name the program resolved: by the Windows DNS Client's answer to the process (not on Windows 7), else by the DNS Forwarder's answer; without them, the address's reverse (PTR) name. |
| **Country** | The remote address's country: its flag, or its two-letter code when there is no flag (`ZZ`: unknown or private, see `country` in [Rule syntax](#rule-syntax)); the tool tip shows the code and the country's name. Instead of the flag, a loopback address shows the **Loopback** icon and a LAN one the **LAN** icon. Needs the **Countries Downloader** task (see [Schedule tab](#schedule-tab)). **Search** finds it by the code. |
| **Direction**, **Action**, **Reason**, **Time** | **Action** has an overlay for alerted connections; its tool tip is **Allowed**, **Blocked** or **Dropped** (blocked silently). |

A **Host Name** column shows the address while the name isn't known. Its tool tip shows both the address and the name.

Click a column's header to sort by it; by default, the newest connections are on top. Right-click the header to show or hide the columns, or to **Resize column to contents** and **Resize all columns to contents**; the same menu is in the other lists and tables. A removed **Rule:** or **Zone:** is shown by its id.

The **Edit** button's menu, also the right-click menu, has:

- **Add Filter** (Ctrl+Shift+N): opens the [filter dialog](#filter-dialog) filled from the selected connection, to add it to the program's **Network Filters**;
- **Add Program** (Ctrl+N, or a double click): opens the Edit Program dialog for the connection's program;
- **Filter by Program**: adds the current connection's program to the **Filters** menu, so only its connections are shown. **Clear Filters** resets it;
- **Remove Program's Connections**: removes all the logged connections of the current connection's program, after a confirmation;
- **Copy as Filter** (Ctrl+Shift+C), **Copy** and **Lookup IP** (Ctrl+Shift+L);
- **Filter Simulator**, which opens the [Filter Simulator](#filter-simulator) for this connection;
- **Remove** (Del), which removes the selected rows;
- **Remove Till This Row**, which removes the row and all older rows. It is disabled while searching, filtering or sorting by another column than **Time**;
- **Clear All**, which removes only the found connections while searching or filtering;
- **Find** (Ctrl+F), which focuses **Search**.

Next to the filter, the count of the shown connections (the found ones while searching or filtering). The **Auto scroll** check box keeps the newest connections in view.

The two buttons with the Allowed and Blocked icons turn on or off the logging of the allowed and of the blocked connections, as in **Options**. An Alert icon next to them shows that only the connections of alerted programs or marked by the **Alert** action are logged. In the [Program Connections](#program-connections-window) window they are disabled, as the program's own logging options apply too.

> [!IMPORTANT]
> What gets logged:
> - By default, only *blocked* connections are logged.
> - The log is cleared when the Fort service restarts, because **Clear connections on exit (reduce disk writes)** is on.
> - Connections decided at steps 1–3 and 5–6, and unknown programs in Ignore mode, are never logged.

<img width="1147" alt="2026-10-05_155111" src="https://github.com/user-attachments/assets/34e1318d-2aab-45e7-86a9-4ff493e0bd1b" />

*TODO: The screenshot may be outdated.*

### Connections History

Open it from the tray: **Statistics ▸ Connections History**.

The **Connections History** window shows the allowed connections with their traffic, also after they are closed. It is off by default: turn it on by **Collect history of connections** in **Options ▸ Statistics** (see [Statistics tab](#statistics-tab)). The history begins from then on, and is kept after a restart.

It is written once a minute, so a new connection appears in 1–2 minutes. For the current speeds, use [Activity](#activity).

The window has the **Connections** tab and three tabs of the traffic: **Programs**, **Hosts** and **Ports**. Their filters are common:

- **Search /** finds the space-separated words, *all* of them, in the program's file name, path and name and in the remote host name. An IP address must be whole on the **Connections** tab; the traffic tabs find an address or its part only for the hosts without a name. A leading `/` searches by regular expression;
- **Filters**: **Only opened connections** (for the **Connections** tab only), the program and the host chosen by **Filter by Program** and **Filter by Host** of the Edit menu, and **Clear Filters**;
- the direction;
- the period: **Today** (default), **Last 24 hours**, **Last 7 days**, **Last 30 days**, **Last year** or **All time**.

**Units:** sets the units of the traffic. **Refresh** reloads the current tab. The open window updates itself, except the traffic tabs with a period over 30 days.

At most 5000 rows are shown, the first ones by the current sort. The totals are of all the found rows.

The **Connections** tab has a row per connection:

- A connection is shown if it had traffic in the period or was made in it. Its **Download**, **Upload** and **Sum** are of the whole connection, not only of the period.
- An opened connection has an icon. Its **Duration** is till its last traffic.
- **File Name**, **File Path**, **Process ID**, **Local IP**, **Local Port** and **Reason** are hidden by default: right-click the header to show them.
- **Remote Host Name** is the name the program resolved, else the address. The reverse (PTR) names aren't used.

The **Programs**, **Hosts** and **Ports** tabs have the period's traffic, counted by whole hours: from the start of the period's first hour. It is kept longer than the connections.

- **Programs** sums it by the program, **Hosts** by the host, **Ports** by the program, host, port, protocol and direction. The port is the remote one of an outbound connection and the local one of an inbound one.
- Double-click a program to see its hosts on the **Hosts** tab, or a host to see its programs on the **Programs** tab. The filter by that program or host stays on all the tabs: **Clear Filters** removes it.
- **Other** is the sum of the hosts over the first 500 ones of a program in an hour, e.g. of a torrent client.
- The **Graph** button shows a graph below the table: of the current row, or of **All Traffic** without one (Ctrl+click the row to unselect it). Its columns are hours for the periods up to 7 days, days for 30 days, and months for the longer ones.

The **Edit** button's menu, also the right-click menu, has:

- **Add Program** (Ctrl+N): opens the Edit Program dialog for the row's program. On the **Connections** tab a double click does it too;
- **Filter by Program**, **Filter by Host**: show only the current row's program or host, on all the tabs;
- **Add Filter** (Ctrl+Shift+N), **Copy as Filter** (Ctrl+Shift+C), **Lookup IP** (Ctrl+Shift+L) and **Filter Simulator**, as in [Connections](#connections); on the **Connections** tab only;
- **Show Connections**: the connections of the current row, on the traffic tabs only;
- **Copy**;
- **Remove Program's History**, **Clear All**: remove the connections *and* the hourly traffic of the current row's program or of all programs, after a confirmation. The filters don't matter. An opened connection appears again with its further traffic only;
- **Find** (Ctrl+F), which focuses **Search**.

> [!NOTE]
> What isn't collected:
> - Blocked connections: see [Connections](#connections).
> - The loopback connections, and the connections which [Activity](#activity) doesn't show either.
> - The Local Network's connections, unless both **Collect Local Network connections** and **Filter Local Network** are on.

### Filter Simulator

The **Filter Simulator** shows what Fort would decide on a connection, without making it. Open it from the tray: **Statistics ▸ Filter Simulator**, or from a row's right-click menu in **Connections**, which fills in that connection and simulates it at once.

| **Connection** | Description |
|---|---|
| **Program Path:** | The executable of the connection's process. The button next to it selects a file. A network drive's path is taken as its network path, here and in **Inherited From:**. |
| **Inherited From:** | The path of the program whose settings the process inherits (see [Rules inheritance](#rules-inheritance)), optional: that program's settings decide, while the `path` filters check the **Program Path:**. From **Connections**, it is filled in for an inherited connection. |
| **Direction:** | **Inbound** or **Outbound**. |
| **Protocol:** | A number, or a named one from the list: `TCP`, `UDP`, `ICMP`, `ICMPv6`, `IGMP`, `GRE`, `ESP`, `AH`, `SCTP`. |
| **Remote IP:**, **Port:** | The remote address and port. An IPv6 address may be written in `[ ]`. |
| **Host Name:** | The name the program resolved to the remote IP, optional. The remote IP is then taken as an address of the [Hosts Zones](#hosts-zones)' and `host()` filters' names that the DNS Forwarder matches this name by now. A name of a Block Zone is blocked by that Zone, as the DNS Forwarder doesn't resolve it. |
| **Local IP:**, **Port:** | The local address and port. An empty **Local IP:** means any. |
| **Loopback** | A connection to an address of this computer. `127.0.0.0/8` and `::1` are always loopback. |
| **DNS Forwarder** | A connection of Fort's Service, allowed while **Filter DNS** is on, or a System's UDP connection to port 443 of an `h3://` DNS server's address (see step 11 of [How Fort decides](#how-fort-decides)). Without the service, it is filtered as the other programs' ones. From **Connections**, it is set for a connection with the **DNS Forwarder** reason. |
| **Network Profile:** | **Public**, **Private** or **Domain**, for the rules' `profile` filter. |

Click **Simulate** to see the **Result**:

| **Result** | Description |
|---|---|
| **Action:** | **Allowed**, **Blocked**, **Ask to Connect**, or **Ignored: other firewalls decide** (the Ignore mode). With a [Proxy](#proxies) of the program, also **Proxy: <name>**, or **Direct**, when the proxy's networks or Zones skip the address. |
| **Reason:** | The step of [How Fort decides](#how-fort-decides), as in **Connections**. |
| **Rule:**, **Zone:** | The deciding Rule or Zone, if any. A Rule decided by its Preset Rules shows the chain down to the one that decided, e.g. `Browser → Web → HTTPS`. |
| **Program:** | The program entry found for the **Inherited From:** path, or without it for the **Program Path:**, or **Not found**: then the Filter Mode decides. |

The simulation uses the current options, programs, Rules, active Groups and the last downloaded Zones.

> [!NOTE]
> - *The program is checked by its path only:* the settings propagated from a parent process (see [Rules inheritance](#rules-inheritance)) aren't found by themselves, enter the parent program in **Inherited From:**.
> - *The addresses of the host names aren't known:* the driver gets them from the DNS Forwarder's answers. When the result depends on them, a note under it says so: enter the **Host Name** to simulate them. With a name, its answer's canonical names and HTTPS records' targets aren't taken into account, and without the DNS Forwarder receiving the system's queries the names have no addresses.
> - Nothing is logged, and no program is added to the list.

### Traffic graphs

A traffic graph shows the live download and upload speed. There can be up to 8 graphs, each in its own window or in the taskbar. The tray menu's **Graphs** ▸ lists them: an item shows or hides its graph. The first one, **Traffic Graph**, always exists; its hot key, `-c graph` and `-c window show graph` show it.

**Graphs ▸ Graphs** opens the **Graphs** window, which lists the graphs with their **Graph type**. Tick a graph to show it, untick it to close it. **Edit ▸ Add**, **Edit** and **Remove** add, edit and remove the graphs; **Traffic Graph** can't be removed. The window is password-protected and can't be docked.

The **Edit Graph** dialog sets the graph's **Name:** (fixed for **Traffic Graph**) and its options (see the table below). **OK** and **Apply** (Ctrl+S) save them. **Defaults** ▸ resets them to the defaults of a graph window (**Window**) or of a graph in the taskbar (**Taskbar**).

A new installation adds a graph named **Taskbar**, shown in the taskbar: a line graph without the Y axis labels, with the speed at its left and a transparent background.

| Mouse on a graph window | Effect |
|---|---|
| Left-drag | Move |
| Right-drag | Resize |
| Double-click | Maximize |
| Right-click | Tray menu |
| Hover | The popup: see below |

**Show in taskbar** places the graph into the taskbar of the primary monitor, next to the notification area; several graphs are placed in their order. The window's options (**Window Geometry**, **Opacity:**, **Hide on hover**, etc.) don't apply to it. On Windows 11 the graph lies over the taskbar's content, so the centered icons may be under it. A vertical taskbar gets the graph over it. The taskbars of the other monitors aren't supported.

Hovering over a graph shows a popup:

- **Today** and **Month**: the downloaded and uploaded traffic. They are hidden without **Collect Traffic Statistics**, and dimmed out of the statistics' **Time Period:** (see the [Statistics tab](#statistics-tab)).
- The 7 fastest programs with their speeds, by the [Activity](#activity). A program gone from the top stays dimmed till another one takes its row.
- **Other**: the rest of the graph's speed.

A graph window with **Click through** or **Hide on hover** shows no popup.

#### Graph options

| Section | Option | Default |
|---|---|---|
| **Window** | **Hide on close** | Off |
| | **Always on top** | On |
| | **Frameless**, **Click through**, **Hide on hover** | Off |
| | **Opacity:** / **Hover opacity:** | 90 / 95 |
| | **Border width:** | 0 |
| **Window Geometry** | **Maximized**, **X:**, **Y:**, **Width:**, **Height:** | as last placed |
| **Taskbar** | **Show in taskbar** | Off |
| | **Width:** (at 100% scale) | 200 |
| **Graph** | **Show graph** | On |
| | **Graph type:** | **Column** (or **Line**) |
| | **Show:** **Total** / **Download** / **Upload** | Off / On / On |
| | **Bar width:** (pixels of a second) | 5 |
| | **History length:** (seconds) | 500 |
| | **Fixed speed:** | **Auto-scale** |
| | **Animation** (smooth scroll, rising bars) | Off |
| | **Axis lines:** | the left one |
| | **Axis ticks** | Off |
| | **Grid lines** | On |
| | **Y axis scale labels** | On |
| | **Tick label font:** | the base font, demi-bold |
| **Speed** | **Show speed** | Off |
| | **Speed label font:** | the base font, demi-bold |
| | **Position:** | **Top** (or **Bottom**, **Left**, **Right**) |
| | **Inside the graph** | On |
| | **Swap order** (the upload speed first) | Off |
| | **Units:** | b/s |
| | **Fixed unit:** | **Adaptive** |
| | **Precision:** (digits after the decimal point) | **Auto** |
| **Colors (Light \| Dark)** | **Theme:** | **System** (or **Light**, **Dark**) |
| | **Background:**, **Border:**, **Download:**, **Upload:**, **Total:**, **Axis:**, **Tick label:**, **Speed label:**, **Grid:** | |

Notes:

- Without **Show graph**, only the speed is shown, in the middle.
- Without **Inside the graph**, the speed is shown beside the graph, at its **Position:**.
- **Theme:** **System** follows Fort's theme for a graph window, and the Windows theme for a graph in the taskbar (light before Windows 10).
- Each color has an **Alpha channel** in its color dialog. For a transparent graph, set the **Background:** color's alpha: 0 makes the background fully transparent, a value up to 255 makes it semi-transparent. The bars, lines and labels stay as they are. **Opacity:** applies to the whole window, the graph included. The Light and Dark themes have separate colors: set the alpha of both if you switch themes.
- On Windows 7 a graph in the taskbar is opaque.

<img width="404" alt="2026-10-05_155259" src="https://github.com/user-attachments/assets/5e1b58f7-9330-40b0-84a0-2efc7e9393d0" />

*TODO: The screenshot may be outdated.*

---

## Options reference

Open the window from the tray: **Options ▸ Options**. *Every default value in this guide is listed here.*

The buttons at the bottom:

| Button | Choices |
|---|---|
| **Default** | **Reset to default all options**, **Reset to default current tab**. |
| — | **OK**, **Apply** (Ctrl+S), **Cancel**. |

The backup is in My Fort's **File ▸ Backup** menu: see [Main window](#main-window).

### Options tab

| Option | Default | Notes |
|---|---|---|
| **Filter Enabled** | On | The master switch. |
| **Block Traffic:** | **No Block** | The global block modes. |
| **Filter Mode:** | **Auto-Learn** | See [Filter modes](#filter-modes). |
| **Block traffic for disabled Groups** | On | See [Groups](#groups). |
| **Speed Limiter Enabled** | On | See [Speed Limits](#speed-limits). |
| **Proxy Enabled** | Off | Redirects the programs' connections to their proxies. See [Proxies](#proxies). Unavailable on Windows 7. |
| **Filter Off duration:** | **Disabled** | Turns filtering back on this long after you turn it off. |
| **Auto-learn duration:** | 1 minute | The length of Auto-Learn. |
| **Ask to Connect timeout:** | 30 seconds | How long a paused connection waits for your decision before it is blocked. See [Ask to Connect](#ask-to-connect). |
| **Block traffic when Fort Firewall is not running** | Off | See [Security](#security). |
| **Stealth mode (Prevent port scanning)** | Off | See [Security](#security). |
| **Disable Service controls** | Off | See [Security](#security). |
| **Command Line:** | **Full** | See [Security](#security). |
| **Check password on Uninstall** | Off | See [Security](#security). |
| **Password:** | none | See [Security](#security). |
| **Collect New Programs** | On | Adds unknown programs in Ask to Connect, Block and Allow modes. |
| **Remove learnt programs on Auto-Learn Off** | Off | Deletes still-alerted programs when Auto-Learn ends. |
| **Purge Obsolete only on mounted drives** | On | Skips unmounted drives when purging. |
| **Keep current version** | Off | See [Updating](#updating). |
| **Auto-download new version** | Off | See [Updating](#updating). |
| **Auto-install after download** | Off | See [Updating](#updating). |
| **Log debug messages** | Off | For diagnostics. |
| **Show log messages in console** | Off | For diagnostics. |
| **Trace Driver Events** | Off | For diagnostics. |

<img width="1030" alt="2026-10-05_155411" src="https://github.com/user-attachments/assets/9afc3ace-0b96-4e19-8dda-cb6c566e6efa" />

### Interface tab

| Section | Option | Default |
|---|---|---|
| **Global** | **Language:** | system |
| | **Theme:** | System |
| | **Style:** | Fusion |
| | **Style Sheet:** | none (see below) |
| | **Font:** | Tahoma, 9 |
| | **Icon Size in Lists:** | 16 |
| | **Use System Regional Settings** | On |
| | **Exclude from screen capture** | Off |
| **Hot Keys** | **Enabled** | Off |
| | **Global** | On |
| | **Filter Enabled** | Ctrl+Alt+Shift+F |
| | **Group Modifier** | Ctrl+Alt+Shift (+ F1–F12 for the first 12 Groups in the tray menu) |
| | **Rule Modifier** | none |
| **My Fort** | **Auto-Show Window** (when the tray icon is hidden) | On |
| | **Show Splash screen on startup** | On |
| | **Show the current state in the windows' icons** (the Filter Mode, alerts, as the tray icon) | Off |
| **Programs** | **Use System Notifications for New Programs** | Off |
| | **Auto-Show Alert Window for New Programs** | On (see below) |
| | **Alert Window is Always on top** | On |
| | **Auto-focus Alert Window** | Off |
| | **Auto-Clear alerts on window close** | Off |
| | **Sound Alert** | On |
| | **Snooze Alerts** | Off |
| **Tray** | **Show Icon**, **Show Disabled Icon** (the red cross overlay), **Show Alert Icon**, **Animate Alert Icon** | On |
| | **Maximum count of Groups in menu:** | 16 |
| | **Event:** / **Action:** | The click actions |
| | **Switch Window visibility** | Off |
| | **Show My IP** (in the tray icon's popup, see [Tray icon](#tray-icon)) | Off |
| **Action Confirmations** | **Operations from Tray Menu** | Off |
| | **Quit** | On |

In the Windows 7 version, the **Dark** theme works only with the **Fusion** style, and the **System** theme stays light.

**Style Sheet:** is a Qt style sheet file (`.qss`) applied to all windows at once. A relative path is from the program's folder. The `-stylesheet <file>` command line argument takes priority over it.

The button next to **Auto-Show Alert Window for New Programs** picks the filter modes that show the alert notification, sound and window:

| Mode | Default |
|---|---|
| **Auto-Learn** | Off |
| **Block, if not allowed** | On |
| **Allow, if not blocked** | On |

### IP Addresses tab

| Section | Option | Default | Notes |
|---|---|---|---|
| **Local Area Network** | **Filter Local Addresses (127.0.0.0/8, 255.255.255.255)** | Off | Filters loopback and broadcast (see the note below). |
| | **Filter Local Network** | Off | While off, LAN traffic is allowed, unlogged and not speed-limited. |
| | **Local Network Addresses** | built-in list | Addresses treated as LAN. |
| **Internet** | **Allow Addresses** | empty | Allowed for all programs, unless in **Block Addresses**. |
| | **Block Addresses** | empty | Blocked for all programs. |

> [!NOTE]
> - Each list takes an address, a range or a subnet per line. The button at its top right adds [Zones](#zones) to it.
> - With the default LAN list, per-program filtering of loopback and broadcast also requires **Filter Local Network**. The **Block Traffic** modes have specific exceptions for these addresses; see note 1 in [How Fort decides](#how-fort-decides).
> - **Local Network Addresses** contains private, loopback, link-local, CGNAT, multicast/broadcast and IPv6 special-purpose ranges. Right-click ▸ **Add Local Networks** appends the list.
> - **Allow Addresses** and **Block Addresses** are not applied to LAN addresses while **Filter Local Network** is off.
> - An address in **Allow Addresses** skips the programs' checks, but its traffic is counted and an unknown program is added to the list. See step 7 of [How Fort decides](#how-fort-decides).
> - The built-in LAN list includes Teredo (`2001::/32`), 6to4 (`2002::/16`) and NAT64 (`64:ff9b::/96`), which can reach the Internet. Remove them if you filter IPv6.
> - The 3.15.0 ChangeLog announced that these fields will move to Global Rules. Prefer a Global Rule for blocking addresses.

<img width="1030" alt="2026-10-05_155512" src="https://github.com/user-attachments/assets/f421dbc5-22ac-489d-9df6-51f42514585c" />

*TODO: The screenshot is outdated: it lacks **Allow Addresses**.*

### DNS tab

The DNS options work only with the service: without it, a warning over them says so.

| Section | Option | Default | Notes |
|---|---|---|---|
| **DNS Forwarder** | **Filter DNS** | Off | Resolves the host names by the **Upstream DNS servers**. Before answering, adds the addresses of the names of the [Hosts Zones](#hosts-zones) used by the IP Addresses, Programs and Rules, and of the `host()` filters (see [Rule syntax](#rule-syntax)). The names of the **Block Zones** are not found. |
| | **Upstream DNS servers:** | **Adapters' DNS servers** | One server per line (commas and spaces separate them too): addresses, e.g. `1.1.1.1`, DNS over HTTPS URLs with the server's address, e.g. `https://dns.example/dns-query?ip=192.0.2.1`, or DNS over HTTP/3 ones, e.g. `h3://dns.example/dns-query?ip=192.0.2.1` (Windows 11 and Windows Server 2022 and later; on Windows 10 the servers are unsupported, and the Windows 7 builds don't have it). The servers of different protocols can't be mixed: a warning under the list says so. The list over it fills in the servers of a provider: Cloudflare (with Malware Filter), Quad9, AdGuard, Foundation for Applied Privacy, Cloudflare, Control D (with Malware Filter), Control D, all but Foundation for Applied Privacy also by DNS over HTTP/3, e.g. **Quad9 (HTTP/3)**; it shows **Custom** for other servers. An empty list uses the network adapters' DNS servers, except their loopback ones. With servers listed, the local names are still resolved by the adapters' DNS servers, as the router knows them, e.g. a NAS's `nas.lan`: the single-label names, the names under `local`, `home.arpa`, `lan`, `home`, `internal`, `intranet`, `private`, `corp` and the adapters' DNS suffixes, and the reverse names of the private addresses. A local name the DNS servers don't find, e.g. a NAS's `nas` or `nas.local` that answers only by LLMNR or mDNS, is then resolved by them, as Windows does without Fort (Windows 8 and later; Windows 7 does it itself). A listed server that is the forwarder itself (e.g. `127.0.0.1`) makes a loop: the Service's log has a warning, and **Test** shows **Loop**; the adapters' loopback servers are dropped instead. |
| | **Redirect the system's DNS queries by an NRPT rule** | On | Sends the system's DNS queries to the DNS Forwarder by a rule of the Name Resolution Policy Table, while **Filter DNS** is on; available on Windows 7 too (its DNS client ignores the rule, see the note below). With any such rule Chrome and Edge resolve the names by the system instead of their own DNS client: they don't get the HTTPS records and don't use Encrypted Client Hello (ECH). Turn it off to keep ECH: then set the network adapters' DNS servers to `127.0.0.1` and `::1` yourself, see [Point the adapters' DNS servers to Fort](#point-the-adapters-dns-servers-to-fort). ECH also needs the **Upstream DNS servers** to return the HTTPS records with the ECH configuration: a router's or an Internet provider's plain DNS servers may not, while a provider's DNS over HTTPS servers do. Without the rule no name is resolved while the DNS Forwarder doesn't work, e.g. **Filter DNS** is off or the Service is stopped. The adapters' loopback DNS servers are never used as the upstream ones. |
| | **Test** | — | Asks each saved server for `example.com` and checks that the system's DNS queries are sent to the DNS Forwarder; shows the results under the list: a line per server, then **System's DNS queries:** **Sent to the DNS Forwarder**, **Not sent to the DNS Forwarder** or **Testing...**. Works only with the Service. `dns test` of the [Command line](#command-line) tests the servers the same way, `dns report` then prints whether the system's queries are sent. |
| | **Block ports 53 and 853 for other programs** | Off | While **Filter DNS** is on, blocks the connections of the programs other than Fort's Service to the DNS servers' port 53 (UDP and TCP), and to the DNS over TLS and over QUIC servers' port 853 (TCP and UDP), the LAN's servers too: the programs can't resolve the names past the DNS Forwarder. Loopback connections, e.g. to the forwarder on `127.0.0.1`, stay allowed. **Reason** shows **Block DNS port** or **Block DNS over TLS port**: see step 4 of [How Fort decides](#how-fort-decides). Turn it on after checking that the names are resolved with **Filter DNS** on: while the DNS Forwarder fails, e.g. its port is blocked by a VPN, no name is resolved. |
| | **Block Zones:** | none | The names of the selected enabled Hosts Zones are not found, even if a `host()` filter lists them. An answer is blocked too when its canonical names or its HTTPS records' targets are in them. |

> [!NOTE]
> - The options work only with the Service.
> - With **Filter DNS** on, the Service answers the system's DNS queries on `127.0.0.1`: a rule of the Name Resolution Policy Table sends them there, unless **Redirect the system's DNS queries by an NRPT rule** is off: then the adapters' DNS servers must be set to `127.0.0.1` and `::1`. The rule is removed when **Filter DNS** is turned off.
> - When the DNS Forwarder doesn't work with the saved options, a warning at the bottom of the tab says why:
>   - it isn't started: the **Upstream DNS servers** mix protocols, are invalid or are DNS over HTTP/3 ones on a Windows version without it, or port 53 of `127.0.0.1` is busy (e.g. another DNS server uses it);
>   - the system's queries don't reach it: the rule of the Name Resolution Policy Table can't be added or is overridden (e.g. by the Group Policy's rules), the rule is off and the adapters' DNS servers aren't set to `127.0.0.1` and `::1`, or the connections to port 53 of the loopback are blocked (e.g. by a VPN's DNS leak protection). Then no name is resolved while **Block ports 53 and 853 for other programs** is on;
>   - the **Upstream DNS servers** list is empty and the adapters have only loopback DNS servers: they are dropped, as they would loop to the forwarder, so no name is resolved;
>   - the Hosts Zones' names database can't be opened or written: the names are matched by the outdated ones or not at all;
>   - the names of an enabled Block Zone aren't loaded: no name is resolved till then;
>   - an enabled Block Zone isn't updated yet: its names aren't blocked till it is updated in the Zones window;
>   - a [Proxy](#edit-proxy-dialog) has **Proxy DNS** on, but the forwarder sends the programs' DNS queries directly: the **Upstream DNS servers** aren't plain DNS addresses, or the DNS Client's events aren't received.
>
>   A failed start is retried when the options are saved again. `dns report` prints the same, see [Command line](#command-line).
> - DNS over HTTP/3 (`h3://`) is done by Windows' WinHTTP: the QUIC datagrams are sent by the System (process ID 4), not by Fort's Service. So the driver allows the System's outbound UDP connections to port 443 of the `h3://` servers' addresses (the `ip=` of the URL, or its host, if it is an address) while the DNS Forwarder is started, and during **Test** / `dns test` of such servers even with **Filter DNS** off. Any of the System's UDP connections to port 443 of these addresses is allowed then, not only the forwarder's; they show the **DNS Forwarder** reason. Give each `h3://` server its `ip=` (or an address as its host): a server with a name only is invalid, as the name isn't resolved by the system's DNS, so the forwarder isn't started (`dns report` prints `invalid-servers`, **Test** shows *invalid server*) and the driver allows nothing. Other ports of an `h3://` server aren't allowed. On Windows 10 and older, the servers are reported as unsupported: **Test** shows *This Windows version doesn't support DNS over HTTP/3*, `dns test` prints `unsupported protocol` and `dns report` `unsupported-servers` (exit code 81).
> - Whether the system's queries reach the DNS Forwarder is checked by a unique name ending in `.fort-nrpt-check.invalid`, resolved by the system's DNS client: when the forwarder starts, and by **Test** or `dns test`. When the forwarder doesn't receive the name, the warning says that the rule of the Name Resolution Policy Table is overridden (or, without the rule, the adapters' DNS servers aren't set to the forwarder), `dns report` prints `queries-not-received`, and **Test** shows **Not sent to the DNS Forwarder**. Then a query received by the forwarder starts the check again, at most once a minute: the warning goes away when the system's queries come, e.g. after the VPN is disconnected.
> - The addresses of an answer are added to the matching Hosts Zones and `host()` filters before the program gets the answer.
> - A program that queries a DNS server itself bypasses the system's DNS client, and so the filter: by port 53 or by DNS over TLS it is blocked by **Block ports 53 and 853 for other programs**, by DNS over HTTPS (e.g. a browser's Secure DNS) it is not: it goes to port 443 of the web sites. A program with its own resolver that asks the adapters' DNS servers by port 53 (e.g. some programs written in Go, opera-proxy) is filtered when the adapters' DNS server is the forwarder: see [Point the adapters' DNS servers to Fort](#point-the-adapters-dns-servers-to-fort). Turn the browser's Secure DNS off, or set it to use the system's DNS. Firefox turns on DNS over HTTPS by default in some regions: the name `use-application-dns.net` in a Block Zone keeps it off, as Firefox doesn't turn it on when this name isn't found; Secure DNS turned on by the user stays on.
> - The Windows DNS Client's answers are used only for the [Connections](#connections)' **Remote Host Name**, not for the Zones.
> - *Windows 7:* the DNS client ignores the Name Resolution Policy Table's rule, so with **Filter DNS** on no name of the system is resolved: set the adapters' DNS servers to `127.0.0.1` yourself, see [Point the adapters' DNS servers to Fort](#point-the-adapters-dns-servers-to-fort).

*TODO: Add a screenshot.*

#### Point the adapters' DNS servers to Fort

The Name Resolution Policy Table's rule sends only the queries of the system's DNS client to the DNS Forwarder. Set the network adapters' DNS servers to `127.0.0.1` (and `::1`) to send it the other queries too, or instead of the rule, if you turn off **Redirect the system's DNS queries by an NRPT rule**:

- *Windows 7:* its DNS client ignores the rule, so no name of the system is resolved without this.
- A program with its own resolver, e.g. some programs written in Go or opera-proxy, asks the adapters' DNS servers itself by port 53: it bypasses the filter, or, with **Block ports 53 and 853 for other programs** on, can't resolve the names (see [Troubleshooting](#troubleshooting)). Its queries to `127.0.0.1` are loopback connections, which stay allowed.

1. In the DNS tab, enter the **Upstream DNS servers**, e.g. select a provider's DNS over HTTPS servers, or enter plain ones, e.g. `1.1.1.1` and `9.9.9.9` on two lines. Don't leave the list empty: the adapters' servers would be only `127.0.0.1`, Fort itself, which is dropped, and no name would be resolved (the warning says so, `dns report` prints `no-adapters-servers`, and **Test** shows *Error: No DNS servers were configured*). Turn on **Filter DNS** and apply.
2. Save the two scripts below to files, e.g. into `C:\Fort`.
3. Run `fort-dns-set.ps1` as administrator in Windows PowerShell (not PowerShell 7, which has no `Get-WmiObject`): right-click **Start** ▸ **Windows PowerShell (Admin)** or **Terminal (Admin)**; on Windows 7, **Start ▸ All Programs ▸ Accessories ▸ Windows PowerShell**, right-click **Windows PowerShell** ▸ **Run as administrator**. Then:
   ```bat
   powershell -ExecutionPolicy Bypass -File C:\Fort\fort-dns-set.ps1
   ```
   It saves the adapters' DNS servers to `%ProgramData%\fort-dns-adapters.txt` and sets them to `127.0.0.1`.
4. Before turning **Filter DNS** off or uninstalling Fort, restore the servers the same way by `fort-dns-restore.ps1`.

`fort-dns-set.ps1`:

```powershell
# Sets the network adapters' DNS servers to Fort Firewall's DNS forwarder (127.0.0.1),
# saving the previous ones for fort-dns-restore.ps1. Run as administrator.
$ErrorActionPreference = 'Stop'
$backup = "$env:ProgramData\fort-dns-adapters.txt"
$tcpip = 'HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters\Interfaces'

if (Test-Path $backup) { throw "Already set: run fort-dns-restore.ps1 first" }

$lines = @()
foreach ($a in Get-WmiObject Win32_NetworkAdapterConfiguration -Filter 'IPEnabled=TRUE') {
    # The static servers; empty for the ones of DHCP
    $static = (Get-ItemProperty "$tcpip\$($a.SettingID)").NameServer
    $lines += "$($a.SettingID)=$static"

    $res = $a.SetDNSServerSearchOrder(@('127.0.0.1')).ReturnValue
    "$($a.Description): $(if ($res -eq 0) { 'set' } else { "error $res" })"
}
Set-Content $backup $lines

ipconfig /flushdns | Out-Null
```

`fort-dns-restore.ps1`:

```powershell
# Restores the network adapters' DNS servers saved by fort-dns-set.ps1. Run as administrator.
$ErrorActionPreference = 'Stop'
$backup = "$env:ProgramData\fort-dns-adapters.txt"

if (-not (Test-Path $backup)) { throw "Nothing to restore: $backup not found" }

foreach ($line in Get-Content $backup) {
    $id, $text = $line.Split('=', 2)
    $a = Get-WmiObject Win32_NetworkAdapterConfiguration -Filter "SettingID='$id'"
    if (-not $a) { continue }

    $servers = @($text -split '[ ,]+' | Where-Object { $_ })
    # No static servers: the ones of DHCP
    $res = if ($servers.Count) { $a.SetDNSServerSearchOrder($servers) } else { $a.SetDNSServerSearchOrder() }
    "$($a.Description): $(if ($res.ReturnValue -eq 0) { 'restored' } else { "error $($res.ReturnValue)" })"
}
Remove-Item $backup

ipconfig /flushdns | Out-Null
```

> [!WARNING]
> While the adapters' DNS server is `127.0.0.1`, no name is resolved without Fort's running Service and its started DNS Forwarder: when the Service is stopped or uninstalled, or **Filter DNS** is turned off, run `fort-dns-restore.ps1`. A program with its own resolver fails too while the forwarder doesn't work.

> [!NOTE]
> - The scripts change the IPv4 DNS servers only. If an adapter has IPv6 DNS servers (`ipconfig /all`), set them to `::1` in the adapter's **Internet Protocol Version 6** properties.
> - A network adapter added later gets its DNS servers as usual: run `fort-dns-restore.ps1`, then `fort-dns-set.ps1` again.

### Statistics tab

| Option | Default |
|---|---|
| **Collect Traffic Statistics** | On |
| **Collect Traffic, when Filter Disabled** | On |
| **Collect Traffic re-injected by other drivers** | Off |
| **Time Period:** (the active period) | Off |
| **Month starts on:** | 1 |
| **Keep data for 'Hourly':** | 3 months |
| **Keep data for 'Daily':** | 1 year |
| **Keep data for 'Monthly':** | 3 years |
| **Day's Quota:** / **Month's Quota:** | **Disabled** |
| **Block Internet traffic when quota exceeds** | Off |
| **Collect allowed connections** | Off |
| **Collect blocked connections** | On |
| **Alerted only** | Off |
| **Clear connections on exit (reduce disk writes)** | On |
| **Keep count for connections:** | 10K |
| **Connections History**: **Collect history of connections** | Off |
| **Connections History**: **Collect Local Network connections** | Off |
| **Connections History**: **Keep connections:** | 1 month |
| **Connections History**: **Keep count for connections:** | 1M |
| **Connections History**: **Keep hosts' traffic:** | 1 year |

How these interact:

- **Collect Traffic re-injected by other drivers** counts the packets that another driver re-injects, e.g. the inbound packets diverted by WinDivert, which otherwise aren't counted. Turn it on only when such traffic is missing: else the same traffic may be counted twice.
- The **Time Period:** ([Time Periods](#time-periods)) limits when traffic is stored and when quotas count. The live graph keeps running outside the period. The former "Active time period" from/to times are converted into a Time Period on the update.
- Quotas count only downloaded traffic that Fort tracks. When a quota is exceeded, Fort shows a **Quota Alert**.
- If **Block Internet traffic when quota exceeds** is on, Fort also turns on Internet blocking. You must undo it yourself.
- Turning off **Collect Traffic Statistics** stops the history but *not* the quota checks. To stop those, set the quota to **Disabled**.
- The **Connections History** options are of the [Connections History](#connections-history) window; they don't depend on **Collect allowed connections**. **Keep connections:** and **Keep count for connections:** both limit its connections, and **Keep hosts' traffic:** its hourly traffic. The limits work with **Collect history of connections** off too.
- **Collect Local Network connections** works only while **Filter Local Network** is on.

### Schedule tab

| Task | Default |
|---|---|
| **Fort Firewall Update Checker** | Off, daily |
| **Zones Downloader** | Off, daily |
| **Purge Obsolete Programs** | Off, daily |
| **Countries Downloader** | On, every 7 days. Downloads the IP to Country Lite database by [DB-IP](https://db-ip.com) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) for the `country` filter. |

To configure a task:

- Tick a task to enable it, and choose its interval: from **Each 5 minutes** to **Monthly**, or **Custom** in minutes. The list shows it as e.g. `1d 6h 30m`.
- The **Options** button sets **Run On Startup** and retries.
- **Run** runs the selected task now; **Abort** stops it.

<img width="1030" alt="2026-10-05_154618" src="https://github.com/user-attachments/assets/fdcaf5e2-2eab-40db-95d9-5aff8d01ec71" />

---

## Security

### Password

Set it in **Options ▸ Options ▸ Password:**.

It protects:

- the **Programs**, **Options**, **Rules**, **Zones**, **Groups**, **Speed Limits**, **Proxies**, **Interfaces**, **Time Periods**, **Services**, **Traffic**, **Activity**, **Connections**, **Connections History**, **Filter Simulator**, **Graphs**, **Setup Wizard**, **Installation** and **Updates** windows, also docked into My Fort, and its **File ▸ Backup**;
- the alert window;
- command-line commands, except `home show`, `window show main` and `graph`. With **Command Line:** set to **Confirmed** or **Read-only**, the [reading commands](#read-only-mode) don't need the password either. **Confirmed** asks for it on each other command, even while Fort is unlocked.

**Unlock till:** has these choices:

| Choice | How long Fort stays unlocked |
|---|---|
| **Window closed** | Until *all* open protected windows are closed, not just the first one. |
| **Session lockout** | Until Windows is locked. Already-open protected windows stay usable, and another protected window can be opened from them without the password. |
| **Program exit** | Until Fort exits. |
| **5 minutes**, **10 minutes**, **30 minutes**, **1 hour** | For this time. |

To force a new password prompt, close the protected windows and click **Lock** in **My Fort** (the **File** menu or the tool bar). With a choice other than **Window closed**, **Options ▸ Options** also shows a **Lock the password (unlocked till "…")** button below **Password:**.

<img width="332" alt="2026-10-05_155643" src="https://github.com/user-attachments/assets/9b1642e3-5c13-41de-a5f7-25c95ebbb220" />

### Self-protection options

| Option | Effect |
|---|---|
| **Block traffic when Fort Firewall is not running** | Adds boot-time and persistent block filters. |
| **Stealth mode (Prevent port scanning)** | Silently drops inbound packets that Windows would reject. |
| **Disable Service controls** | The service refuses Stop and Pause. |
| **Command Line:** | What the `-c` [commands](#command-line) may do. **Full**: everything, with the password if it is set. **Confirmed**: the [reading commands](#read-only-mode) without the password, each other one after you [confirm](#confirmed-mode) it by the password. **Read-only**: only the [reading commands](#read-only-mode), without the password; the others fail with *"Command line is read-only"*, even with the right password. **Disabled**: the commands fail with *"Command line disabled"*. In any mode `home show`, `window show main` and `graph` work. Explorer integration needs **Full** or **Confirmed**. |
| **Check password on Uninstall** | The installer and uninstaller ask for the password. Silent auto-updates skip this. |

> [!WARNING]
> When **Block traffic when Fort Firewall is not running** is off (the default), Fort filters *nothing* while it is stopped.

> [!IMPORTANT]
> **Command Line:** limits the `-c` commands only. Without a password another program can still ask the Service to change the settings, not by the command line. For a real protection set the **Password:** too.

### Good practice

- Allow only programs you recognize, and check the path first.
- Remember that LAN traffic is unfiltered by default.
- Remember that **Ignore** mode hands unknown programs to other firewalls.
- Treat Fort as one layer of defense, alongside updates, backups and endpoint protection.

---

## Command line

`FortFirewall.exe -c <command> [<arguments>]` controls the running Fort instance. `-o <file>` writes the command's output to a file instead of the console. `--json` prints the output of the `get` and `list` commands as [JSON](#json-output).

`FortFirewall.exe` is a windowed program: the Command Prompt doesn't wait for it, so its output comes after the next prompt, and `%ERRORLEVEL%` isn't its [exit code](#exit-codes). Wait for it by `start`, pipe its output, or write it to a file:

```bat
start /wait "" FortFirewall.exe -c dns report
FortFirewall.exe -c conf get | more
FortFirewall.exe -o C:\Temp\conf.txt -c conf get
FortFirewall.exe --json -o C:\Temp\programs.json -c prog list
```

When a password is set, in the **Full** mode the commands except `home show`, `window show main` and `graph` ask for it, unless Fort is [unlocked](#password). The prompt waits for 2 minutes. Without the right password the command isn't run and fails with *"Password required"*, or with *"Another password dialog is open"* while another prompt is open. In the [**Confirmed**](#confirmed-mode) and [**Read-only**](#read-only-mode) modes the reading commands don't need the password.

Only Fort's tray process can show the password prompt: with the service alone, the commands asking for the password fail with *"The service cannot ask for the password: run the tray process"*.

The windows' commands (`home`, `window`, `graph`, `ui`) need the tray process too: the service alone fails them with *"The service has no windows: run the tray process"*.

### Password from the standard input

For scripts, `--password-stdin` reads the password from the first line of the redirected standard input, in UTF-8:

```bat
type C:\Secure\fort.txt | FortFirewall.exe --password-stdin -c backup export C:\Backup
```

- In the **Full** mode the password replaces the prompt for this command only: Fort isn't unlocked by it. It works with the service alone too.
- In the [**Confirmed**](#confirmed-mode) mode it doesn't confirm the command: the **Command confirmation** window is still shown. In the [**Read-only**](#read-only-mode) mode the changing commands are still refused.
- The password can't be typed in the console: the input must be a pipe or a file.
- Keep the password's file readable by you only. A password written into the command itself, e.g. by `echo`, stays in the script or the command history. With `echo`, put no space before `|`: it would become a part of the password.

The command isn't run and fails with:

| Message | Reason |
|---|---|
| *"Wrong password"* | The password doesn't match. |
| *"No password in the standard input"* | The input isn't redirected or its first line is empty, or longer than 4 KB. |
| *"Cannot check the password: the service is not available"* | The tray process checks the password by the Windows Service, but the service is stopped. |
| *"Cannot verify the running instance"* | The instance that answered couldn't be recognized as your own tray process or the Windows Service. Neither the password nor the command is sent to it. Without `--password-stdin` only the tray process is checked, so the message means that another user's process answered and the service isn't available. With it the service is checked too: the command fails so in a scheduled task or an SSH session of a user who isn't an administrator, when only the service is running, as such a user can't query the service. |

### Read-only mode

**Options ▸ Options ▸ Command Line:** limits the commands: **Full** (the default), [**Confirmed**](#confirmed-mode), **Read-only** or **Disabled**, see [Self-protection options](#self-protection-options).

In the **Read-only** mode these commands work, without the password even if it is set:

- `filter report`, `filter-mode report`, `block report`, `conf get`;
- `prog get`, `get-filters`, `get-rules`, `list`, `report`;
- `rule get`, `get-text`, `list`, `report`;
- `group list`, `report`;
- `zone get`, `get-text`, `list`;
- `addr get-text`, `get-zones`;
- `proxy get`, `list`, `report`;
- `conn list`, `pending list`, `traffic get`, `dns report`.

So any program of the computer's users can read the settings, the connections and the statistics by them. The proxies' passwords are never printed.

The other commands fail with *"Command line is read-only"*, also the ones changing no settings: `window`, `ui`, `conf update-driver`, `simulate`, `dns test`, `backup export` (the backup contains the proxies' passwords) and, with the running Service, `report <file.zip>`. `home show`, `window show main` and `graph` work in any mode.

### Confirmed mode

In the **Confirmed** mode of **Options ▸ Options ▸ Command Line:** the commands of the [Read-only mode](#read-only-mode) work likewise, without the password. Each other command opens the **Command confirmation** window with the command's text: check it and enter the password to run the command. `home show`, `window show main` and `graph` don't ask.

- The password confirms this one command only: it is asked for the next one again, even while Fort is unlocked, and Fort isn't unlocked by it.
- The window waits for the answer for 2 minutes, then the command is rejected.
- The mode needs the [password](#password) to be set and Fort's tray process to be running: the service alone can't show the window.
- The invisible characters and the ones changing the text's direction are shown by their codes, e.g. `<U+202E>`.

A rejected command isn't run and fails with:

| Message | Reason |
|---|---|
| *"Command not confirmed"* | The password is wrong, or the window was cancelled or not answered in 2 minutes. |
| *"Another password dialog is open"* | Another command is waiting for its confirmation. Answer it, then repeat the command. |
| *"Set the password first"* | No password is set in Fort. |
| *"The service cannot ask for the password: run the tray process"* | Only the service is running. |
| *"Too large command to confirm"* | The arguments are longer than 1,048,576 characters in total. |

### General

| Command | Description |
|---|---|
| `home show` | Shows My Fort. |
| `window show <name> [<tab>]` | Opens a window: `main` (My Fort; also `home`), `programs`, `options`, `rules`, `zones`, `groups`, `speed-limits`, `proxies`, `interfaces`, `time-periods`, `activity`, `connections`, `conn-history`, `statistics`, `services`, `filter-sim` or `graph` (the [Traffic Graph](#traffic-graphs)). A dockable window opens where it was last: docked into My Fort or separate. `<tab>` selects a tab of `options`: `options`, `interface`, `addresses`, `dns`, `statistics` or `schedule`, or its index from 0. |
| `graph show\|hide\|switch` | Shows, hides or toggles the Traffic Graph. |
| `filter on\|off\|report` | Filtering on/off. |
| `filter-mode learn\|ask\|block\|allow\|ignore\|report` | The Filter Mode. |
| `block no\|inet\|lan\|inet-lan\|all\|report` | Block Traffic. |
| `conf get` | Prints the [options' keys](#keys) and values. |
| `conf set <key>=<value>...` | Changes the options. |
| `conf update-driver` | Resends the configuration to the driver. |
| `backup export\|import <folder>` | Saves the options, Programs, Rules, Zones and the rest to the folder, or *replaces* them with the backup, as My Fort's [**File ▸ Backup**](#main-window). |
| `zone update` | Runs the Zones Downloader. |
| `zone add <zone-name> <file> [<key>=<value>...]` | Adds a Zone with the file's text and prints its number. The file may be empty, e.g. for a downloaded list. |
| `zone del <zone-id>` | Removes the Zone. |
| `zone get <zone-id>` | Prints the Zone's fields, without its text, and its `id`. |
| `zone get-text <zone-id> <file>` | Saves the Zone's inline text to a file. For a Zone of a URL or a local file, saves its addresses or host names loaded last; fails if they aren't loaded yet. |
| `zone list` | Prints the Zones' fields, without their texts, and `id`s. |
| `dns test` | Tests the saved **Upstream DNS servers** of the [DNS tab](#dns-tab): asks each server for `example.com`, in parallel, and prints a line per server. Works only with the Service. |
| `dns report` | Prints the DNS Forwarder's state: `off`, `started` or why it doesn't work. Works only with the Service. |
| `report <file.zip>` | Creates the [report archive](#collecting-data-for-a-bug-report) and saves it to the file: the logs, the driver's events, the Windows Filtering Platform's state and the system's info. With the Service it is made by the Service, and the UI's logs are added to the file by the command itself. Without a running Service the command creates the whole report itself and doesn't use a running instance: so it ignores the password and the **Command Line:** option; run it as Administrator to include the driver's and the filters' state. Takes up to a few minutes. |

### Programs, Rules, Groups and addresses

| Command | Description |
|---|---|
| `prog allow\|block\|kill\|ask\|add\|del\|report <path>` | A program. `add` opens Edit Program, without the Programs window. `allow`, `block`, `kill` and `ask` convert a network drive's path (`Z:\app.exe`) to its network path; the other `prog` commands need the path as it is in the list. |
| `prog get <path>` | Prints the program's fields, its `id` and path. |
| `prog set <path> <key>=<value>...` | Changes the program's fields. The program must be in the list: `prog allow`, `block` or `ask` adds it. |
| `prog get-filters\|set-filters <path> <file>` | Saves the program's Network Filters to a file, or replaces them by the file's text. An empty file clears them. |
| `prog get-rules\|set-rules <path> <file>` | Saves the names of the program's [Rules](#rules-tab) to a file, one per line, or replaces them by the file's ones: App or Preset Rules, without repeats, at most 32. An empty file clears them. |
| `prog list` | Prints the fields of all programs of the list, their `id`s and paths. |
| `rule on\|off\|report <rule-name>` | Enables or disables a Rule, by its exact name (case-sensitive). |
| `rule get <rule-name>` | Prints the Rule's fields, without its text, and its `id`. |
| `rule add <rule-name> <file> [<key>=<value>...]` | Adds a Rule with the file's text. The file may be empty. |
| `rule set <rule-name> <key>=<value>...` | Changes the Rule's fields. |
| `rule del <rule-name>` | Removes the Rule. |
| `rule get-text\|set-text <rule-name> <file>` | Saves the Rule's text to a file, or replaces it by the file's text. The text is checked first. |
| `rule list` | Prints the fields of all Rules, without their texts, and their `id`s. |
| `group on\|off\|report <group-id>` | A Group, by the number shown in the Groups window. |
| `group add <group-name> [<key>=<value>...]` | Adds a Group and prints its number. |
| `group set <group-id> <key>=<value>...` | Changes the Group's fields. |
| `group del <group-id>` | Removes the Group. |
| `group list` | Prints the Groups' fields and `id`s. |
| `period add <period-name> <intervals> [enabled=0\|1] [notes=<text>]` | Adds a Time Period and prints its number. |
| `period del <period-id>` | Removes the Time Period. |
| `proxy add <proxy-name> <host> <port> [<key>=<value>...]` | Adds a Proxy and prints its number. |
| `proxy del <proxy-id>` | Removes the Proxy, also from the programs using it. |
| `proxy get <proxy-id>` | Prints the Proxy's fields, without the password, and its `id`. |
| `proxy default <proxy-id>\|off` | Sets the Default Proxy, used by the programs set to it, as the tray menu's **Default Proxy** and the **Proxies** window's **Set as Default Proxy** do; `off` turns it off. |
| `proxy report` | Prints the proxy relay's state: `stopped`, `running`, `running-with-errors` or `error`, then its details. Not on Windows 7. |
| `proxy list` | Prints the Proxies' fields, without the passwords, and `id`s. |
| `addr get-text\|set-text <list> <file>` | Saves a list of **Options ▸ IP Addresses** to a file, or replaces it by the file's text. `<list>`: `local-net` (**Local Network Addresses**), `allow-inet` (**Allow Addresses**) or `block-inet` (**Block Addresses**). An empty file clears the list. |
| `addr get-zones <list>` | Prints the numbers of the list's Zones, e.g. `1,3`. |
| `addr set-zones <list> [<zone-id>,...]` | Sets the list's Zones; without the numbers, clears them. |

`<intervals>` of a Time Period: the days, 1 (Monday) to 7, as single days or ranges separated by commas, each list followed by its `/<hh:mm>-<hh:mm>` time, e.g. `1-5/09:00-18:00,6,7/10:00-12:00`. The last list may have no time: whole days, e.g. `6,7`.

### Connections and statistics

| Command | Description |
|---|---|
| `simulate <path> <remote-ip> [<key>=<value>...]` | Asks the [Filter Simulator](#filter-simulator) how Fort would decide on a connection. A network drive's path is converted to its network path, in `inherit=` too. |
| `conn list [<path>] [after=<conn-id>] [limit=<count>]` | Prints the [Connections](#connections) log: the last 100 (`limit`), or the ones after the connection's `id`. With `<path>`, the program's ones only, inherited too. The ids start anew after **Clear All**, and the later connections' ids are shifted down after removing the found ones. |
| `history clear <path>\|all` | Removes the program's [Connections History](#connections-history), or the whole one: the connections and the hourly traffic, without a confirmation. Fails when the program has no history. |
| `traffic get <path>` | Prints the program's total traffic, in bytes: `in=<download> out=<upload>`. |
| `pending list [<path>]` | Prints the paused connections of [Ask to Connect](#ask-to-connect), as `conn list`. |
| `pending allow\|block\|continue <conn-id>` | Decides on a paused connection, as its **Paused Connections** window: **Allow** (once), **Block** or **Continue**. An inbound connection can't be allowed once. |
| `pending allow-proc <conn-id> [<seconds>]` | Allows the connection's process for the time, or till its exit, as **Allow Process**. |

### Windows' controls

For UI tests and scripts: the commands inspect and use the controls of the open windows (`window show` opens one).

| Command | Description |
|---|---|
| `ui tree [<path>] [depth=<count>]` | Prints the control and its descendants, one per line: its path, then `class`, `enabled`, `visible`, `text`, `currentText`, `value`, `windowTitle` and `checked`, where they apply. `depth` limits the levels below it. Without `<path>`, prints the top-level windows only. A password field's `text` isn't printed. |
| `ui get <path> <property>` | Prints the control's property, e.g. `text`, `enabled` or `geometry`; of a list or table also `rowCount` and `columnCount`; of any control `class`; of any path `exists`: 1 if a control has it, else 0. A password field's `text` and `selectedText` fail with *"Hidden property"*. |
| `ui click <path> [button=left\|right\|middle] [count=1\|2]` | Clicks the control in its center. A right click opens its context menu too. A menu's item is only clicked once by the left button; the item of an open menu is clicked in it, which closes the menu. |
| `ui hover <path>` | Moves the mouse into the control's center. |
| `ui drag <path> [dx=<pixels>] [dy=<pixels>]` | Drags from the control's center by the offset, e.g. a splitter's handle. |
| `ui type <path> <text>` | Types the text into the control. |
| `ui key <path> <keys>` | Presses the keys, e.g. `Return`, `Esc` or `Ctrl+A`. |
| `ui cells <view> [rows=<range>] [cols=<range>]` | Prints a list's or table's header and rows: the row's number, then its cells, separated by tabs. A tree's expanded row is followed by its children, numbered by its number, a dot and theirs, e.g. `2.0`. An empty cell shows its tooltip, e.g. an icon column's `Blocked` or `Out`. Without `cols`, the hidden columns are skipped. `<range>`: `<first>-<last>`, `<first>-` or `<index>`, from 0. |
| `ui select <view> <row> [column=<index>]` | Makes the row current and selected. `<row>` is its number printed by `cells`. |
| `ui wait <path> <property>=<value> [timeout=<msecs>]` | Waits till the property has the value, as printed by `get` without its quotes, e.g. `visible=1`, or `exists=0` for a closed window; the control may not exist yet. Fails after the timeout, 5000 by default, with the last value or error. |
| `ui grab <path> <file> [scale=<percent>]` | Saves the control's image to a PNG file. `scale` reduces it: 1 to 100 (the default). |

`<path>`: the top-level window's name, then its descendants' names separated by `/`, e.g. `connections/editSearch`. A window's name is the one of `window show`, or a top-level window's name as printed by `ui tree`. A control's name is its object name or, without one, `<class>[<n>]`: the n-th unnamed child of the class, from 0, e.g. `QLineEdit[0]`. A message box's buttons are named by their standard ones: `btYes`, `btNo`, `btOk`, `btCancel`… The intermediate controls may be skipped: each name is searched at the least depth below the previous one. A path of several controls fails with their full paths.

`tree`, `get` and `cells` print a text's backslashes, line breaks and tabs as `\\`, `\r`, `\n` and `\t`, also without spaces, e.g. `plainText=C:\\Windows`; `wait` compares its value with the text so escaped. `tree` and `get` quote a text with spaces or quotes, as the other commands' [output](#output).

`click`, `hover`, `drag`, `type`, `key` and `select` succeed once the input is accepted: it is processed after the command, so check its effect by `ui wait`. They fail on a hidden or disabled control and on a window blocked by a dialog: *"Blocked by the modal window: <path>"* names the dialog. A too large output (over 1 MB compressed, e.g. a big table or window) fails with *"Too large result"*, as of any command: limit `cells` by `rows`, grab a smaller control.

A relative `<file>` or `<folder>` is resolved against the command's current folder.

### Keys

`<key>=<value>` sets a field. A Boolean is `0` or `1` (`false`, `true`), a list of Zones or Groups is their numbers separated by commas (empty clears it). Quote an argument with spaces, e.g. `"notes=My notes"`. An unknown key or invalid value is an error, and nothing is changed.

| Command | Keys |
|---|---|
| `conf` | `filterEnabled`, `filterLocals`, `filterLocalNet`, `blockTraffic`, `blockLanTraffic`, `blockInetTraffic`, `allowAllNew`, `askToConnect`, `askToConnectSeconds`, `appBlockAll`, `appAllowAll`, `groupBlocked`, `speedLimiterEnabled`, `logStat`, `logStatNoFilter`, `logStatReinjected`, `logApp`, `logAllowedConn`, `logBlockedConn`, `logAlertedConn`, `bootFilter`, `stealthMode`, `traceEvents`, `activePeriodEnabled`, `activePeriodId` |
| `prog` | `action=allow\|block\|kill\|ask`, `groups`, `inLimit=<id>`, `outLimit=<id>`, `inLimitEnabled`, `outLimitEnabled`, `proxy=<proxy-id>` (0: no proxy, 255: the Default Proxy), `applyParent`, `applyChild`, `applySpecChild`, `killChild`, `blockInbound`, `blockOutbound`, `lanOnly`, `parked`, `logStat`, `logAllowedConn`, `logBlockedConn`, `acceptZones`, `rejectZones` |
| `rule` | `name`, `notes`, `type=app\|global-before\|global-after\|preset`, `enabled`, `trayMenu`, `action=allow\|block\|ask`, `exclusive`, `inlineZones`, `terminate`, `terminateAction=allow\|block\|ask\|drop`, `terminateAlert`, `logAllowedConn`, `logBlockedConn`, `period=<id>`, `periodEnabled`, `acceptZones`, `rejectZones` |
| `group` | `name`, `notes`, `enabled`, `exclusive`, `period=<id>`, `periodEnabled`, `rule=<rule-name>` (empty removes it) |
| `proxy` | `type=socks5\|http` (socks5), `userName`, `password`, `proxyLocals` (0; proxy the local addresses too), `filterLocalhost` (0), `proxyIPv6` (1), `proxyUdp` (1; SOCKS5 only), `proxyDns` (0), `acceptZones`, `rejectZones`, `notes`; see the [Edit Proxy dialog](#edit-proxy-dialog) |
| `zone` | `source=text\|file\|json_file\|host_text\|host_file\|domain_file\|domain_hosts_file\|winspyblock\|firehol_level1\|tasix\|netapi_attackers\|github_meta\|aws_ip_ranges\|oisd_big\|stevenblack_hosts\|hagezi_microsoft\|oisd_nsfw_small\|sinfonietta_gambling` (text), `enabled` (1), `customUrl` (0), `url`, `formData`, `jsonFilter` |
| `simulate` | `port` (443), `host` (the Host Name), `proto=tcp\|udp\|icmp\|<number>` (tcp), `dir=out\|in` (out), `localIp`, `localPort` (0), `loopback` (0), `dnsForwarder` (0), `inherit=<path>` (the program whose settings are inherited), `profile=public\|private\|domain` (public) |

### Output

The `get` and `list` commands print an object per line, as `<key>=<value>` pairs separated by spaces, in alphabetical order. A Boolean is `0` or `1`; a text with spaces or quotes is quoted, its quotes doubled and its backslashes, line breaks and tabs escaped as `\\`, `\r`, `\n` and `\t`.

- `simulate`: `app` (the program's number, 0 if not in the list), `proxied` (it would go through the proxy), `proxy` (the number of the program's Proxy, 0 if none; also when the connection isn't proxied), `reason`, `result` (`allowed`, `blocked`, `ask` or `ignored`), `rule` and `zone` (their numbers, 0 if none), `subRules` (the numbers of the `rule`'s Preset Rules down to the one that decided, separated by commas; empty if the `rule` decided by itself), `terminated` (decided by a Terminating Rule), `hostDependent` (the result may depend on the host names, without `host`), `hostName` (`none`, `matched`, `blocked` by a Block Zone, or `noForwarder`).
- `prog list`, `rule list`, `group list`, `proxy list` and `zone list`: the command's [keys](#keys) and `id`. An empty list prints nothing and succeeds. Also:
  - `prog list`: `path`, in lower case except the drive's letter; the first line only of a program of several paths (all lines in the [JSON](#json-output)). The other `prog` commands accept it (without the quotes and escaping).
  - `proxy get`, `proxy list`: `name`, `host`, `port` and `default` (it is the Default Proxy); the `password` is never printed.
  - `zone get`, `zone list`: `name`.
- `conn list` and `pending list`: `alerted`, `blocked`, `country` (the remote address's two-letter code, empty if unknown), `dir` (`out` or `in`), `dropped`, `host` (the remote host's name, empty if unknown), `id`, `inherited`, `injected` (the packets injected by another driver for the program), `local` and `remote` (`<ip>:<port>`), `localNet` (to or from the **Local Network Addresses**), `loopback`, `path`, `pid`, `proto` (the protocol's number), `proxied` (redirected to the proxy relay), `proxy` (the Proxy's number, 0 if none; also when the program's connection isn't proxied), `proxyRelay` (the relay's connection to the proxy), `reason`, `rule`, `terminated`, `time` (Unix time), `zone`.
- `dns test`: `<server>: <result>`, e.g. `1.1.1.1: NOERROR 23 ms`. `<server>` is `adapters` when the list is empty: the network adapters' DNS servers are tested together. `<result>`: the answer's code (`NOERROR`, `SERVFAIL`, `REFUSED`…) and time, `error: <text>`, `timeout` (no answer in 5 seconds), `loop` (the server is the DNS Forwarder itself, e.g. a listed `127.0.0.1`), `invalid server`, `mixed protocols` (the servers of different protocols are mixed) or `unsupported protocol` (this Windows version doesn't support DNS over HTTP/3). With an invalid server no server is asked, and only the invalid ones are printed; with mixed or unsupported protocols no server is asked either.
- `dns report`: `off` (**Filter DNS** is off), `started`, `checking` (started, the system's queries aren't known to reach it yet), `nrpt-error` (started, but the rule of the Name Resolution Policy Table can't be added: the system's queries don't reach it), `queries-not-received` (started, but the system's queries don't reach it: the rule is overridden, e.g. by the Group Policy's rules, or, without the rule, the adapters' DNS servers aren't set to `127.0.0.1` and `::1`, or the connections to port 53 of the loopback are blocked, e.g. by a VPN), `mixed-servers` (not started: the servers of different protocols are mixed), `invalid-servers` (not started: the servers are invalid), `listen-error: <text>` (not started: port 53 of `127.0.0.1` can't be listened, e.g. another DNS server uses it; `<text>` is the system's error), `zones-error: <text>` (started, but the Hosts Zones' names database can't be opened or written), `block-zones-error` (started, but no name is resolved: the names of an enabled Block Zone aren't loaded; `: <text>` may follow), `block-zones-not-updated` (started, but an enabled Block Zone isn't updated yet: its names are resolved), `unsupported-servers` (not started: this Windows version doesn't support DNS over HTTP/3 of the servers) `no-adapters-servers` (started, but no name is resolved: the **Upstream DNS servers** list is empty and the adapters have only loopback DNS servers, which are dropped), `proxy-dns-no-servers` (started, but the programs' DNS queries go directly, not through their proxies with **Proxy DNS**: the **Upstream DNS servers** aren't plain DNS addresses) or `proxy-dns-no-events` (the same: the DNS Client's query events aren't received).
- `proxy report`: the relay's state on the first line: `stopped`, `running`, `running-with-errors` (some of its listeners aren't listening) or `error` (none is listening). The next lines, each only when it applies: `not listening: <listeners>`, e.g. `not listening: UDP IPv6`, with `running-with-errors`; `unresolved proxies: <proxy-id>, ...`, the proxies whose host isn't resolved; the relay's error message.

### JSON output

With `--json` these commands print JSON instead of the text: `prog get`, `prog list`, `rule get`, `rule list`, `proxy get`, `proxy list`, `zone get`, `zone list`, `group list`, `conf get`, `conn list`, `pending list`, `simulate` and `traffic get`. Any other command fails with *"The command has no JSON output"* and does nothing.

- A `list` command prints an array of objects, `[]` for an empty list; the others print an object. It is one line, without spaces between the values.
- The fields are the ones of the text [output](#output). A Boolean is `true` or `false`, a number is a number, a list (e.g. `groups`, `acceptZones` or `subRules`) is an array of numbers.
- The non-ASCII characters are written as `\uXXXX`, so the output doesn't depend on the console's code page.
- An error's message is still a plain text, and the [exit codes](#exit-codes) are the same: check the code before parsing the output.

Some fields are only in the JSON:

- `prog get`, `prog list`: `filters` (the text of the Network Filters), `rules` (the numbers of the program's Rules, in their order) and, in `path`, all lines of a program of several paths, separated by `\n`. The other `prog` commands accept them all or the first one, which identifies the program.
- `rule get`, `rule list`: `text`.
- `zone get`, `zone list`: `addressCount`, `lastRun` and `lastSuccess` (the last download and the last successful one, Unix time, 0 if none), and `text`, the inline text, only of a Zone without a URL or a file.

For example, the paths of the blocked programs by PowerShell:

```powershell
$programs = (.\FortFirewall.exe --json -c prog list | Out-String | ConvertFrom-Json)
$programs | Where-Object action -eq 'block' | ForEach-Object path
```

### Exit codes

| Code | Meaning |
|:-:|---|
| 0 | Success. |
| 70 + n | A `report` result: n is the value's position in the command's list, e.g. allow = 70, block = 71, kill = 72, ask = 73; for `rule report`, on = 70, off = 71; for `dns report`, off = 70, started = 71, checking = 72, nrpt-error = 73, queries-not-received = 74, mixed-servers = 75, invalid-servers = 76, listen-error = 77, zones-error = 78, block-zones-error = 79, block-zones-not-updated = 80, unsupported-servers = 81, no-adapters-servers = 82, proxy-dns-no-servers = 83, proxy-dns-no-events = 84; for `proxy report`, stopped = 70, running = 71, running-with-errors = 72, error = 73. |
| 99 | Not found: `prog report`, `get`, `set`, `get-filters`, `set-filters`, `get-rules`, `set-rules`: the program is not in the list; `traffic get`: no statistics of the program. `group`: no Group with that ID. `zone del`, `get`, `get-text`: no Zone with that ID. `rule`: no Rule with that name, or several. `period del`: no Time Period with that ID. `proxy del`, `get`, `default`: no Proxy with that ID. `pending`: no paused connection with that ID. `dns test`: not every server answered `NOERROR`. |
| 2 | Any other failure, e.g. `prog del` for a program that is not in the list, an invalid rule text for `rule set-text`, or `rule add` of an existing name. |

### Other switches

A folder may contain environment variables, e.g. `%ProgramData%\Fort`.

| Switch | Effect |
|---|---|
| `-h`, `--help`, `-?` | Shows the switches and a link to this section. `--help-all` adds Qt's generic ones. |
| `-v`, `--version` | Shows the version. |
| `-c`, `--control <command>` | Runs a command in the running instance, see above. |
| `-o <file>` | Writes a command's output to the file. |
| `--json` | Prints a command's output as [JSON](#json-output). |
| `--password-stdin` | Reads a command's [password](#password-from-the-standard-input) from the standard input. |
| `--lang <code>` | The default language, used at first start. |
| `-p`, `--profile <folder>` | The main profile folder. See [Where Fort stores its data](#where-fort-stores-its-data). |
| `--stat <folder>` | The statistics' folder; the profile folder by default. |
| `--cache <folder>` | The cache's folder, e.g. of the downloaded Zones; `cache` in the profile folder by default. |
| `--logs <folder>` | The logs' and crash dumps' folder; `logs` in the per-user settings' folder by default. |
| `--no-cache` | Keeps the programs' names and icons in memory only, not in the cache's file. |
| `--no-splash` | No splash screen. |
| `-stylesheet <file>` | A Qt style sheet file for all windows, over **Style Sheet:** of the [Interface tab](#interface-tab). |
| `--service` | Runs as the Windows Service: set by the service's command line, not for a manual start. |
| `--launch` | Started by the installer: when Fort is already running, exits without showing its window. |
| `-s` | Stops the Windows Service, for the installer. Must be the first argument. |
| `-i service\|auto-run\|explorer\|portable\|boot-filter` | Install a component. Must be the first argument. In portable mode, `-i service` also installs the driver. If the service can't be created, the exit code of `-i service` is the Windows error code, e.g. 5 (access denied). |
| `-u` | Remove the service, Explorer integration, auto-run and boot filter, but not the driver. Must be the first argument. |
| `-u service` | Remove only the service (in portable mode, also the driver). |
| `-u explorer` | Remove only the Explorer integration. |
| `-u most` | Remove the service and Explorer integration, but not auto-run and the boot filter: used by the installer before installing. |

---

## Common tasks

Each task ends with a check.

> [!TIP]
> To test a new program, copy `curl.exe` to `C:\Temp\curl-test.exe`. The copy is unknown to Fort only if:
> - no exact, wildcard or prefix entry covers that path;
> - you start it from a parent that does not propagate its rules (e.g. a plain Command Prompt).

### Allow or block a program

1. In **Programs**, select the program and click **Allow** or **Block**.
2. *Check:* retry the program. A block appears in **Statistics ▸ Connections** with **Program**.

### Review new programs

1. In **Programs**, use **Filters ▸ Alerts**, or **Edit ▸ Review Alerts**.
2. Allow or block each program; this clears its mark.

### Allow a program temporarily

1. In **Programs**, use **Edit ▸ Timer ▸ 1 hour**.
2. *Check:* the **Scheduled** column shows an icon.

### Control a whole folder

1. In **Programs**, use **Edit ▸ Add Wildcard** and enter `C:\Games\**`.
2. Choose the action and click **OK**.

### Block one Internet address for everyone

1. Add the address to **Options ▸ IP Addresses ▸ Block Addresses** and click **Apply** or **OK**.
2. *Check:* connect to the address again; the reason shown is **Blocked Internet address**.

### Ask before a program connects

1. In **Programs**, select the program and click **Ask**.
2. *Check:* start a connection of the program; the **Alert Program** window opens. Decide in its **Paused Connections** window, or choose an action and click **OK**. See [Ask to Connect](#ask-to-connect).

### Limit download speed

1. In **Speed Limits**, choose **Edit ▸ Add**.
2. Enter a **Name:**, select **Download**, set **Speed:**, leave **Enabled** ticked, and click **OK**.
3. In the program's **Network Filters** tab, tick **Download:**, choose the limit, and click **OK**.
4. *Check:* watch the **Traffic Graph**.

### Allow games only at weekends

1. In **Time Periods**, choose **Edit ▸ Add** and enter a **Name:**. A new period already has one interval, 09:00–18:00 on all days.
   - *Edit that interval; don't add a second one.*
   - Set both times to `00:00`, which means a whole day.
   - Select *only* Saturday and Sunday, then click **OK**.
2. In **Groups**, choose **Edit ▸ Add** and enter a **Name:**. Tick **Exclusive** and **Time Period:**, choose the period, and click **OK**.
3. In each game's **General ▸ Groups**, tick the Group and click **OK**.
   - Make sure the game is in no other Exclusive Group that is active outside the weekend; any active Exclusive Group enables it.
4. Keep **Block traffic for disabled Groups** on.
5. *Check:* a game connects during the period and is blocked (reason **Disabled Group**) outside it.

> [!NOTE]
> The schedule applies only to connections that reach the Group check. LAN traffic and Global Rules applied before App Rules are not affected. See [How Fort decides](#how-fort-decides).

### Check that Filter DNS works

1. In **Zones**, choose **Edit ▸ Add**, enter a **Name:**, select the **Source:** **Hosts from Inline Text**, enter `example.org`, and click **OK**.
2. In **Options ▸ DNS**, turn on **Filter DNS**, select the Zone in **Block Zones:**, and click **Apply** or **OK**. There must be no warning at the bottom of the tab.
3. In PowerShell, clear the system's DNS cache and resolve the name:
   ```powershell
   ipconfig /flushdns
   Resolve-DnsName example.org -DnsOnly
   ```
4. *Check:* the name isn't found (*"DNS name does not exist"*), while `Resolve-DnsName example.com -DnsOnly` gives its addresses.

> [!NOTE]
> - Don't check by `nslookup`: it asks the adapters' DNS servers itself, past the system's DNS client and the rule of the Name Resolution Policy Table, and so shows their answer. `Resolve-DnsName` asks the DNS client; `-DnsOnly` skips the `hosts` file and the local network's name resolution.
> - *Windows 7* has no `Resolve-DnsName`: check by `ping example.org`, which can't find the host.
> - Remove the Zone from **Block Zones** after the check.

### Find out why something was blocked

1. Reproduce the problem.
2. Open **Statistics ▸ Connections** and hover over **Reason**.
3. Fix only the setting from that step of [How Fort decides](#how-fort-decides).
   - Exception: **Old connection** is not caused by a setting; see [Troubleshooting](#troubleshooting).
4. *Check:* right-click the row and choose **Filter Simulator**. It shows the new decision without a retry.
   - A connection that isn't logged, e.g. LAN traffic, can be described there by hand.

---

## Troubleshooting

Click a problem to expand it.

<details>
<summary>A new program has no Internet access</summary>

Expected in **Block, if not allowed** mode. Allow it in **Programs**; look for the yellow triangle.

</details>

<details>
<summary>An allowed program is still blocked</summary>

1. Check **Statistics ▸ Connections ▸ Reason**. It usually tells you which step decided.
2. Find that step in [How Fort decides](#how-fort-decides); its row shows where to fix it.
3. To check the fix, use the [Filter Simulator](#filter-simulator).

**Old connection** is the exception: it is not caused by a setting. The driver could not associate or track the connection. This can happen:

- when an open connection is re-authorized;
- with resource errors on new connections.

Retry with a new connection. If it persists, check **Logs** and turn on **Trace Driver Events**.

</details>

<details>
<summary>A program doesn't resolve the host names</summary>

With **Filter DNS** and **Block ports 53 and 853 for other programs** on, a program with its own resolver, e.g. some programs written in Go or opera-proxy, asks a DNS server itself, and its connections to port 53 or 853 are blocked: **Statistics ▸ Connections ▸ Reason** shows **Block DNS port** or **Block DNS over TLS port**.

An allowing Rule or the program's **Allow** doesn't help: step 4 of [How Fort decides](#how-fort-decides) is checked before them. Either:

- set the adapters' DNS servers to the DNS Forwarder, see [Point the adapters' DNS servers to Fort](#point-the-adapters-dns-servers-to-fort);
- set the program to use the system's DNS, if it can;
- or turn off **Block ports 53 and 853 for other programs**.

When no program resolves the names, see the warning at the bottom of **Options ▸ DNS**, or `dns report`: the system's queries don't reach the DNS Forwarder.

</details>

<details>
<summary>A program lost access after a zone was disabled</summary>

The program's accepted zones still restrict it. Either:

- re-enable the zone;
- update the zone;
- or set it back to partially checked in **Network Filters**.

</details>

<details>
<summary>Nothing appears in Connections</summary>

Possible causes:

- a **Block Traffic** mode is on (possibly set by a quota);
- the logging switches are off, globally or for the program;
- **Alerted only** is on;
- the log was cleared at restart.

</details>

<details>
<summary>Unknown programs are not added</summary>

Possible causes:

- **Ignore** mode;
- **Collect New Programs** is off;
- the traffic is LAN-only, or decided at steps 1–7.

</details>

<details>
<summary>No alert popups</summary>

- This is expected in **Auto-Learn** mode; see **Options ▸ Interface ▸ Programs**.
- Check whether **Snooze Alerts** is on.

</details>

<details>
<summary>LAN traffic is not filtered</summary>

This is the default. Turn on **Filter Local Network**, or use **Block LAN Traffic**.

</details>

<details>
<summary>An environment variable doesn't match</summary>

Variables work only in wildcard entries. With the service installed, they resolve as Local System.

</details>

<details>
<summary>Speed Limits have no effect</summary>

Check that:

- **Speed Limiter Enabled** and **Filter Enabled** are on;
- the limit is enabled, in its period, and its speed is above 0;
- it is assigned to the program;
- the traffic is not LAN traffic.

</details>

<details>
<summary>A program set to Kill Process is still running</summary>

This is expected after a wildcard change, or a change to more than 7 programs at once. Close the running instances; new starts are blocked.

</details>

<details>
<summary>A program won't start</summary>

Check:

- its **Kill Process** action;
- **Kill child processes** on the program that launches it.

Both work even while filtering is off. After changing **Kill child processes**, restart the parent program.

</details>

<details>
<summary>The installer says "not compatible with HVCI"</summary>

Turn off Memory integrity, then restart. See [HVCI / Memory integrity](#hvci--memory-integrity).

</details>

<details>
<summary>The driver is not working</summary>

- Use **Installation ▸ Driver ▸ Reinstall** (needs admin rights).
- Without the service, run Fort as Administrator.

</details>

### Collecting data for a bug report

If the problem persists, attach a zip with Fort's logs and the driver's state to the [issue](https://github.com/tnodir/fort/issues).

1. Reproduce the problem.
2. Right-click the Start button ▸ **Terminal (Admin)**, **Windows PowerShell (Admin)** or **Command Prompt (Admin)**. Use the Windows account you run Fort with.
3. In Terminal or PowerShell, type `cmd` and press Enter first. Then paste and run these commands:

```bat
cd /d %TEMP%
rmdir /s /q FortReport 2>nul
mkdir FortReport
cd FortReport
xcopy /e /i /q "%ProgramData%\Fort Firewall\logs" ServiceLogs
xcopy /e /i /q "%LOCALAPPDATA%\Fort Firewall\logs" UserLogs
wevtutil qe System "/q:*[System[Provider[@Name='fortfw']]]" /f:xml /rd:true /c:100 > fortfw-events.xml
netsh wfp show state file=wfpstate.xml
(ver & sc query fortfw & sc qc fortfw & sc query FortFirewallSvc) > system.txt
cd ..
tar -a -c -f "%USERPROFILE%\Desktop\FortReport.zip" -C FortReport .
```

4. Attach `FortReport.zip` from your Desktop to the issue.

The zip contains:

| File | Contents |
|---|---|
| `ServiceLogs`, `UserLogs` | The Windows Service's and the UI's logs. My Fort's **Help ▸ Logs** / **Service Logs** open these folders. |
| `fortfw-events.xml` | The driver's events from the System event log. Turn on **Trace Driver Events** for more of them. |
| `wfpstate.xml` | The Windows Filtering Platform's state: the filters of Fort and of other programs. |
| `system.txt` | The Windows version and the state of the driver and the service. |

> [!NOTE]
> - The logs contain programs' paths, and `wfpstate.xml` the filters of other programs. Check the files, if this matters to you.
> - A "File not found" message from `xcopy` only means that folder doesn't exist, e.g. without the service.
> - In portable mode, copy the `Data\logs` folder next to `FortFirewall.exe` instead.
> - The same zip is made by `FortFirewall.exe -c report <file.zip>`, see [Command line](#command-line).
> - Windows 7 has no `tar`: zip the `%TEMP%\FortReport` folder by its context menu ▸ **Send to ▸ Compressed (zipped) folder**.

---

## Limits

| Item | Maximum |
|---|:-:|
| Groups | 32 |
| Speed Limits | 32 |
| Zones | 32 |
| Proxies | 32 |
| Interfaces | 32 |
| Time Periods | 64 |
| Rules (total) | 1024 |
| Rules per Global category | 64 |
| Preset rules per rule | 32 |
| Preset nesting depth | 8 |
| `{ }` nesting in rule text | 7 |
| Groups in the tray menu | 16 |
| Rules in the tray menu | 8 |
| Paused connections per program | 9 outbound, 1 inbound |

---

## Further documentation

| Topic | Link |
|---|---|
| Rule syntax and examples | [Rules wiki](https://github.com/tnodir/fort/wiki/Rules) |
| HVCI details | [HVCI wiki](https://github.com/tnodir/fort/wiki/HVCI) |
| Frequently asked questions | [FAQ](https://github.com/tnodir/fort/wiki/FAQ) |
| Downloads | [Releases](https://github.com/tnodir/fort/releases) |
| Bug reports | [Issues](https://github.com/tnodir/fort/issues) |
| Questions and ideas | [Discussions](https://github.com/tnodir/fort/discussions) |

---