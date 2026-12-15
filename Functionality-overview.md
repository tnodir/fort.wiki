Fort Firewall is a user-friendly yet advanced security tool for Windows 7 and above.
It offers easy-to-use protection for beginners and customizable options for experienced users.

***

### Own kernel

Fort Firewall employs its own kernel driver, which is based on the Windows Filtering Platform (WFP). WFP is a set of system services and APIs provided by Microsoft that allows developers to create network filtering applications for Windows.

By using its own kernel driver based on WFP, Fort Firewall can efficiently and securely filter network traffic, ensuring high performance and reliability. This approach provides a solid foundation for Fort Firewall's advanced features and enables seamless integration with the Windows operating system.

***

### Filtering logic

#### Filtering, when Driver is not running:

1) If "Block traffic when Fort Firewall is not running" is on, then _**BLOCK**_

#### Filtering, when Service is not running:

1) If **address** is 127.* or 255.255.255.255 and "Filter Local Addresses" is off, then _**PERMIT**_

2) If "Block traffic when Fort Firewall is not running" is on, then _**BLOCK**_

#### Filtering, when Service is running:

1) If **address** is loopback (an address of this computer) and "Filter Local Addresses" is off, then _**PERMIT**_, unless "Block All Traffic" is on; a DNS query to the DNS Forwarder (`127.0.0.1` or `::1`, port 53) is permitted while "Filter DNS" is on, even with "Filter Local Addresses" on
2) If **address** is broadcast (255.255.255.255) and "Filter Local Addresses" is off, then _**PERMIT**_, unless LAN traffic is blocked

3) If "Filter Enabled" is off, then _**PERMIT**_

4) If "Block All Traffic" is on, then _**BLOCK**_
5) If "Filter DNS" is on, the connection is outbound to port 53 with "Block port 53 for other programs" on, or to port 853 with "Block port 853 (DNS over TLS) for other programs" on (UDP or TCP), not loopback, and **app** is not Fort Firewall's Service, then _**BLOCK**_
6) If **address** is from "Local Network Addresses":
    - If "Block LAN Traffic" or "Block Internet and LAN Traffic" is on, then _**BLOCK**_
    - If "Filter Local Network" is off, then _**PERMIT**_
7) Else if "Block Internet Traffic" or "Block Internet and LAN Traffic" is on, then _**BLOCK**_

8) If **address** is from "Block Addresses", then _**BLOCK**_; else if it is from "Allow Addresses", then _**PERMIT**_ (an unknown **app** is still added to the Programs list)

9) If **app** is Fort Firewall's Service and "Filter DNS" is on, then _**PERMIT**_ (its DNS Forwarder)

10) If Global Rule, applied **before** Apps, is filtered, then _**PERMIT**_/_**BLOCK**_ (skipped for unknown apps in "Ignore" mode)

11) If **app** is unknown (not in the Programs list), then _**PERMIT**_/_**BLOCK**_ due to "Filter Mode" option; only the step 19 can still block an allowed one. The "Ask to Connect" mode _**ASKS**_ an unknown or alerted **app**

12) If **app's** action is Block (or Kill Process), then _**BLOCK**_
13) If **app** has "Block: In" and the connection is inbound, then _**BLOCK**_
14) If **app** has "Block: Out" and the connection is outbound, then _**BLOCK**_
15) If **app** has "Block: Internet" and **address** is not from "Local Network Addresses", then _**BLOCK**_
16) If none of the **app's** Groups is enabled and "Block traffic for disabled Groups" is on, then _**BLOCK**_
17) If **app** has Zones and **address** is rejected or not accepted by Zones, then _**BLOCK**_; if accepted, then _**PERMIT**_
18) If a Rule of the **app's** enabled Groups, then the **app's** Network Filters, then the **app's** Rules, is [filtered](https://github.com/tnodir/fort/wiki/Rules#rules-filtering-logic) (or has a Terminating Rule), then _**PERMIT**_/_**BLOCK**_

19) If Global Rule, applied **after** Apps, is filtered, then _**PERMIT**_/_**BLOCK**_

20) _**PERMIT**_ the **app**, or _**ASK**_, if its action is Ask

To _**ASK**_ is to pause the connection till the user's decision (also by a Rule's or filter's Ask action): see the [User Guide: Ask to Connect](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#ask-to-connect).

See also the [User Guide: How Fort decides](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#how-fort-decides). To check a connection without making it, use the Filter Simulator (tray menu: Statistics ▸ Filter Simulator).

***

### Connections logging logic

1) If the Options: Statistics: "Collect ... connections" is off, then _**DO NOT LOG**_
2) If the Program: More: "Collect ... connections" is off, then _**DO NOT LOG**_
3) If the Rule: "Collect ... connections" is off and the filter does not have "LOG" option, then _**DO NOT LOG**_
4) If the Rule: "Collect ... connections" is on and the filter has "NOLOG" option, then _**DO NOT LOG**_
5) Else _**LOG**_ the connection

***

### Command-line parameters

`FortFirewall.exe -c ` ... `[-o <output-file>]`
```
home show
window show <name> [<tab>]
filter on|off|report
filter-mode learn|ask|block|allow|ignore|report
block no|inet|lan|inet-lan|all|report
prog allow|block|kill|ask|add|del|report|get <app-path>
prog set <app-path> <key>=<value>...
prog set-filters|get-filters <app-path> <file-path>
prog set-rules|get-rules <app-path> <file-path>
group on|off|report|del <group-id>
group add <group-name> [<key>=<value>...]
group set <group-id> <key>=<value>...
rule on|off|report|get|del <rule-name>
rule add <rule-name> <file-path> [<key>=<value>...]
rule set <rule-name> <key>=<value>...
rule set-text|get-text <rule-name> <file-path>
period add <period-name> <intervals> [<key>=<value>...]
period del <period-id>
addr set-text|get-text <list> <file-path>
addr set-zones <list> [<zone-id>,...]
addr get-zones <list>
simulate <app-path> <remote-ip> [<key>=<value>...]
conn list [<app-path>] [after=<conn-id>] [limit=<count>]
traffic get <app-path>
pending list [<app-path>]
pending allow|block|continue <conn-id>
pending allow-proc <conn-id> [<seconds>]
graph show|hide|switch
conf update-driver
conf set <key>=<value>...
conf get
backup export|import [dir-path]
zone update
zone add <zone-name> <file-path> [<key>=<value>...]
zone del <zone-id>
dns test|report
proxy add <proxy-name> <host> <port> [<key>=<value>...]
proxy del <proxy-id>
proxy default <proxy-id>|off
proxy report
ui tree|get|click|hover|drag|type|key|cells|select|wait|grab ...
```

The keys and the output's format are described in the User Guide's [Command line](https://github.com/tnodir/fort/wiki/Fort-Firewall-User-Guide#command-line).

For example, the `FortFirewall.exe -c home show` command will open the "My Fort" (main) window of running Fort instance.

The `report` commands return also as exit code, starting from `70`.

***

### Keyboard Shortcuts

See the Options window: Interface:
- Hot Keys: configure Menu's actions
- Tray: configure Icon's actions

Special Shortcuts in the Traffic window:
- use "Ctrl + Double mouse click" on some period's tab (Hourly, Daily, Monthly, Total) to initially open it on window's opening

***

### SvcHost.exe service names

By using SvcHost.exe service names, Fort Firewall effectively filters network traffic.

![Picture3](https://user-images.githubusercontent.com/77551811/237048802-cadbdf32-7d39-4c76-b0d7-6cfdb1dbc7d2.png)

***

### Custom icons

With the ability to add your own custom icons, Fort Firewall allows you to personalize the look and feel of your firewall.
See the [details](https://github.com/tnodir/fort/wiki/Custom-icons).

![image](https://user-images.githubusercontent.com/77551811/237059665-091c7109-9bb7-49f5-b8a0-8787a53174f4.png)

***

### Portability

Fort Firewall offers a portable installation option. This enhances flexibility, as you can carry it on a USB stick or other portable devices. Furthermore, it leaves no trace on the host system, enhancing privacy.

#### Disadvantages of the portable installation:
- you have to run the program as Administrator.

Please don't remove the `README.portable` file, as this will reverse the portability of the application!

#### How to uninstall a portable installation:

- Run the Fort Firewall as Administrator.
- Open the 'Installation' window (My Fort: Window ▸ Installation) and click on Portable: `Uninstall` button.
- Close the running Fort Firewall.
- Delete the Fort Firewall application's folder.

***

### Password Protection
Password protection of settings enhances security by requiring a password to access and modify critical firewall configurations, effectively preventing unauthorized changes. This safeguard ensures that only authorized users can manage the firewall settings, strengthening system security.

![image](https://github.com/tnodir/fort/assets/77551811/6ff2dc46-99ba-41cc-9853-5a7294f4c5af)

![image](https://github.com/tnodir/fort/assets/77551811/63f8ae75-ff37-4550-8f7d-92a5461c2457)

#### How to remove a forgotten password:

- Edit "FortFirewall.ini" to remove "passwordHash=" line.
- Remove "HKLM\SOFTWARE\Fort Firewall\passwordHash" key from Registry.

***

### Comparison with other firewalls

- FFw: [Fort Firewall](https://github.com/tnodir/fort)
- CF: [Comodo Firewall](https://www.comodo.com/antivirus-internet-security/#firewall)
- NL: [NetLimiter](https://www.netlimiter.com)
- WFC: [Binisoft Windows Firewall Control](https://binisoft.org/wfc)
- TW: [TinyWall](https://tinywall.pados.hu)
- Sw: [Simplewall](https://github.com/henrypp/simplewall)
- GW: [GlassWire](https://www.glasswire.com)
- Pm: [Portmaster](https://github.com/safing/portmaster)
- PB: [PeerBlock](https://www.peerblock.com)

 Feature                                                     | FFw | CF  | NL  | WFC | TW  | Sw  | GW  | Pm  | PB  |
-------------------------------------------------------------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
 Has own driver (based on WFP)                               |  +  |  +  |  +  |  -  |  -  |  -  |  +  |  +  |  +  |
 Network rules per program                                   |  +  |  +  |  +  |  +  |  +  |  +  |  -  |  +  |  -  |
 Domain names in network rules                               |  +  |  +  |  +  |  -  |  -  |  -  |  -  |  +  |  -  |
 Pause connection on notification                            |  +  |  +  |  +  |  -  |  -  |  -  |  -  |  -  |  -  |
 Wildcards in program paths                                  |  +  |  +  |  +  |  ~  |  -  |  -  |  -  |  -  |  -  |
 Parent process based rules                                  |  +  |  +  |  -  |  -  |  ~  |  -  |  -  |  -  |  -  |
 Speed limiting                                              |  +  |  -  |  +  |  -  |  -  |  -  |  -  |  -  |  -  |
 Program groups                                              |  +  |  ?  |  +  |  +  |  -  |  -  |  -  |  -  |  -  |
 Traffic statistics                                          |  +  |  ?  |  +  |  -  |  -  |  -  |  +  |  +  |  -  |
 SvcHost services handling for Windows Update                |  +  |  ?  |  ?  |  -  |  -  |  -  |  -  |  -  |  -  |
 Effective IP list filtering with thousands addresses        |  +  |  ?  |  ?  |  -  |  -  |  -  |  -  |  -  |  +  |
 Boot time filter                                            |  +  |  +  |  +  |  +  |  +  |  +  |  -  |  +  |  -  |
 Password protection of settings                             |  +  |  +  |  +  |  +  |  +  |  -  |  +  |  +  |  -  |
 Separate Windows Service                                    |  +  |  +  |  +  |  +  |  +  |  -  |  +  |  +  |  -  |
 Can filter localhost (127.0.0.1)                            |  +  |  +  |  +  |  -  |  +  |  +  |  -  |  +  |  +  |
 Customizable block-lists to (auto)download                  |  +  |  ?  |  +  |  -  |  -  |  -  |  -  |  -  |  +  |
 Open Source                                                 |  +  |  -  |  -  |  -  |  +  |  +  |  -  |  +  |  +  |
 RAM usage (~ MB)                                            |  20 |  20 |  60 |  40 |  40 |  10 |  60 |  80 |  10 |
